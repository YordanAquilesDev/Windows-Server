# 05 - Servidor de Archivos SMB y FTP

En este módulo configuramos dos servicios fundamentales para la transferencia y gestión centralizada de archivos dentro de una red interna (`192.168.10.0/24`) bajo el dominio `YORDAN.DEV.COM`: **SMB (Carpetas compartidas)** para el acceso transparente en red local y **FTP (sobre IIS)** para transferencia controlada por protocolos estándar.

---

## 1. Compartir Archivos mediante SMB

El protocolo **SMB (*Server Message Block*, puerto TCP 445)** permite compartir carpetas en la red local integrando los permisos de usuarios y grupos de **Active Directory**.

### 1.1. Creación de directorios base

1. En el disco local `C:\` del servidor, creamos una carpeta raíz llamada `compartida`.
2. Dentro de `C:\compartida`, creamos los directorios correspondientes a cada departamento: **`Ventas`** y **`Administracion`**.

![Creación de directorios en C:\compartida](./images/directory.png)

### 1.2. Compartir el directorio `Ventas`

1. Hacemos clic derecho sobre la carpeta **`Ventas`** y seleccionamos **Conceder acceso a** > **Usuarios específicos...** (o desde **Propiedades** > pestaña **Compartir**).

![Opción para compartir la carpeta Ventas](./images/compartir.png)

2. Agregamos al usuario autorizado para este departamento: seleccionamos a **`Yordan`** (además de los administradores y el propietario del directorio) y definimos su nivel de permisos (Lectura o Lectura/Escritura).

![Asignación de permisos al usuario Yordan en Ventas](./images/yordanventas.png)

3. Nos dirigimos a la máquina cliente donde ha iniciado sesión el usuario **`Yordan`**, abrimos el **Explorador de archivos**, vamos a **Red** y en la barra de direcciones escribimos la ruta UNC del servidor:
   ```text
   \\192.168.10.1\Ventas
   ```

![Ruta de red del recurso compartido Ventas](./images/ventas-server.png)

4. Automáticamente se despliegan los archivos almacenados dentro de la carpeta compartida según los permisos asignados.

![Acceso exitoso a Ventas desde el equipo cliente](./images/ventas-client.png)

### 1.3. Compartir el directorio `Administracion`

1. Repetimos el mismo procedimiento sobre la carpeta **`Administracion`**, pero en esta ocasión autorizamos al usuario **`Aquiles`** como responsable del acceso a este directorio.

![Asignación de permisos al usuario Aquiles en Administracion](./images/aquilesadmin.png)

2. Desde el equipo cliente con la sesión de **`Aquiles`**, abrimos el Explorador de archivos e ingresamos en la barra de direcciones:
   ```text
   \\192.168.10.1\Administracion
   ```

3. El sistema valida las credenciales del dominio y muestra los archivos expuestos por el servidor para el área administrativa.

![Acceso exitoso a Administracion desde el equipo cliente](./images/aquiles-admin.png)

---

## 2. Servidor FTP en IIS

El servicio **FTP (*File Transfer Protocol*, puerto TCP 21)** se administra dentro del rol **IIS (*Internet Information Services*)** de Windows Server.

### 2.1. Instalación del servicio FTP

1. En el **Administrador del servidor**, vamos a **Administrar** > **Agregar roles y características**.
2. Avanzamos hasta **Roles de servidor**, desplegamos **Servidor web (IIS)** > **Servidor FTP** y marcamos **Servicio FTP**.
3. Continuamos con **Siguiente** hasta completar la instalación.

### 2.2. Configuración del sitio FTP

1. Abrimos el menú **Herramientas** y seleccionamos **Administrador de Internet Information Services (IIS)**.
2. Desplegamos el nodo del servidor, hacemos clic derecho sobre **Sitios** y seleccionamos **Agregar sitio FTP...**.

![Agregar nuevo sitio FTP en IIS](./images/addFTP.png)

3. Asignamos un nombre al sitio FTP, apuntamos la **Ruta de acceso física** hacia `C:\compartida`, seleccionamos la IP del servidor (`192.168.10.1`, puerto `21`), marcamos **Sin SSL**, habilitamos la **Autenticación básica** y configuramos las **Reglas de autorización** y permisos NTFS correspondientes hasta finalizar el asistente.

![Configuración de enlace, SSL y autorización del sitio FTP](./images/ftp.png)

> **Nota técnica:** Para que el sitio FTP funcione correctamente con los permisos por departamento, es necesario que los usuarios cuenten tanto con **Reglas de autorización en IIS** como con **permisos NTFS (pestaña *Seguridad*)** sobre sus respectivas carpetas físicas, además de habilitar el tráfico FTP en el **Firewall de Windows** (`StatefulFtp`).

### 2.3. Prueba de acceso desde el equipo cliente (`PC-ADMIN`)

1. Desde el equipo cliente (`PC-ADMIN`), abrimos el **Explorador de archivos** e ingresamos en la barra de direcciones la URL del servidor FTP:
   ```text
   ftp://192.168.10.1/
   ```

![Conexión inicial a la raíz del servidor FTP](./images/ftpok.png)

2. Al intentar ingresar al directorio **`Ventas`** sin las credenciales correspondientes, el servidor bloquea el acceso (error de permisos / solicitud de autenticación), ya que el usuario actual no está autorizado para esa carpeta.
3. A continuación, intentamos acceder al directorio **`Administracion`**, donde el servidor solicita iniciar sesión con una cuenta autorizada (`Aquiles`).

![Solicitud de credenciales para acceder al directorio Administracion](./images/loginftp.png)

4. Tras ingresar el usuario y contraseña válidos del dominio, se establece la conexión y se muestran los recursos del directorio **`Administracion`**.

![Acceso exitoso al directorio Administracion mediante FTP](./images/endftp.png)