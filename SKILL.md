---
name: harden-vps
description: >
  Zero-trust VPS hardening for Ubuntu. Installs Tailscale,
  hardens SSH (key-only, Tailscale-only, custom port),
  configures UFW firewall, Fail2Ban, kernel hardening,
  automatic security updates, and rootkit detection.
  Use when setting up a new VPS or securing an existing one.
disable-model-invocation: true
---

# VPS Hardening — Zero-Trust Setup

Ejecuta un hardening completo en un VPS Ubuntu nuevo. Asegura el servidor sin romper los servicios web existentes.

**Requisitos previos:**
- VPS con Ubuntu 22.04+ accesible por SSH como root
- El usuario debe tener Tailscale instalado en su PC local
- El usuario debe tener acceso a una consola de emergencia (ej: Browser Terminal de Hostinger, Hetzner console, DigitalOcean recovery console)

---

## Instrucciones

Ejecutar cada sección en orden, pausando donde se indica. NUNCA continuar sin confirmación del usuario en las pausas. Explicar en lenguaje simple qué hace cada paso antes de ejecutarlo.

### SECCIÓN 0: Auditoría

Antes de tocar NADA, analizar la infraestructura completa:

1. **Puertos abiertos:** `ss -tlnp` y `ss -ulnp`
2. **Docker:** `docker ps --format "table {{.Names}}\t{{.Ports}}"`, leer todos los docker-compose files
3. **Traefik/Nginx:** Identificar reverse proxy, cómo rutea el tráfico, qué dominios sirve
4. **SSH actual:** `grep -E '^(Port|PasswordAuth|PermitRoot|ListenAddress)' /etc/ssh/sshd_config`
5. **Firewall:** `ufw status verbose`, `iptables -L -n`
6. **Tailscale:** `tailscale status` o "no instalado"
7. **Usuarios:** quién puede hacer login, quién tiene sudo
8. **Llaves SSH:** qué llaves hay en authorized_keys

Guardar en `/root/audit-pre-hardening-$(date +%Y%m%d-%H%M%S).log`.

**PAUSA: Mostrar resumen al usuario con una tabla de riesgos encontrados. Explicar qué está expuesto y por qué es un problema. Pedir confirmación.**

IMPORTANTE: Verificar cómo el reverse proxy accede a los backends. Si usa host network (como Traefik con network_mode: host), bindear puertos a 127.0.0.1 es seguro. Si usa Docker network, verificar que el ruteo no se rompa.

IMPORTANTE: Docker bypasses UFW. Puertos publicados con Docker siguen expuestos aunque UFW los bloquee. La única forma de cerrarlos es cambiar el bind en el compose a 127.0.0.1.

---

### SECCIÓN 1: Actualizaciones

```bash
apt-get update -qq
DEBIAN_FRONTEND=noninteractive apt-get upgrade -y -qq
DEBIAN_FRONTEND=noninteractive apt-get install -y -qq curl wget ufw fail2ban unattended-upgrades \
  logwatch net-tools apt-listchanges rkhunter
```

Configurar `/etc/apt/apt.conf.d/50unattended-upgrades`:
```
Unattended-Upgrade::Allowed-Origins {
    "${distro_id}:${distro_codename}-security";
    "${distro_id}ESMApps:${distro_codename}-apps-security";
    "${distro_id}ESM:${distro_codename}-infra-security";
};
Unattended-Upgrade::AutoFixInterruptedDpkg "true";
Unattended-Upgrade::MinimalSteps "true";
Unattended-Upgrade::Remove-Unused-Kernel-Packages "true";
Unattended-Upgrade::Remove-Unused-Dependencies "true";
Unattended-Upgrade::Automatic-Reboot "true";
Unattended-Upgrade::Automatic-Reboot-Time "04:00";
```

Configurar `/etc/apt/apt.conf.d/20auto-upgrades`:
```
APT::Periodic::Update-Package-Lists "1";
APT::Periodic::Unattended-Upgrade "1";
APT::Periodic::Download-Upgradeable-Packages "1";
APT::Periodic::AutocleanInterval "7";
```

---

### SECCIÓN 2: Cerrar puertos expuestos innecesariamente

Basándose en la auditoría, para cada servicio expuesto en 0.0.0.0 que NO necesita ser público:

- **Servicios Docker:** Cambiar el port bind en docker-compose.yml de `PORT:PORT` a `127.0.0.1:PORT:PORT`, luego `docker compose down && docker compose up -d`
- **Postfix (puerto 25):** `postconf -e "inet_interfaces = loopback-only"` + `systemctl restart postfix`
- **Otros servicios:** Bindear a 127.0.0.1 en su configuración respectiva

Verificar después con `ss -tlnp` que los puertos ya no estén en 0.0.0.0.

Verificar que los sitios web siguen respondiendo después de cada cambio.

---

### SECCIÓN 3: Instalar y autenticar Tailscale

