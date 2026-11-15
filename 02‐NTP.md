# Servicio 02: Sincronización de Tiempo en Red (Chrony / NTP)

## Comandos de Configuración
    sudo sed -i 's/^#allow 192.168.0.0\/16/allow 192.168.0.0\/24/' /etc/chrony.conf
    sudo systemctl enable --now chronyd
    sudo firewall-cmd --permanent --add-service=ntp
    sudo firewall-cmd --reload

## Evidencias de Validación

### 1. Configuración de `chrony.conf`, estado de `chronyd` y regla `ntp`
![Chrony y Firewalld NTP](https://raw.githubusercontent.com/cristopherzuna07-cloud/Practica-3-Servicios-Red-CentOS/main/4.png)

### 2. Simulación de desfase horario entre CentOS y Windows
![Desfase horario](https://raw.githubusercontent.com/cristopherzuna07-cloud/Practica-3-Servicios-Red-CentOS/main/5.png)

### 3. Sincronización forzada en Windows (`w32tm`) hacia `192.168.0.9`
![Sincronización w32tm](https://raw.githubusercontent.com/cristopherzuna07-cloud/Practica-3-Servicios-Red-CentOS/main/6.png)