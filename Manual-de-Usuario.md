# 📖 Manual de Usuario — Sistema de Gestión de Radiodiagnóstico (SESCAM)

Bienvenido al **Manual de Usuario** del **Sistema Integral de Gestión de Radiodiagnóstico e Imagen Médica**. Esta guía está diseñada para ayudar a los distintos perfiles de usuario (**Personal de Admisión**, **Médicos**, **Pacientes** y **Administradores del Sistema**) a utilizar la aplicación en su día a día.

> [!NOTE]
> **Estado del manual:** Este documento refleja las funcionalidades actualmente implementadas en la plataforma (versión `v0.1.0-alpha` e incrementos de la Línea Base de la Arquitectura). Las funcionalidades marcadas como *(En desarrollo)* corresponden a casos de uso planificados para próximas iteraciones.

---

## 📑 Índice de Contenidos

1. [Acceso al Sistema y Primeros Pasos](#-1-acceso-al-sistema-y-primeros-pasos)
   * [1.1. Clientes disponibles (Web y Escritorio)](#11-clientes-disponibles-web-y-escritorio)
   * [1.2. Iniciar sesión](#12-iniciar-sesión)
   * [1.3. Panel Principal y cierre de sesión](#13-panel-principal-y-cierre-de-sesión)
2. [Guía para Personal de Admisión / Administrativo](#-2-guía-para-personal-de-admisión--administrativo)
   * [2.1. Búsqueda y consulta de pacientes](#21-búsqueda-y-consulta-de-pacientes)
   * [2.2. Dar de alta a un nuevo paciente](#22-dar-de-alta-a-un-nuevo-paciente)
   * [2.3. Asignar cita para prueba solicitada](#23-asignar-cita-para-prueba-solicitada)
   * [2.4. Otras operaciones de admisión (En desarrollo)](#24-otras-operaciones-de-admisión-en-desarrollo)
3. [Guía para Médicos (Prescriptores y Radiólogos)](#-3-guía-para-médicos-prescriptores-y-radiólogos)
   * [3.1. Prescribir o solicitar una prueba diagnóstica](#31-prescribir-o-solicitar-una-prueba-diagnóstica)
   * [3.2. Registrar la realización de una prueba en sala e incidencias](#32-registrar-la-realización-de-una-prueba-en-sala-e-incidencias)
   * [3.3. Otras operaciones clínicas (En desarrollo)](#33-otras-operaciones-clínicas-en-desarrollo)
4. [Guía para Pacientes](#-4-guía-para-pacientes)
5. [Guía para Administradores del Sistema](#-5-guía-para-administradores-del-sistema)
   * [5.1. Panel de Administración](#51-panel-de-administración)
   * [5.2. Gestión de Roles y Permisos (RBAC)](#52-gestión-de-roles-y-permisos-rbac)
   * [5.3. Gestión del Catálogo de Tipos de Prueba](#53-gestión-del-catálogo-de-tipos-de-prueba)
   * [5.4. Otras operaciones de administración (En desarrollo)](#54-otras-operaciones-de-administración-en-desarrollo)
6. [Preguntas Frecuentes (FAQ) y Resolución de Problemas](#-6-preguntas-frecuentes-faq-y-resolución-de-problemas)

---

## 🔐 1. Acceso al Sistema y Primeros Pasos

### 1.1. Clientes disponibles (Web y Escritorio)
La plataforma dispone de dos aplicaciones cliente que se conectan al mismo servidor central:
* **Cliente Web (`cliente-web`):** Accesible desde cualquier navegador web moderno (Chrome, Firefox, Edge) sin necesidad de instalación local.
* **Cliente de Escritorio (`cliente-desktop`):** Aplicación nativa Java Swing para puestos clínicos y administrativos que ofrece la misma operativa funcional con almacenamiento seguro de sesión en local.

### 1.2. Iniciar sesión
Al abrir la aplicación (pantalla **Acceso al Sistema — Servicio de Radiodiagnóstico**), siga estos pasos:

1. Introduzca su **Usuario / Identificador** (por ejemplo, `doctor.garcia`, DNI o código asignado).
2. Introduzca su **Contraseña**. En el cliente web puede pulsar el icono del ojo (`Mostrar contraseña`) para verificar lo que ha escrito.
3. Pulse el botón **Iniciar Sesión**.

**¿Qué puede ocurrir al intentar acceder?**
* **Credenciales correctas:** Accederá automáticamente al **Panel Principal** adaptado a su perfil.
* **Campos vacíos:** El sistema le avisará antes de enviar la petición para que complete los datos obligatorios.
* **Credenciales incorrectas:** Se mostrará el mensaje *"Credenciales no válidas"* y podrá volver a intentarlo.
* **Cuenta bloqueada o inactiva:** Si supera el límite de intentos fallidos o su cuenta está dada de baja, el acceso será denegado y deberá utilizar el enlace *¿Olvidó su contraseña? (Restablecer acceso)* *(funcionalidad en desarrollo)* o contactar con el Administrador del Sistema.

### 1.3. Panel Principal y cierre de sesión
Una vez autenticado, accederá al **Panel Principal**:
* En la cabecera superior derecha verá su **nombre de usuario**, su **rol activo** y el botón **Cerrar sesión**.
* En el cuerpo principal verá una tarjeta de bienvenida con el estado de su sesión (y su tiempo de expiración) y la sección **Módulos disponibles**, donde solo aparecerán las herramientas autorizadas para su perfil.
* Para abandonar la aplicación de forma segura, especialmente en puestos compartidos, pulse siempre **Cerrar sesión**.

---

## 🏥 2. Guía para Personal de Admisión / Administrativo

El personal de admisión gestiona el censo de pacientes y la programación de citas diagnósticas.

### 2.1. Búsqueda y consulta de pacientes
Desde el **Panel Principal**, acceda al módulo **Maestro de pacientes** (*Búsqueda y Consulta de Pacientes*):

1. En el formulario superior puede combinar uno o varios filtros multicriterio:
   * **DNI / NIE** (ej. `12345678Z`).
   * **Código SIP** (ej. `12345678`).
   * **Nombre o apellidos** (ej. `Pérez García`).
   * **Fecha de nacimiento** (formato `AAAA-MM-DD`, o mediante el botón de calendario).
   * **Estado** (*Todos*, *Activos*, *Inactivos*).
2. Pulse **Buscar** para consultar el censo.

![Formulario de búsqueda de pacientes](img/screenshots/web/cu-adm-10-admision-search-patient.png)

3. En la tabla de resultados se mostrarán los pacientes coincidentes.

![Resultados de la búsqueda de pacientes](img/screenshots/web/cu-adm-10-admision-search-patient-results.png)

4. Pulse sobre la acción de consulta de un registro para abrir la **ficha de detalle del paciente** y revisar sus datos personales, administrativos y de contacto.

![Ficha de detalle del paciente](img/screenshots/web/cu-adm-10-admision-search-patient-details.png)

### 2.2. Dar de alta a un nuevo paciente
Desde la misma pantalla de **Maestro de pacientes**, utilice el botón para **dar de alta un nuevo paciente**:
1. Complete los datos obligatorios de identificación (DNI/NIE, SIP, nombre, apellidos, fecha de nacimiento, género y datos de contacto).
2. Confirme el registro. El sistema validará que no exista un duplicado con el mismo DNI o SIP y añadirá al paciente al censo en estado activo.

### 2.3. Asignar cita para prueba solicitada
Desde el **Panel Principal**, acceda a **Asignación de citas** (*Asignar cita para prueba solicitada*):

**Condiciones previas:**
* La prescripción médica debe encontrarse en estado **pendiente de cita**.
* La sala elegida debe estar operativa y ser compatible con la modalidad de la prueba (por ejemplo, TAC, RM, Rx).
* La franja operativa de citación es de **lunes a viernes, de 08:00 a 20:00**, en una fecha y hora futura.

**Pasos:**
1. Introduzca el **ID de la Prescripción** pendiente de cita.
2. Introduzca el **ID de la Sala** compatible.
3. Seleccione la **Fecha y hora de inicio**.
4. Envíe el formulario. El servidor comprobará que no existan solapamientos en la sala y calculará automáticamente la **hora de fin** según la duración definida en el catálogo de pruebas.

### 2.4. Otras operaciones de admisión *(En desarrollo)*
En próximas versiones se habilitarán en este perfil:
* Modificación y baja administrativa de pacientes.
* Reprogramación y cancelación de citas.
* Gestión de agendas de facultativos, listas de espera e informes de actividad.

---

## 🩺 3. Guía para Médicos (Prescriptores y Radiólogos)

### 3.1. Prescribir o solicitar una prueba diagnóstica
Desde el **Panel Principal**, acceda al módulo **Prescripción de pruebas**:

1. Seleccione el **Paciente** en el desplegable *(solo se muestran pacientes activos del censo)*.
2. Seleccione la **Prueba diagnóstica** *(solo se muestran modalidades activas del catálogo)*.
3. Indique la **Prioridad** clínica:
   * **Normal**
   * **Preferente**
   * **Urgente**
   *(La prioridad determina la posición en la lista de espera de citación).*
4. Redacte los **Datos clínicos** (entre 10 y 2000 caracteres) describiendo el cuadro clínico, la evolución y los hallazgos que justifican la solicitud.
5. Pulse el botón de envío. Si los datos son válidos, la prescripción quedará registrada en estado pendiente de cita.

### 3.2. Registrar la realización de una prueba en sala e incidencias
Tras realizarse la exploración en sala, el facultativo o técnico autorizado accede al módulo **Realización de pruebas** (*Registrar realización de prueba e incidencias*):

1. Introduzca el **ID de Cita** *(debe corresponder a una cita en estado `SCHEDULED`)*.
2. Indique la **Fecha y hora de ejecución** efectiva.
3. Introduzca el **UID de Estudio DICOM** (máximo 128 caracteres, identificador único del estudio en PACS/RIS).
4. Si ocurrió algún contratiempo durante el procedimiento, marque la casilla **"Se han producido incidencias durante la realización de la prueba"** y describa lo sucedido en el campo **Descripción de la incidencia** (obligatorio en ese caso).
5. Opcionalmente, añada **Notas técnicas**.
6. Envíe el formulario:
   * Si todos los datos son correctos y la cita es válida, aparecerá un aviso de confirmación.

![Registro exitoso de realización de prueba en sala](img/screenshots/web/cu-med-05-doctor-success.png)

   * Si existe algún error de validación o la cita no está en el estado esperado, se mostrará un banner de error indicando el motivo para que pueda corregirlo.

### 3.3. Otras operaciones clínicas *(En desarrollo)*
En próximas versiones se incorporarán:
* Visor de imágenes médicas DICOM.
* Redacción y firma digital de informes radiológicos.
* Consulta de estado de solicitudes, cancelación de prescripciones y programación de seguimientos periódicos.

---

## 👤 4. Guía para Pacientes

> [!NOTE]
> Las funcionalidades específicas del portal de pacientes están planificadas para la **Fase de Construcción** y se irán habilitando en próximas iteraciones.

Cuando estén disponibles, los pacientes podrán:
* Consultar sus próximas citas, confirmarlas o solicitar su reprogramación/cancelación.
* Recibir recordatorios de cita e instrucciones de preparación previa.
* Consultar su historial de pruebas diagnósticas e informes firmados.
* Enviar incidencias y responder encuestas de satisfacción.

---

## 🛠️ 5. Guía para Administradores del Sistema

### 5.1. Panel de Administración
Al iniciar sesión con una cuenta con rol de **Administrador del Sistema**, el **Panel Principal** muestra los módulos de configuración y gobierno de la plataforma.

![Panel principal del Administrador del Sistema](img/screenshots/web/cu-sys-03-admin-home.png)

### 5.2. Gestión de Roles y Permisos (RBAC)
Desde el **Panel Principal**, acceda a **Roles y permisos** (*Gestión de Roles y Permisos (RBAC)*):

1. **Consultar y filtrar roles:** Utilice el selector **Estado** para ver *Solo activos* (por defecto), *Solo inactivos* o *Todos los roles*.

![Panel de gestión de roles y permisos](img/screenshots/web/cu-sys-03-admin-roles-dashboard.png)

2. **Crear un nuevo rol:** Pulse el botón **Nuevo Rol**, indique el nombre, la descripción y seleccione los permisos por módulo funcional.
3. **Editar un rol existente:** Pulse el botón de edición en la fila correspondiente para modificar su descripción o ajustar sus permisos asignados.

![Edición de rol y permisos](img/screenshots/web/cu-sys-03-admin-roles-dashboard-edit-role.png)

4. **Eliminar o desactivar un rol:** Pulse la acción de borrado en la fila del rol y confirme la operación en el diálogo de confirmación.

![Confirmación de eliminación de rol](img/screenshots/web/cu-sys-03-admin-roles-dashboard-delete-role.png)

### 5.3. Gestión del Catálogo de Tipos de Prueba
Desde el **Panel Principal**, acceda al **Catálogo de tipos de prueba**:

1. **Buscar y filtrar:** Puede buscar por **denominación** (ej. *TAC de tórax*), filtrar por **Modalidad** (Rx, Ecografía, Mamografía, TAC, RM) y por **Estado** (*Todos*, *Activos*, *Inactivos*).
2. **Crear un nuevo tipo de prueba:** Pulse **Nuevo tipo de prueba** y defina su nombre, modalidad, duración estimada, si requiere contraste y si exige consentimiento informado.
3. **Editar o desactivar:** Desde la columna **Acciones** de la tabla puede modificar los parámetros de una prueba o desactivarla. *(La desactivación conserva el registro como inactivo para no romper la trazabilidad histórica de citas y prescripciones pasadas).*

### 5.4. Otras operaciones de administración *(En desarrollo)*
En próximas iteraciones se añadirán:
* Gestión de salas diagnósticas y equipos técnicos.
* Parámetros globales del sistema.
* Auditoría clínica y general de accesos, integraciones HIS y monitorización de salud del sistema.

---

## ❓ 6. Preguntas Frecuentes (FAQ) y Resolución de Problemas

* **No puedo iniciar sesión y aparece "Credenciales no válidas":**
  Compruebe que no tiene activado el bloqueo de mayúsculas (`Bloq Mayús`) y que su identificador de usuario es correcto. Si el problema persiste, contacte con el Administrador del Sistema.
* **No me aparece un módulo en el Panel Principal:**
  Los módulos visibles dependen de los permisos asignados a su rol. Si necesita acceso a una funcionalidad adicional, solicite al Administrador que revise los permisos de su perfil en **Roles y permisos**.
* **Al asignar una cita me da error de horario o sala:**
  Verifique que la fecha y hora elegidas sean futuras, caigan entre **lunes y viernes de 08:00 a 20:00**, que la sala seleccionada esté activa y sea compatible con la modalidad de la prueba, y que la prescripción siga en estado *pendiente de cita*.
* **Al registrar una prueba realizada en sala no me deja enviarla:**
  Asegúrese de que la cita esté en estado `SCHEDULED`, de haber introducido el **UID de Estudio DICOM** y, si ha marcado la casilla de incidencias, de haber rellenado la **Descripción de la incidencia**.
* **Mi sesión se cierra tras un tiempo:**
  Por seguridad (protección de datos clínicos), los tokens de sesión tienen un tiempo de validez limitado. Vuelva a iniciar sesión para continuar trabajando.
