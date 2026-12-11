# 01. Red y Firewall (Configuración Base)

En una red interna empresarial, el primer paso es configurar el servidor principal para que sea centralizado y escalable. En esta sección veremos  cómo asignar el direccionamiento IP estático del servidor.
---

## 1.1 . Configuración de Red del Servidor (IP Estática)

Una vez reiniciado el servidor, el siguiente paso es asignarle una dirección IP fija. Por estándar en redes, las primeras direcciones útiles se reservan para servidores y routers.

Para este laboratorio utilizaremos el segmento de red **`192.168.10.0/24`** (máscara `255.255.255.0`):
* **Dirección de red:** `192.168.10.0`
* **IP del Servidor Principal:** `192.168.10.1`
* **Dirección de Broadcast:** `192.168.10.255`

### Pasos para asignar la IP estática

1. Dentro del *Administrador del servidor*, dirígete al panel izquierdo y haz clic en **Servidor local**.
2. Ubica la opción **Ethernet** (que inicialmente dirá *Dirección IPv4 asignada por DHCP*) y haz clic sobre ella.

   ![Acceso a configuración Ethernet](./images/ip.png)

3. En la ventana de *Conexiones de red*, haz clic derecho sobre la interfaz **Ethernet** y selecciona **Propiedades**.

   ![Propiedades del adaptador Ethernet](./images/ipropiedades.png)

4. Selecciona **Protocolo de Internet versión 4 (TCP/IPv4)** y haz clic en el botón **Propiedades**.

   ![Propiedades de IPv4](./images/ipv4propiedades.png)

5. Marca la opción **Usar la siguiente dirección IP** y rellena los campos correspondientes (puedes adaptar el rango según la red de tu laboratorio):
   * **Dirección IP:** `192.168.10.1`
   * **Máscara de subred:** `255.255.255.0`
   * **Servidor DNS preferido:** `127.0.0.1` (o `192.168.10.1`, ya que este servidor gestionará el DNS interno).

   ![Configuración de parámetros IPv4](./images/ipconfiguration.png)

6. Haz clic en **Aceptar** y luego en **Cerrar**. El sistema comenzará a identificar la red; si aparece alguna ventana adicional o asistente de red, puedes cerrarlo o cancelar. Verás que la interfaz ya cuenta con su dirección estática configurada.

   ![Verificación de red configurada](./images/redinterna.png)

7. Vuelve al apartado **Servidor local** y actualiza la vista. La configuración debería verse similar a la siguiente imagen (es normal que algunos servicios aparezcan detenidos o en rojo al inicio mientras terminan de arrancar tras el reinicio).

   ![Estado final en Servidor Local](./images/configuracion.png)

---

## 1.3. Conectividad entre Equipos

En esta etapa realizaremos pruebas de comunicación entre los equipos clientes y el servidor principal para validar que toda la red interna responde correctamente.

### Configuración y prueba en `PC-Ventas`

1. Configuramos la dirección IP estática del equipo cliente de ventas como **`192.168.10.10`** (apuntando al servidor DNS `192.168.10.1`).

   ![Estado IP PC-Ventas](./images/pc-ventas.png)

2. Guardamos los cambios haciendo clic en **Aceptar**, abrimos el símbolo del sistema (`cmd`) y ejecutamos un `ping` hacia el servidor (`192.168.10.1`) para comprobar la conectividad.

   ![Estado conectividad PC-Ventas a servidor](./images/ping.png)

### Configuración y prueba en `PC-Admin`

1. Repetimos el mismo procedimiento de direccionamiento IP estático en el equipo de administración (`PC-Admin`, por ejemplo con una IP dentro de su rango asignado).

   ![Estado IP PC-Admin](./images/pc-admin.png)

2. Verificamos la conectividad desde `PC-Admin` hacia el servidor mediante `ping`.

   ![Estado conectividad PC-Admin a servidor](./images/ping-admin.png)

### Prueba de conectividad entre clientes (PC a PC)

Finalmente, realizamos un `ping` directo entre `PC-Ventas` y `PC-Admin` para corroborar que existe comunicación fluida en toda la red interna.

![Estado conectividad PC-Ventas a PC-Admin](./images/pingpc.png)

---

## 1.4. Firewall entre Subredes (Control de Acceso por Departamento)

En las redes internas empresariales es habitual segmentar las direcciones IP por departamentos (subredes o rangos asignados). Dado que todos los equipos se conectan a uno o varios servidores centrales, representa un riesgo de seguridad permitir que un área acceda a servicios que no le corresponden.

Por ejemplo, el departamento de **Ventas** solo necesita acceso a aplicativos web (publicados en **IIS**) o herramientas de trabajo específicas, pero **no** debería tener acceso a servicios administrativos o de transferencia directa como **Escritorio Remoto (RDP)**, **FTP** o consola remota hacia otros equipos. Para restringir o habilitar servicios específicos según el segmento de red, utilizamos **Windows Defender Firewall**.

### Creación de regla por rango de red (Ejemplo: Puerto 22 / SSH)

1. Presiona la combinación de teclas `Win + R`, escribe **`wf.msc`** y pulsa **Enter** para abrir *Firewall de Windows Defender con seguridad avanzada*.
2. En el panel izquierdo, haz clic en **Reglas de entrada** y en el panel derecho selecciona **Nueva regla...**.

   ![Estado reglas de entrada Firewall](./images/wfentreda.png)

3. Selecciona el tipo de regla **Puerto** para controlar la conexión TCP/UDP y haz clic en **Siguiente**.

   ![Estado selección de puerto Firewall](./images/wfpuerto.png)

4. Para este ejemplo configuraremos el acceso al puerto **22** (SSH - *Secure Shell*):
   * Selecciona el protocolo **TCP**.
   * En *Puertos locales específicos*, escribe **`22`** y haz clic en **Siguiente**.
   * Selecciona la acción correspondiente (por ejemplo, **Permitir la conexión** o **Permitir la conexión si es segura**, según el nivel de autenticación requerido) y finaliza el asistente asignando un nombre descriptivo a la regla.

### Configuración del ámbito (Subredes de Ventas y Administración)

1. Haz clic derecho sobre la regla recién creada, selecciona **Propiedades** y dirígete a la pestaña **Ámbito** (*Scope*).

   ![Estado configuración de ámbito Firewall](./images/R_SHELL.png)

2. En la sección **Dirección IP remota**, definimos los rangos de subred correspondientes a cada departamento:
   * **Subred de Ventas (`192.168.10.0` – `192.168.10.128`):** Rango asignado a los equipos del área comercial.
   * **Subred de Administración (`192.168.10.129` – `192.168.10.255`):** Rango reservado para los equipos de TI y administración.

3. *(Opcional)* En la pestaña **Usuarios** o **Equipos autorizados**, puedes especificar qué cuentas de usuario tienen permiso para utilizar esta regla (la creación y gestión de estos usuarios del dominio la veremos en el módulo de **Active Directory**).