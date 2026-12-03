# Prácticas de Administración de Redes Internas con Windows Server 2019 (Desktop Experience)

Este repositorio documenta una serie de prácticas orientadas a la administración de infraestructura y servicios de red interna utilizando **Windows Server 2019 con Experiencia de Escritorio (Desktop Experience)**.

---

## ¿Se usa así en las empresas reales?

**Sí, en gran medida.** En entornos empresariales reales (medianas y grandes organizaciones), **Windows Server 2019** (junto con versiones recientes como 2022) sigue siendo uno de los estándares principales para gestionar redes corporativas internas. 

En la práctica profesional se trabaja de forma híbrida:
* **Desktop Experience (Interfaz Gráfica):** Muy utilizado en servidores de archivos, entornos de escritorio remoto, servidores de aplicaciones o cuando se requiere gestión visual mediante consolas MMC y el Administrador del Servidor.
* **Administración por Terminal (PowerShell / SSH / Server Core):** Utilizado para automatizar tareas repetitivas, gestionar usuarios en lote, auditar servicios y administrar servidores endurecidos sin interfaz gráfica.

Dominar la configuración visual en **Windows Server 2019 Desktop Experience** mientras se complementa con comandos de **PowerShell y SSH** replica exactamente el flujo de trabajo de un administrador de sistemas (SysAdmin).

---

## Servicios y Roles que se abordarán en el Laboratorio

A lo largo de estas prácticas se configurarán y probarán los pilares fundamentales de una intranet empresarial:

### 1. Red Base y Firewall
* **¿Para qué se usa?** Establece la identidad de red del servidor mediante direccionamiento **IP estático**, puerta de enlace y reglas de seguridad en **Windows Defender Firewall** para controlar qué puertos y servicios están accesibles dentro de la red interna.

### 2. Active Directory Domain Services (AD DS)
* **¿Para qué se usa?** Es el corazón de la red empresarial. Permite centralizar la administración de **usuarios, grupos, equipos y políticas de seguridad (GPO)** bajo un dominio corporativo. Gracias a Active Directory, un empleado puede iniciar sesión con su misma cuenta en distintos equipos de la empresa y acceder solo a los recursos autorizados.

### 3. DNS (Domain Name System)
* **¿Para qué se usa?** Traduce nombres fáciles de recordar (como `servidor-archivos.empresa.local` o el nombre del dominio) a direcciones IP internas. Es indispensable para que Active Directory funcione y para que los equipos ubiquen los servicios de la red sin depender de memorizar direcciones IP.

### 4. DHCP (Dynamic Host Configuration Protocol)
* **¿Para qué se usa?** Asigna automáticamente direcciones IP, máscaras de subred, puertas de enlace y servidores DNS a todos los equipos clientes (PCs, laptops, impresoras) que se conectan a la red interna, evitando conflictos de IP y facilitando el crecimiento de la red.

### 5. Escritorio Remoto (RDP - Remote Desktop Protocol)
* **¿Para qué se usa?** Permite a los administradores y usuarios autorizados conectarse de forma remota a la interfaz gráfica del servidor o a sesiones de trabajo centralizadas para administrar sistemas o ejecutar aplicaciones corporativas sin estar físicamente frente al equipo.

### 6. Compartición de Archivos: SMB y FTP
* **SMB (Server Message Block):** Es el protocolo nativo de Windows para compartir carpetas y recursos en red local, trabajando junto con permisos **NTFS** para controlar quién puede leer, escribir o modificar documentos departamentales.
* **FTP (File Transfer Protocol):** Permite la transferencia de archivos entre clientes y el servidor mediante credenciales o acceso controlado, útil para intercambio de ficheros con sistemas heterogéneos o aplicaciones internas.

### 7. IIS (Internet Information Services)
* **¿Para qué se usa?** Es el servidor web de Microsoft. En una red interna se utiliza para alojar intranets corporativas, portales internos, aplicaciones web desarrolladas en .NET/PHP o servicios web accesibles para los empleados de la organización.

---

## Estructura del Laboratorio

1. `01-red-y-firewall` — Direccionamiento estático, diagnóstico de red y reglas de firewall.
2. `02-active-directory-y-dns` — Promoción a Controlador de Dominio, gestión de usuarios/OU y zonas DNS internas.
3. `03-dhcp` — Creación de ámbitos IP, reservas y concesiones automáticas.
4. `04-escritorio-remoto-y-acceso` — Configuración de RDP y permisos de acceso mediante Active Directory.
5. `05-servidor-archivos-smb-y-ftp` — Carpetas compartidas en red, permisos NTFS y servicio FTP.
6. `06-servidor-web-iis` — Despliegue y configuración de sitios web internos con IIS.
