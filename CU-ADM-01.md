# CU-ADM-01: Dar de alta a un paciente

## 1. Identificación y Alcance
* **Identificador:** CU-ADM-01
* **Issue de GitHub:** [#27](https://github.com/oscaracena-alu/ISO26-ISO2-3C2.05/issues/27)
* **Nombre:** Alta de un paciente en el sistema
* **Requisito Funcional asociado:** RF-ADM-01 (Dar de alta a un paciente)
* **Fase PUD / Iteración:** Elaboración / It2 (Línea Base de la Arquitectura)
* **Módulos implicados:** `servidor`, `cliente-web`, `cliente-desktop`
* **Actor Principal:** Personal de Admisión
* **Actores Secundarios / Sistemas Externos:** Servidor Backend; sistema de Admisión / HIS (adaptador simulado)

## 2. Descripción General
Permite al personal de admisión registrar en el sistema a un paciente nuevo, con sus datos de identificación (DNI y SIP), demográficos y de contacto, evitando registros duplicados. El paciente queda activo y disponible para el resto de operaciones del sistema.

## 3. Condiciones de Ejecución
### Precondiciones
* El usuario está autenticado (CU-COM-01) y dispone de un token JWT válido con perfil de Personal de Admisión.
* La aplicación cliente tiene conectividad de red con el módulo servidor.

### Postcondiciones
* **Postcondición de Éxito:**
  * El paciente queda creado y persistido en estado activo, con su fecha de alta.
  * El alta se sincroniza con el censo hospitalario mediante el adaptador simulado.
  * La operación queda registrada en la auditoría del sistema.
  * El cliente confirma el alta y reinicia el formulario.
* **Postcondición de Fallo:**
  * No se crea ningún paciente.
  * El cliente muestra el error correspondiente y no reinicia el formulario.

## 4. Flujo de Eventos
### Flujo Principal (Escenario de éxito)
1. El Personal de Admisión accede al formulario de alta de paciente desde el cliente (desktop o web).
2. Introduce los datos del paciente (DNI, SIP, nombre, apellidos, fecha de nacimiento, género, teléfono, email y dirección) y pulsa "Registrar paciente".
3. El cliente valida en local el formato de los campos y envía `POST /api/v1/patients` con el token Bearer.
4. El servidor valida la petición recibida (campos obligatorios y formatos).
5. El servidor comprueba que no existe ya un paciente con el mismo DNI ni el mismo SIP.
6. El servidor crea el paciente en estado activo y lo persiste.
7. El servidor sincroniza el alta con el censo de Admisión / HIS (adaptador simulado).
8. El servidor registra la operación en el log de auditoría.
9. El servidor responde con código HTTP 201 (Created) y los datos del paciente creado.
10. El cliente muestra la confirmación de éxito y reinicia el formulario.

### Flujos Alternativos y Excepciones
* **1a. Sesión no válida o sin permiso:**
  * Si el token falta, no es válido o ha caducado, el servidor responde 401 (Unauthorized) y el cliente redirige al inicio de sesión (CU-COM-01).
  * Si el usuario no tiene perfil de Personal de Admisión, el servidor responde 403 (Forbidden) y el cliente muestra un aviso de acceso no autorizado.
* **3a. Formato de datos local inválido:**
  * Si algún campo está vacío o con formato incorrecto (DNI/NIF, SIP no numérico, fecha de nacimiento futura, teléfono o email), el cliente muestra un aviso junto al campo y no envía la petición.
* **4a. Datos inválidos en el servidor:**
  * El servidor responde 400 (Bad Request) indicando los campos erróneos y el cliente los muestra.
* **5a. Paciente ya registrado:**
  * Si el DNI o el SIP ya existen, el servidor responde 409 (Conflict) y el cliente avisa de que el paciente ya está registrado.
* **6a. Error interno:**
  * Ante un fallo inesperado, el servidor responde 500 (Internal Server Error) y el cliente muestra un mensaje de error genérico e invita a reintentar.

## 5. Puntos de Extensión y Relaciones
* **Precondición:** CU-COM-01 (Autenticación / Inicio de sesión).
* **Es precondición de:** CU-ADM-10 (Buscar y consultar pacientes), que necesita pacientes dados de alta.
* **Relacionados:** CU-ADM-02 (Modificar datos de paciente) y CU-ADM-03 (Baja lógica de paciente).

## 6. Prototipo de Interfaz (Mockup)
* **Campos:** DNI, SIP, Nombre, Apellidos, Fecha de nacimiento, Género (selector), Teléfono, Email, Dirección. Botón "Registrar paciente".
* **Comportamiento:** validación en línea mientras se escribe, indicador de carga durante el envío, confirmación de éxito con reinicio del formulario y mensajes de error visibles (datos inválidos, paciente ya registrado, sesión no autorizada).
* **Archivo fuente:** [cu-adm-01-mockup.puml](diagramas/cu-adm-01-mockup.puml)

![Mockup de la Interfaz de Alta](img/cu-adm-01-mockup.png)

## 7. Modelo de Análisis (Patrón BCE)
Se modelan los conceptos del dominio independientes de la tecnología mediante el patrón BCE (Boundary - Control - Entity):

* **Frontera (<<boundary>>):**
  * `PatientBoundary`: interfaz con el usuario para capturar los datos del paciente, mostrar validaciones, confirmación y errores.
  * `AdaptadorHIS` (simulado): frontera hacia el sistema externo de Admisión / HIS para sincronizar el alta.
* **Control (<<control>>):** `PatientRegistrationControl`: coordina el caso de uso: validación, comprobación de duplicados por DNI y SIP, creación del paciente, sincronización con el censo y registro de auditoría.
* **Entidades (<<entity>>):**
  * `Patient`: datos identificativos (DNI, SIP), demográficos y de contacto, estado activo y fecha de alta.
  * `AuditLog`: registro de la operación de alta.

### Diagrama de Clases de Análisis (BCE)
* Archivo fuente: [cu-adm-01-bce.puml](diagramas/cu-adm-01-bce.puml)

![Diagrama de Clases de Análisis](img/cu-adm-01-bce.png)

### Realización del Caso de Uso (Diagrama de Secuencia de Análisis)
* Archivo fuente: [cu-adm-01-sequence.puml](diagramas/cu-adm-01-sequence.puml)

![Diagrama de Secuencia de Análisis](img/cu-adm-01-sequence.png)

## 8. Modelo de Diseño (Arquitectura MVC y Contratos REST)
En la disciplina de Diseño, los conceptos de análisis se traducen a componentes físicos y tecnológicos:

* **Cliente Frontend:**
  * **cliente-web:** vista `PatientRegistrationView` (HTML/CSS responsive) y controlador `PatientRegistrationController` (JavaScript, módulos ES6) que llama a la API con el token JWT.
  * **cliente-desktop:** vista `PatientRegistrationView` / `PatientRegistrationDialog` (Java Swing) y controlador `PatientRegistrationDesktopController` que llama a la API con `HttpClient` y ejecuta la red en segundo plano con `SwingWorker`.
* **Backend (servidor):**
  * **Capa API y DTOs:** endpoint `POST /api/v1/patients` (respuestas 201, 400, 401/403, 409 y 500), DTOs `CreatePatientRequest` y `PatientResponse` con validación, e interfaz `IPatientService`. El contrato completo (JSON de petición y respuesta) está en el issue padre del caso de uso.
  * **Capa de Servicios:** `PatientService` (verificación de duplicados por DNI y SIP, sincronización con el adaptador simulado del HIS, registro de auditoría).
  * **Capa de Persistencia:** repositorios (`PatientRepository`, `AuditLogRepository`) y entidades JPA `Patient` y `AuditLog` sobre H2, con índices únicos para `dni` y `sip`.

### Diagrama de Clases de Diseño
* Archivo fuente: [cu-adm-01-classes.puml](diagramas/cu-adm-01-classes.puml)

![Diagrama de Clases de Diseño](img/cu-adm-01-classes.png)

### Esquema Relacional de Persistencia (JPA / H2)
Conforme a la decisión de arquitectura D-021, la persistencia se gestiona mediante Spring Data JPA sobre base de datos relacional H2. El modelo relacional consta de las siguientes tablas y restricciones:

```sql

-- Tabla base de usuarios del sistema
CREATE TABLE IF NOT EXISTS users (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    username VARCHAR(100) NOT NULL UNIQUE,
    password_hash VARCHAR(255) NOT NULL,
    full_name VARCHAR(150) NOT NULL,
    role VARCHAR(50) NOT NULL,
    account_status VARCHAR(30) NOT NULL,
    failed_attempts INT NOT NULL DEFAULT 0
);

-- Especialización de paciente con estrategia de herencia JOINED (@PrimaryKeyJoinColumn)
CREATE TABLE IF NOT EXISTS patients (
    id BIGINT PRIMARY KEY,
    dni_or_sip VARCHAR(50) NOT NULL UNIQUE,
    phone VARCHAR(30),
    CONSTRAINT fk_patient_user FOREIGN KEY (id) REFERENCES users(id) ON DELETE CASCADE
);
```