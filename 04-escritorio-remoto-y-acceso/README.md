# 04 - Escritorio Remoto y Acceso (RDS / RDP)

El manejo de usuarios, permisos y acceso remoto es una de las tareas más utilizadas en el área de TI para administrar redes internas (LAN) y dar soporte centralizado a los equipos cliente.

---

## 1. Instalar el servicio de Escritorio Remoto

1. Abre el **Administrador del servidor** (*Server Manager*).
2. En la parte superior derecha, haz clic en **Administrar** y selecciona **Agregar roles y características**.
3. Avanza con **Siguiente** hasta llegar a la sección de **Roles de servidor** y marca **Servicios de Escritorio remoto** (*Remote Desktop Services*).

![Selección del rol Servicios de Escritorio Remoto](./images/rds.png)

4. Continúa con **Siguiente**, agrega las características requeridas cuando el asistente lo solicite e inicia la instalación.

> **Nota:** Para administraciones básicas de laboratorio y soporte remoto de hasta dos sesiones simultáneas, también basta con habilitar el **Escritorio remoto** directamente en las propiedades del sistema del servidor sin desplegar toda la granja RDS.

---

## 2. Crear un usuario en Active Directory

Para que los colaboradores puedan iniciar sesión en los equipos unidos al dominio, creamos sus cuentas de usuario centralizadas en el servidor:

1. En el **Administrador del servidor**, abre el menú **Herramientas** (parte superior derecha), baja hasta el final y selecciona **Usuarios y equipos de Active Directory**.
2. Despliega tu dominio, haz clic derecho sobre la carpeta **Users** (o la Unidad Organizativa correspondiente) y selecciona **Nuevo** > **Usuario**.
3. Completa los campos de nombre, apellidos y **nombre de inicio de sesión del usuario** (por ejemplo, `ventas1@yordan.dev.com`).
4. Asigna una contraseña segura (recuerda bien tanto el usuario como la contraseña para probar el inicio de sesión más adelante) y finaliza el asistente.

![Creación de nuevo usuario en Active Directory](./images/adduser.png)

---

## 3. Unir una PC cliente al dominio (AD DS)

Usaremos como ejemplo el equipo cliente **`PC-VENTAS`** (con edición Windows 10/11 Pro o Enterprise):

1. En `PC-VENTAS`, asegúrate de que su DNS apunte a la IP del servidor (`192.168.10.1`) y dirígete a **Configuración** > **Sistema** > **Acerca de**.
2. Haz clic en el enlace **Configuración avanzada del sistema**.

![Configuración avanzada del sistema en el cliente](./images/sistema.png)

3. En la ventana **Propiedades del sistema**, ve a la pestaña **Nombre de equipo** y haz clic en el botón **Cambiar...**.
4. En la sección **Miembro de**, selecciona **Dominio**, escribe el nombre de tu dominio de Active Directory (por ejemplo, `YORDAN.DEV.COM`) y haz clic en **Aceptar**.

![Unión del equipo al dominio de Active Directory](./images/adddomain.png)

5. El sistema solicitará credenciales autorizadas para unir equipos al dominio: ingresa el usuario y contraseña del **Administrador del servidor** y acepta.
6. Reinicia la PC cliente cuando Windows lo solicite.
7. Al volver a encender, selecciona **Otro usuario** en la pantalla de bloqueo e inicia sesión utilizando el usuario de Active Directory que creaste en el paso anterior.

![Inicio de sesión con cuenta de dominio en el cliente](./images/login.png)

> **Dato:** Este mismo modelo de identidad centralizada y unión a dominio es la base que se utiliza en entornos corporativos híbridos y en la nube con **Microsoft Entra ID (antes Azure AD)**.

---

## 4. Conectarse por Escritorio Remoto (RDP)

Una vez que `PC-VENTAS` forma parte del dominio (por ejemplo, con la IP `192.168.10.100`), probamos el acceso remoto desde el servidor hacia el equipo cliente:

### Paso A: Habilitar Escritorio Remoto en el equipo cliente (`PC-VENTAS`)
1. Si el Escritorio Remoto está deshabilitado en `PC-VENTAS`, abre nuevamente **Configuración avanzada del sistema** (o ejecuta `sysdm.cpl`).
2. Ve a la pestaña **Acceso remoto**, marca la opción **Permitir las conexiones remotas a este equipo**, haz clic en **Aplicar** y luego en **Aceptar** *(requiere credenciales de administrador local o del dominio)*.

### Paso B: Iniciar la conexión desde el Servidor
1. En el **Servidor**, abre el menú Inicio, escribe **Conexión a Escritorio remoto** (o ejecuta `mstsc`) y ábrelo.

![Ejecutar Conexión a Escritorio Remoto](./images/remotedepsktok.png)

2. Escribe la dirección IP de `PC-VENTAS` (`192.168.10.100`) y haz clic en **Conectar**.

![Ingreso de la IP del equipo cliente PC-VENTAS](./images/pc-ventasip.png)

3. Ingresa las credenciales de una cuenta autorizada (por defecto, los administradores del dominio tienen acceso; si deseas que entre un usuario estándar, debes agregarlo previamente en el botón **Seleccionar usuarios...** de la pestaña *Acceso remoto* del cliente).
4. Acepta el certificado de seguridad si aparece la advertencia y tendrás control gráfico completo sobre la sesión remota.

![Sesión activa de Escritorio Remoto](./images/drs.png)

### Evidencia de conexión entre equipos (`PC-ADMIN` → `PC-VENTAS`)

Como prueba adicional dentro del dominio `YORDAN.DEV.COM`, verificamos la conexión remota de punto a punto desde el equipo del área administrativa (`PC-ADMIN`) hacia el equipo del área de ventas (`PC-VENTAS`):

1. Iniciamos la solicitud de conexión hacia el equipo destino mediante su nombre o dirección IP:

![Conectando al dispositivo PC-VENTAS](./images/drsp2p.png)

2. Tras validar las credenciales autorizadas del dominio, se establece la sesión remota con éxito:

![Conexión exitosa desde PC-ADMIN hacia PC-VENTAS](./images/drsadmin-ventas.png)

