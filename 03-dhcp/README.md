# DHCP (Dynamic Host Configuration Protocol)

El servicio **DHCP** permite asignar de forma automática direcciones IP y parámetros de red (máscara de subred, puerta de enlace predeterminada y servidores DNS) a los equipos clientes conectados a nuestra red interna.

---

## 1. Instalación del Rol DHCP

Para habilitar el servicio en Windows Server, sigue estos pasos desde el **Administrador del servidor**:

1. Haz clic en **Administrar** (en la esquina superior derecha) y selecciona **Agregar roles y características**.
2. Avanza en el asistente haciendo clic en **Siguiente**, **Siguiente**, **Siguiente** hasta llegar a la selección de roles.
3. Marca la casilla **Servidor DHCP** y acepta agregar las características requeridas.

![Instalación del rol DHCP](./images/dhcp.png)

4. Continúa haciendo clic en **Siguiente** hasta llegar a la confirmación y presiona **Instalar** y luego **Finalizar** (recuerda completar la autorización de DHCP en el dominio si aparece la notificación en la bandera superior).

---

## 2. Configuración del Servicio

Una vez instalado el rol, procedemos a configurar los rangos de direcciones que entregará el servidor:

1. En el **Administrador del servidor**, dirígete al menú superior **Herramientas** y selecciona **DHCP**.

![Abrir consola DHCP desde Herramientas](./images/configdhcp.png)

2. Dentro de la consola DHCP, desplegamos nuestro servidor y veremos disponibles las opciones para **IPv4** e **IPv6** para gestionar el direccionamiento automático.

![Interfaz de consola DHCP IPv4 e IPv6](./images/dhcpui.png)

3. Haz clic derecho sobre **IPv4** y selecciona **Ámbito nuevo...** para definir el bloque de direcciones IP que se repartirán en la red.

![Crear nuevo ámbito DHCP](./images/ambitonew.png)

### Paso a paso del asistente de Ámbito Nuevo (Subnetting)

Para segmentar nuestra red principal (`192.168.10.0/24`), aplicamos **subnetting** dividiéndola en **2 subredes** con máscara `/25` (`255.255.255.128`):

* **Subred 1 (`192.168.10.0/25`):** Destinada a `RED_VENTAS` (hosts utilizables del `.1` al `.126`, broadcast `.127`).
* **Subred 2 (`192.168.10.128/25`):** Destinada a `RED_ADMIN` (hosts utilizables del `.129` al `.254`, broadcast `.255`).

Configura los datos en el asistente siguiendo este orden:

1. **Nombre del ámbito:** Asigna un nombre descriptivo (por ejemplo, `RED_VENTAS`).
2. **Intervalo de direcciones IP:** Indica la IP inicial y final asignables dentro del rango correspondiente y establece la longitud/máscara de subred (`25` / `255.255.255.128`).
3. **Agregar exclusiones y retraso:** Opcionalmente, excluye direcciones IP que no desees repartir (como la IP del propio servidor o impresoras) y haz clic en **Siguiente**.
4. **Duración de la concesión:** Deja el tiempo por defecto (o ajústalo según la práctica) y presiona **Siguiente**.
5. **Configurar opciones DHCP (Puerta de enlace):** Indica el **Default Gateway** (enrutador), que en este laboratorio apunta a nuestro servidor (`192.168.10.1`), y confirma el servidor DNS.
6. Haz clic en **Siguiente**, **Siguiente** y **Finalizar** (asegurándote de activar el ámbito al terminar).

![Configuración de ámbito y subnetting en DHCP](./images/subneting.png)

---

## 3. Prueba de Conectividad en Equipo Cliente

Para comprobar que el servidor está entregando direcciones automáticamente:

1. Dirígete a la PC cliente del área de ventas (`PC-Ventas`) y verifica que su adaptador de red IPv4 esté configurado para **Obtener una dirección IP automáticamente**.
2. Abre una terminal (`CMD`) y ejecuta `ipconfig` (o `ipconfig /renew` si es necesario) para confirmar que recibió una dirección IP dentro del ámbito configurado, junto con su máscara `/25` y puerta de enlace.

![Comprobación de IP asignada por DHCP en cliente](./images/ipdhcp.png)