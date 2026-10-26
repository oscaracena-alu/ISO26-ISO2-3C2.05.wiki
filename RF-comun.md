## **RF - Comunes a todos los usuarios**

| ID &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Nombre | Actor | Descripción detallada |
| :---- | :---- | :---- | :---- |
| RF-COM-01 | Autenticación / Inicio de sesión | Usuario  | Permitir el acceso seguro a la plataforma validando credenciales (mediante usuario / contraseña). |
| RF-COM-02 | Cierre de sesión (Logout) | Usuario  | Finalizar de forma segura la sesión activa del usuario. |
| RF-COM-03 | Consultar y gestionar perfil personal | Usuario  | Visualizar los datos identificativos y de contacto básicos de la cuenta (teléfono, correo, preferencias de idioma o formato). |
| RF-COM-04 | Configurar canal de notificaciones | Usuario  | Seleccionar y actualizar los canales preferidos para la recepción de alertas (correo electrónico, SMS o notificaciones push en la app). |
| RF-COM-05 | Recuperar / Restablecer credenciales | Usuario  | Solicitar la recuperación de acceso o reseteo de contraseña en caso de olvido.. |
| RF-COM-06 | Acceder al registro de consentimientos / Privacidad | Usuario  | Consultar los términos de privacidad, protección de datos (RGPD) y gestionar los consentimientos informados asociados al uso del sistema. |

## Matriz de Trazabilidad: Requisitos Funcionales a Casos de Uso

| ID RF &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Requisito Funcional | ID CU &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Caso de Uso | Actor Principal | Actores Secundarios / Externos | Descripción del Caso de Uso |
| ----- | ----- | ----- | ----- | ----- | ----- | ----- |
| **RF-COM-01** | Autenticación / Inicio de sesión | [[CU-COM-01]] | Iniciar sesión | Usuario | Servidor, SSO Corporativo | Permite validar las credenciales del usuario de forma segura contra el servicio centralizado y obtener el token de acceso/rol correspondiente. |
| **RF-COM-02** | Cierre de sesión (Logout) | **CU-COM-02** | Cerrar sesión | Usuario | Servidor, SSO Corporativo | Invalida el token y finaliza de forma segura la sesión activa en el cliente y el servidor. |
| **RF-COM-03** | Consultar y gestionar perfil personal | **CU-COM-03** | Gestionar perfil personal | Usuario | Servidor | Permite al usuario consultar y actualizar sus datos básicos de contacto (teléfono, correo electrónico y preferencias de idioma/formato). |
| **RF-COM-04** | Configurar canal de notificaciones | **CU-COM-04** | Configurar canal de notificaciones | Usuario | Servidor | Permite seleccionar y guardar las vías prioritarias para la recepción de alertas asistenciales (correo, SMS o notificaciones push). |
| **RF-COM-05** | Recuperar / Restablecer credenciales | **CU-COM-05** | Restablecer credenciales | Usuario | Servidor, SSO Corporativo | Permite solicitar el restablecimiento o desbloqueo de contraseña mediante enlace de verificación al correo corporativo/personal registrado. |
| **RF-COM-06** | Acceder al registro de consentimientos / Privacidad | **CU-COM-06** | Consultar y gestionar consentimientos y privacidad | Usuario | Servidor, HCE | Permite consultar los términos legales (RGPD) y gestionar la aceptación/revocación de consentimientos informados asociados al uso del sistema y sus pruebas. |

## Diagrama UML de los casos de uso

![Diagrama CU Común](img/cu-comunes.png)