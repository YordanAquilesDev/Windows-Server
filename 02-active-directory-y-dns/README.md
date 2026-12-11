# Active-Directory y DNS

## 1. Instalación y Promoción de Active Directory (AD DS)

Para gestionar usuarios, equipos y políticas de forma centralizada, comenzamos instalando el rol de **AD DS**.

### Instalación del Rol
1. Abre el **Administrador del servidor** (*Server Manager*).
2. En la parte superior derecha, haz clic en **Administrar** > **Agregar roles y características**.
3. Avanza en el asistente haciendo clic en **Siguiente** hasta llegar a la sección de *Roles de servidor*.
4. Busca y marca la casilla **Servicios de dominio de Active Directory** (AD DS).
5. Haz clic en **Siguiente**, luego en **Instalar** y finalmente en **Cerrar** cuando termine el proceso.

### Promoción a Controlador de Dominio
1. Una vez instalado el rol, aparecerá un icono de advertencia (bandera amarilla) en la barra superior del Administrador del servidor. Haz clic en ella y selecciona **Promover este servidor a controlador de dominio**.

   ![Promover servidor a controlador de dominio](./images/adds.png)

2. En el asistente de configuración de implementación, selecciona **Agregar un nuevo bosque** (ya que este será el servidor principal de nuestra red) y escribe el nombre de tu dominio raíz (por ejemplo: `empresa.local`).

   ![Agregar un nuevo bosque](./images/bosque.png)

3. Haz clic en **Siguiente**.
4. Establece una contraseña segura para el **Modo de restauración de servicios de directorio (DSRM)** y haz clic en **Siguiente**.
5. Continúa con **Siguiente** hasta verificar el nombre de dominio **NetBIOS** (puedes dejar el que se genera por defecto o escribir uno corto) y vuelve a dar clic en **Siguiente**.
6. Avanza en las pantallas de rutas y revisión con **Siguiente**, y finalmente haz clic en **Instalar**.
7. Al terminar la instalación, el servidor solicitará **reiniciarse automáticamente** para aplicar los cambios.

---
## 2.Instalacion de DNS
es usado para controlar los ips y facil de recordad ya sea para paginas web internas de la empresa con dominios
### Instalación del Rol
los pasos son similares a la instalacion de active directory
 ahora en rol buscamos y marcamos dns
  ![Agregar un nuevo rol dns](./images/dns.png)

 continamos e instalamos
 este nos servira para crear los dominios internos de los servicios web que consumiran los departamentos de ventas o otro autorizado 
 * como verificar si lo tenemos  nos dirigimosa herramientas
 click buscamos DNS click
  ![Agregar un nuevo rol dns](./images/dnspanel.png)

  aca se aran las configuraciones de dns para ips de  servicios web

