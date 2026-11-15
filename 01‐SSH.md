# Servicio 01: Administración Remota Segura (OpenSSH)

## Comandos de Despliegue y Endurecimiento
```bash
sudo dnf install -y openssh-server
sudo systemctl enable --now sshd
sudo firewall-cmd --permanent --add-service=ssh
sudo firewall-cmd --reload
sudo semanage port -l | grep ssh
whoami && hostname && date