```bash
curl -fsSL https://tailscale.com/install.sh | sh
tailscale up
```

**PAUSA CRÍTICA: Se imprime una URL de autenticación. El usuario debe abrirla en su navegador y aprobar el dispositivo. NO continuar hasta que confirme.**

Verificar:
```bash
tailscale status
TAILSCALE_IP=$(tailscale ip -4)
echo "Tailscale IP: $TAILSCALE_IP"
```

Si TAILSCALE_IP está vacío, NO CONTINUAR.

Pedir al usuario que pruebe la conexión desde su PC: `ssh root@<TAILSCALE_IP>`

**PAUSA: Esperar confirmación de que conectó.**

---

### SECCIÓN 4: Crear usuario admin

```bash
# Verificar si ya existe
id admin 2>/dev/null && echo "Ya existe" || {
  # Crear usuario (manejar grupo preexistente)
  if getent group admin >/dev/null 2>&1; then
    useradd -m -s /bin/bash -g admin -G sudo admin
  else
    useradd -m -s /bin/bash -G sudo admin
  fi

  ADMIN_PASS=$(openssl rand -base64 16)
  echo "admin:${ADMIN_PASS}" | chpasswd

  mkdir -p /home/admin/.ssh
  cp /root/.ssh/authorized_keys /home/admin/.ssh/
  chown -R admin:admin /home/admin/.ssh
  chmod 700 /home/admin/.ssh
  chmod 600 /home/admin/.ssh/authorized_keys

  echo "Usuario: admin"
  echo "Password: ${ADMIN_PASS}"
  echo "SAVE THIS PASSWORD in your password manager."
}
```

**PAUSA: Mostrar credenciales. Pedir al usuario que las guarde en su gestor de contraseñas. Pedir que pruebe desde su PC: `ssh admin@<TAILSCALE_IP>`**

---

### SECCIÓN 5: Hardening SSH

```bash
cp /etc/ssh/sshd_config /etc/ssh/sshd_config.bak.$(date +%Y%m%d)

TAILSCALE_IP=$(tailscale ip -4)
mkdir -p /etc/ssh/sshd_config.d

cat > /etc/ssh/sshd_config.d/99-hardened.conf << EOF
Port 2222
ListenAddress ${TAILSCALE_IP}

PermitRootLogin no
PasswordAuthentication no
KbdInteractiveAuthentication no
MaxAuthTries 3
PermitEmptyPasswords no

ClientAliveInterval 300
ClientAliveCountMax 2

X11Forwarding no
EOF

grep -q "^Include /etc/ssh/sshd_config.d/" /etc/ssh/sshd_config || \
  echo "Include /etc/ssh/sshd_config.d/*.conf" >> /etc/ssh/sshd_config
```

IMPORTANTE (Ubuntu 24.04+): Desactivar SSH socket activation, que ignora la config de sshd:

```bash
systemctl disable ssh.socket
systemctl stop ssh.socket

mkdir -p /etc/systemd/system/ssh.service.d
cat > /etc/systemd/system/ssh.service.d/override.conf << 'EOF'
[Unit]
After=network.target
Requires=

[Install]
WantedBy=multi-user.target
EOF

mkdir -p /etc/systemd/system/ssh.socket.d
cat > /etc/systemd/system/ssh.socket.d/override.conf << 'EOF'
[Socket]
ListenStream=
EOF

systemctl daemon-reload
systemctl enable ssh.service
```

Validar antes de aplicar:
```bash
sshd -t
```

Si falla, NO reiniciar. Revisar error. Si pasa:
```bash
systemctl restart ssh
```

Verificar: `ss -tlnp | grep ssh` debe mostrar SOLO la IP de Tailscale en puerto 2222.

Matar proceso viejo si queda en puerto 22:
```bash
OLD_PID=$(ss -tlnp | grep ':22 ' | grep -oP 'pid=\K[0-9]+' | head -1)
[ -n "$OLD_PID" ] && kill $OLD_PID
```

**PAUSA: El usuario DEBE probar desde su PC: `ssh admin@<TAILSCALE_IP> -p 2222`. NO continuar hasta confirmar.**

Si falla, rollback:
```bash
cp /etc/ssh/sshd_config.bak.* /etc/ssh/sshd_config
rm -f /etc/ssh/sshd_config.d/99-hardened.conf
systemctl restart ssh
```

---

### SECCIÓN 6: Firewall (UFW)

```bash
ufw --force reset

ufw default deny incoming
ufw default allow outgoing

ufw allow in on tailscale0 to any port 2222 proto tcp comment "SSH via Tailscale"
ufw allow in on tailscale0 comment "Tailscale internal"
ufw allow 80/tcp comment "HTTP"
ufw allow 443/tcp comment "HTTPS"

# Safety net: desactiva UFW en 10 minutos
echo "$(date -d '+10 minutes' '+%M %H %d %m') * root ufw --force disable" > /etc/cron.d/ufw-safety-net

ufw --force enable
ufw status verbose
```

