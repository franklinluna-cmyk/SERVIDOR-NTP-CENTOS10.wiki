# Runbook Técnico: Despliegue y Aseguramiento de Servicios de Red en CentOS Stream 10

* **Institución:** Universidad de Cuenca – Carrera de Administración de Infraestructura y Plataformas Tecnológicas
* **Asignatura:** Sistemas Operativos I (Linux) — NRC 4292
* **Docente:** Ing. Jonnathan F. Nivicela A.
* **Laboratorio:** C-007, Campus Balzay
* **Integrantes:** Franklin Andres Luna Arias, Jose Ochoa
* **Periodo Académico:** Septiembre 2026 – Febrero 2027

## Objetivo
Documentar la arquitectura, despliegue, endurecimiento mediante Firewalld y SELinux, pruebas de aceptación y planes de contingencia de los servicios corporativos SSH, NTP, FTP y HTTP implementados sobre CentOS Stream 10.

## Índice de Documentación
* [[00-ARQUITECTURA-Y-MATRIZ]] — Topología lógica, parámetros del entorno y matriz de puertos/seguridad.
* [[01-SSH]] — Administración remota segura con OpenSSH.
* [[02-NTP]] — Sincronización horaria corporativa con Chrony entre CentOS y cliente Windows.
* [[03-FTP]] — Transferencia de archivos con VSFTPD, usuario restringido (`/sbin/nologin`) y chroot.
* [[04-HTTP]] — Despliegue de servidor web Apache HTTPD con contexto SELinux y contenido personalizado.
* [[05-EVIDENCIAS-Y-TROUBLESHOOTING]] — Matriz consolidada de validación y resolución de incidentes.