# Servicio 04: Servidor Web Apache (httpd)

## Comandos de Despliegue y Etiquetado SELinux
    sudo dnf install -y httpd
    echo "<h1>Servidor Web CentOS Stream - Cristopher (192.168.0.9)</h1>" | sudo tee /var/www/html/index.html
    sudo systemctl enable --now httpd
    sudo firewall-cmd --permanent --add-service=http
    sudo firewall-cmd --reload
    sudo restorecon -Rv /var/www/html

## Evidencias de Validación

### 1. Archivo `index.html` desplegado y servicio `httpd` activo
![Apache httpd activo](https://raw.githubusercontent.com/cristopherzuna07-cloud/Practica-3-Servicios-Red-CentOS/main/10.png)

### 2. Regla `http` en Firewalld y contexto SELinux (`httpd_sys_content_t`)
![Firewalld y SELinux HTTP](https://raw.githubusercontent.com/cristopherzuna07-cloud/Practica-3-Servicios-Red-CentOS/main/11.png)

### 3. Renderizado de `http://192.168.0.9` en el navegador de Windows
![Navegador Windows HTTP](https://raw.githubusercontent.com/cristopherzuna07-cloud/Practica-3-Servicios-Red-CentOS/main/12.png)