# Servicio 01: Administración Remota Segura (OpenSSH)

## Comandos de Despliegue y Endurecimiento
    sudo dnf install -y openssh-server
    sudo systemctl enable --now sshd
    sudo firewall-cmd --permanent --add-service=ssh
    sudo firewall-cmd --reload
    sudo semanage port -l | grep ssh
    whoami && hostname && date

## Evidencias de Validación

### 1. Estado del servicio `sshd` e interfaz de red
![Servicio sshd activo](https://raw.githubusercontent.com/cristopherzuna07-cloud/Practica-3-Servicios-Red-CentOS/main/1.png)

### 2. Reglas en Firewalld y contexto SELinux (`ssh_port_t`)
![Firewalld y SELinux SSH](https://raw.githubusercontent.com/cristopherzuna07-cloud/Practica-3-Servicios-Red-CentOS/main/2.png)

### 3. Conexión remota desde cliente MobaXterm
![Sesión SSH MobaXterm](https://raw.githubusercontent.com/cristopherzuna07-cloud/Practica-3-Servicios-Red-CentOS/main/3.png)