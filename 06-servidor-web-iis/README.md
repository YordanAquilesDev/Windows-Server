# 06 - Servidor Web IIS

## Instalación

La instalación del rol **Servidor web (IIS)** se realiza desde el **Administrador del servidor** mediante **Administrar → Agregar roles y características**, siguiendo el mismo procedimiento habitual de instalación de roles en Windows Server.

## Página web

1. **Preparar el directorio del sitio:** Crea tu página web y guarda la carpeta que la contiene dentro de `C:\inetpub\wwwroot\Pagina_web` (o en la ruta correspondiente dentro de `inetpub\wwwroot`).

   ![Página web en wwwroot](./images/miweb.png)

2. **Abrir el administrador de IIS:** Dirígete al servicio **IIS** previamente instalado desde **Herramientas → Administrador de Internet Information Services (IIS)**.

   ![Agregar página web en IIS](./images/addweb.png)

3. **Agregar y configurar el sitio web:** Selecciona **Agregar sitio web...**, apunta la **Ruta de acceso física** hacia tu directorio en `inetpub\wwwroot\Pagina_web` y completa los datos del formulario.

   ![Formulario de creación de sitio web](./images/formweb.png)

> **Nota sobre conflicto de puertos:** Es común que al iniciar o configurar el nuevo sitio aparezca un aviso indicando que el puerto (por ejemplo, el puerto 80) ya está ocupado, ya que el sitio **Default Web Site** suele estar activo. En ese caso, simplemente **detén** el **Default Web Site** y **reinicia** el sitio web que creaste.