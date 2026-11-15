Welcome to the Practica-3-Servicios-Red-CentOS wiki!# Práctica 3: Despliegue y Aseguramiento de Servicios de Red en CentOS Stream

**Autores:** Cristopher Zuña y Fabian Rodriguez  
**Institución:** UCuenca TecAzuay — Tecnología Superior en Administración de Infraestructura y Plataformas Tecnológicas

---

## Arquitectura del Entorno
* **Hipervisor:** Oracle VM VirtualBox (Adaptador de red en modo puente / *Bridge*)
* **Servidor:** CentOS Stream (`192.168.0.9/24`, interfaz `enp0s3`)
* **Cliente de Validación:** Windows (MobaXterm, `w32tm`, Navegador Web)
* **Seguridad Perimetral:** `firewalld` (Zona `public`) + SELinux (`Enforcing`)

---

## Índice de Servicios Documentados
1. **[01 - Administración Remota Segura (SSH)](01-SSH)** — Puerto `22/TCP`
2. **[02 - Sincronización de Tiempo en Red (NTP)](02-NTP)** — Puerto `123/UDP`
3. **[03 - Transferencia de Archivos Segura (FTP)](03-FTP)** — Puerto `21/TCP` + Pasivos `40000-40100/TCP`
4. **[04 - Servidor Web Apache (HTTP)](04-HTTP)** — Puerto `80/TCP`

---

## Informe Técnico Completo (PDF)
* **[Descargar / Ver Informe Técnico en PDF (Práctica 3)](https://github.com/cristopherzuna07-cloud/Practica-3-Servicios-Red-CentOS/blob/main/Informe_Practica_3_Servicios_Red_Zuna_Rodriguez.pdf)**