Verificar sitios web siguen funcionando.

**PAUSA: El usuario debe confirmar que sus sitios cargan y que sigue conectado por SSH.**

Si todo OK: `rm -f /etc/cron.d/ufw-safety-net`

---

### SECCIÓN 7: Fail2Ban

```bash
cat > /etc/fail2ban/jail.local << 'EOF'
[DEFAULT]
bantime = 3600
findtime = 600
maxretry = 3
banaction = ufw

[sshd]
enabled = true
port = 2222
filter = sshd
logpath = /var/log/auth.log
maxretry = 3
bantime = 3600
findtime = 600
EOF

systemctl enable fail2ban
systemctl restart fail2ban
fail2ban-client status
```

---

### SECCIÓN 8: Kernel hardening

```bash
cat > /etc/sysctl.d/99-hardening.conf << 'EOF'
net.ipv4.tcp_syncookies = 1
net.ipv4.conf.all.accept_redirects = 0
net.ipv6.conf.all.accept_redirects = 0
net.ipv4.conf.all.send_redirects = 0
net.ipv4.conf.all.accept_source_route = 0
net.ipv6.conf.all.accept_source_route = 0
net.ipv4.conf.all.log_martians = 1
net.ipv4.conf.all.rp_filter = 1
net.ipv4.conf.default.rp_filter = 1
net.ipv4.icmp_echo_ignore_broadcasts = 1
net.ipv4.conf.all.secure_redirects = 0
EOF

sysctl -p /etc/sysctl.d/99-hardening.conf
```

NOTA: No desactivar ip_forward si hay Docker corriendo.

---

### SECCIÓN 9: Seguridad de usuarios

```bash
awk -F: '$3 == 0 && $1 != "root" {print "UID 0:", $1}' /etc/passwd
chmod 644 /etc/passwd
chmod 640 /etc/shadow
chown root:shadow /etc/shadow

if ! grep -q "^TMOUT=" /etc/profile; then
  echo "TMOUT=900" >> /etc/profile
  echo "readonly TMOUT" >> /etc/profile
  echo "export TMOUT" >> /etc/profile
fi
```

---

### SECCIÓN 10: Monitoreo

```bash
mkdir -p /etc/logwatch/conf
cat > /etc/logwatch/conf/logwatch.conf << 'EOF'
Output = stdout
Format = text
MailTo = root
Range = yesterday
Detail = Med
Service = All
EOF

systemctl enable rsyslog
systemctl start rsyslog

rkhunter --update 2>/dev/null
rkhunter --propupd
echo "0 5 * * * root /usr/bin/rkhunter --check --skip-keypress --report-warnings-only >> /var/log/rkhunter-daily.log 2>&1" > /etc/cron.d/rkhunter-daily
```

---

### SECCIÓN 11: Script de verificación

Crear `/usr/local/bin/security-check` con un script que verifique:
- Tailscale conectado
- UFW activo + número de reglas
- Fail2Ban activo + jails
- SSH: puerto, solo Tailscale, sin passwords
- Puertos expuestos innecesariamente
- Servicios Docker bindeados correctamente
- Postfix en localhost (si aplica)
- Estado del sistema (uptime, RAM, disco)

```bash
chmod +x /usr/local/bin/security-check
```

---

### SECCIÓN 12: Documentación

Generar `/root/VPS-CONFIG.md` con:
- Cómo acceder (SSH, Browser Terminal)
- IPs (pública, Tailscale)
- Reglas de firewall
- Servicios y puertos
- Dominios y rutas del reverse proxy
- Archivos importantes
- Comandos útiles
- Instrucciones de rollback
- Guía para conectar desde PC nueva (instalar Tailscale, copiar llave, config SSH)

---

## Checklist final

Antes de dar por terminado, verificar TODO:

- [ ] Sitios web responden HTTPS correctamente
- [ ] SSH solo accesible por Tailscale puerto 2222
- [ ] Puerto 22 cerrado
- [ ] Root login deshabilitado
- [ ] Password auth deshabilitado
- [ ] UFW activo con deny incoming
- [ ] Servicios Docker no expuestos innecesariamente (127.0.0.1)
- [ ] Postfix en localhost (si aplica)
- [ ] Fail2Ban activo
- [ ] security-check muestra todo verde
- [ ] Usuario tiene credenciales guardadas
- [ ] Documentación generada

## Notas aprendidas

- Ubuntu 24.04 usa ssh.socket (socket activation) que ignora Port/ListenAddress de sshd_config. Hay que desactivarlo.
- Docker bypasses UFW completamente. Usar 127.0.0.1 en port bindings.
- Traefik con network_mode: host accede a backends vía localhost — bindear a 127.0.0.1 no rompe el ruteo.
- Usar DEBIAN_FRONTEND=noninteractive para evitar prompts interactivos en apt.
- El grupo 'admin' puede preexistir en Ubuntu — usar -g admin al crear el usuario.
