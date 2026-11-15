# Servicio 03: Transferencia de Archivos Segura (vsftpd)

## Comandos de Configuración y Confinamiento (`chroot`)
    sudo dnf install -y vsftpd
    sudo useradd -m -s /sbin/nologin ftp_estudiante
    echo "/sbin/nologin" | sudo tee -a /etc/shells
    sudo systemctl enable --now vsftpd
    sudo firewall-cmd --permanent --add-service=ftp
    sudo firewall-cmd --permanent --add-port=40000-40100/tcp
    sudo firewall-cmd --reload
    sudo setsebool -P ftpd_full_access on

## Evidencias de Validación

### 1. Usuario restringido (`/sbin/nologin`), directivas `chroot` y estado de `vsftpd`
![Configuración vsftpd](https://raw.githubusercontent.com/cristopherzuna07-cloud/Practica-3-Servicios-Red-CentOS/main/7.png)

### 2. Puertos pasivos en Firewalld y booleano SELinux (`ftpd_full_access`)
![Firewalld y SELinux FTP](https://raw.githubusercontent.com/cristopherzuna07-cloud/Practica-3-Servicios-Red-CentOS/main/8.png)

### 3. Acceso FTP autenticado desde MobaXterm
![Sesión FTP MobaXterm](https://raw.githubusercontent.com/cristopherzuna07-cloud/Practica-3-Servicios-Red-CentOS/main/9.png)