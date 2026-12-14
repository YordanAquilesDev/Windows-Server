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

1. Una vez instalado el rol, aparecerá un icono de advertencia (bandera amarilla) en la barra superior del **Administrador del servidor**. Haz clic en ella y selecciona **Promover este servidor a controlador de dominio**.

   ![Promover servidor a controlador de dominio](./images/adds.png)

2. En el asistente de configuración de implementación, selecciona **Agregar un nuevo bosque** (ya que este será el servidor principal de la red interna) y escribe el nombre de tu dominio raíz (por ejemplo: `empresa.local`).

   ![Agregar un nuevo bosque](./images/bosque.png)

3. Haz clic en **Siguiente**.
4. Establece una contraseña segura para el **Modo de restauración de servicios de directorio (DSRM)** y haz clic en **Siguiente**.
5. Continúa con **Siguiente** hasta verificar el nombre de dominio **NetBIOS** (puedes conservar el generado por defecto o escribir un nombre corto) y haz clic en **Siguiente**.
6. Avanza por las pantallas de rutas y revisión con **Siguiente**, y finalmente haz clic en **Instalar**.
7. Al finalizar el proceso, el servidor solicitará **reiniciarse automáticamente** para aplicar los cambios.

### Usuarios

Una de las principales utilidades de **Active Directory** es centralizar el control de usuarios y equipos dentro de una red empresarial. A continuación verás cómo crear un usuario y probar su primer inicio de sesión:

1. En el servidor, abre **Herramientas** (en la esquina superior derecha), desplázate hacia abajo y entra en **Usuarios y equipos de Active Directory**.
2. Dentro de la carpeta **Users**, haz clic derecho y selecciona **Nuevo** > **Usuario**.

   ![Abrir menú para crear nuevo usuario en Active Directory](./images/adduser.png)

3. Completa los campos del formulario con los datos del usuario y su nombre de inicio de sesión.

   ![Formulario de creación de usuario](./images/formuser.png)

4. Asigna una contraseña, marca la casilla **El usuario debe cambiar la contraseña en el siguiente inicio de sesión** y finaliza la creación. Luego, desde el equipo cliente **`admin-pc`**, inicia sesión con la cuenta recién creada.

   ![Inicio de sesión con el nuevo usuario en admin-pc](./images/login.png)

5. Al ser el primer inicio de sesión, el sistema solicitará cambiar la contraseña temporal.

   ![Solicitud de cambio de contraseña](./images/updatepassword.png)

6. Confirma la nueva contraseña y acepta el aviso de cambio realizado.

   ![Confirmación de cambio de contraseña](./images/confirm.png)

7. Una vez completado el cambio, se cargará el escritorio y el usuario quedará conectado dentro del dominio.

   ![Sesión iniciada correctamente en el dominio](./images/loginok.png)

### Grupos

La principal utilidad de los grupos en **Active Directory** es administrar permisos y políticas para múltiples usuarios en conjunto, sin tener que configurar cada cuenta de manera individual.

1. En **Usuarios y equipos de Active Directory**, haz clic derecho sobre la carpeta **Users** (o sobre una **Unidad Organizativa** creada previamente, cuyo procedimiento de creación es similar al de usuarios y grupos) y selecciona **Nuevo** > **Grupo**.

   ![Crear nuevo grupo en Active Directory](./images/newgroup.png)

2. Completa el formulario asignando el nombre del grupo (por ejemplo, `GG_ADMIN`), define el ámbito y tipo de grupo, y haz clic en **Aceptar**.

   ![Formulario de creación de grupo](./images/formgroup.png)

3. Una vez creado el grupo, es necesario agregar sus miembros. Haz clic derecho sobre el grupo, selecciona **Propiedades**, ve a la pestaña **Miembros** y haz clic en **Agregar...**.

   ![Agregar miembros a las propiedades del grupo](./images/addmenber.png)

4. Escribe las iniciales o el nombre del usuario que deseas añadir (por ejemplo, `Yordan`) y haz clic en **Comprobar nombres** para que el directorio lo localice automáticamente; luego haz clic en **Aceptar**.

   ![Búsqueda y selección del usuario Yordan para el grupo](./images/yordangroup.png)

5. Para verificar que la asignación se realizó correctamente, abre las **Propiedades** del usuario **Yordan** y revisa la pestaña **Miembro de**, donde aparecerá listado tanto en **`GG_ADMIN`** como en **`Usuarios del dominio`**.

   ![Verificación de pertenencia al grupo GG_ADMIN](./images/yordan-menber.png)

### Administrador de Grupo

En toda red empresarial suele existir un responsable principal por cada área o grupo. Para delegar esa gestión sin otorgar privilegios globales sobre todo el dominio, el administrador principal puede designar a un usuario como encargado exclusivo de un grupo específico:

1. En **Usuarios y equipos de Active Directory**, haz clic derecho sobre el grupo deseado (por ejemplo, `GG_ADMIN`) y selecciona **Propiedades**.
2. Ve a la pestaña **Administrado por**, haz clic en **Cambiar...** y busca la cuenta del usuario que asumirá la administración del grupo.

   ![Asignación del administrador del grupo en Active Directory](./images/admingroup.png)

3. Haz clic en **Aceptar** para guardar los cambios. A partir de ese momento, el usuario designado podrá agregar o quitar miembros únicamente dentro de ese grupo, sin tener control sobre el resto de grupos ni configuraciones del servidor.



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

