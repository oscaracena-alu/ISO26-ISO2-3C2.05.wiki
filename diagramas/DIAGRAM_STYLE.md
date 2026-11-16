# Guía de Estilo y Reglas de Modelado de Diagramas PlantUML

Esta guía establece el estándar visual, sintáctico y arquitectónico para todos los diagramas PlantUML (`.puml`) del proyecto. Su objetivo es asegurar consistencia y legibilidad en toda la documentación técnica de la Wiki.

El estilo base de referencia oficial del proyecto se encuentra ejemplificado en los diagramas de **`CU-ADM-01`** (`cu-adm-01-*.puml`).

---

## 1. Reglas Generales y Sintaxis Común

### A. Idioma de Modelado (Inglés para Código, Español para Documentación)
Para mantener total coherencia entre los diagramas y el código fuente de los módulos (`servidor`, `cliente-web`, `cliente-desktop`):

1. **Uso estricto de INGLÉS para elementos de código:**
   - **Clases e interfaces:** `PatientController`, `TestTypeService`, `UserRepository`, `RoleEntity`, `AuditLog`, etc.
   - **Métodos y firmas:** `createPatient(request)`, `validateCredentials(password)`, `findByUsername(username)`, `syncCensus(patient)`, etc.
   - **Variables y atributos:** `firstName`, `birthDate`, `requiresContrast`, `failedAttempts`, `active`, `createdAt`, etc.
   - **Parámetros:** `request`, `userId`, `filters`, `rawPassword`, `permissionIds`, `patientData`, etc.
   - **Tipos y DTOs:** `CreatePatientRequest`, `PatientResponse`, `UserRole`, etc.
   - **Llamadas a métodos en diagramas de secuencia:** `registerPatient(patientData)`, `checkDuplicate(name)`, `logAccessEvent(...)`.

2. **Uso de ESPAÑOL para elementos descriptivos y documentación:**
   - **Títulos de diagramas:** `title CU-ADM-01 · Dar de alta a un paciente\nDiagrama de clases de análisis (BCE)`.
   - **Nombres legibles de actores:** `"Personal de Admisión"`, `"Administrador"`, `"Médico"`, `"Paciente"`.
   - **Descripciones en flechas y mensajes en secuencia:** `Usuario -> LoginBoundary : introduce las credenciales (usuario, contraseña)`.
   - **Bloques y condiciones de flujo:** `alt formato inválido`, `else credenciales válidas`, `opt datos opcionales`.
   - **Interfaces de usuario (mockups Salt):** Textos de botones, etiquetas de formulario y avisos en pantalla.
   - **Notas explicativas:** Contenido textual de notas `note right of ...` / `note bottom of ...`.

---

### B. Convención de Títulos
Todo diagrama debe incluir un título con formato estandarizado de dos líneas:
```plantuml
title <ID_CU> · <Nombre del Caso de Uso en Español>\n<Tipo de Diagrama en Español>
```
*Ejemplo:*
```plantuml
title CU-ADM-01 · Dar de alta a un paciente\nDiagrama de clases de análisis (BCE)
```

---

### C. Nomenclatura de Archivos y Directiva `@startuml`
1. Los archivos `.puml` se nombrarán en minúsculas con guiones: `cu-<modulo>-<numero>-<tipo>.puml`.
   - Tipos estándar: `bce`, `classes`, `sequence`, `mockup`.
   - *Ejemplo:* `cu-adm-01-bce.puml`, `cu-com-01-classes.puml`.
2. **Directiva `@startuml`**: Se escribirá `@startuml` sin argumentos adicionales para que el archivo de imagen generado coincida automáticamente con el nombre base del archivo `.puml` (`cu-adm-01-bce.png`).

---

### D. Directivas `skinparam` Globales
- Usar `skinparam classAttributeIconSize 0` en diagramas de clases para mostrar la visibilidad mediante caracteres estándar (`+`, `-`, `#`, `~`).
- Usar `hide empty members` para evitar cajas vacías si una clase no define métodos o atributos.
- **Evitar** `skinparam style strictuml` en diagramas de análisis (BCE o secuencia BCE), ya que suprime los iconos y colores propios del estereotipo.

---

## 2. Diagramas de Clases de Análisis — Patrón BCE (`*-bce.puml`)

Los diagramas de clases de análisis modelan la solución conceptual usando el patrón **Boundary-Control-Entity (BCE)** de Ivar Jacobson (PUD).

### Reglas de Estilo BCE:
1. **Colores y estereotipos visuales:**
   - **Boundary (Frontera/Interfaz):** `<< (B,#9ecbff) boundary >>` (Círculo azul pastel).
   - **Control (Controlador/Lógica de negocio):** `<< (C,#ffd59e) control >>` (Círculo naranja/melocotón pastel).
   - **Entity (Entidad de dominio):** `<< (E,#b8e6b8) entity >>` (Círculo verde pastel).
   - **Actor:** `class "Nombre del Actor" as Alias << actor >>`
2. **Detalle conceptual:**
   - Métodos, atributos y parámetros deben escribirse en **inglés**.
   - Los métodos de las fronteras representan acciones del usuario o respuestas de interfaz (`capturePatientData()`, `showConfirmation()`).
   - Los métodos del control representan pasos de orquestación, validación y transacciones (`validateData()`, `checkDuplicate()`, `logAudit()`).
   - Las entidades listan sus atributos conceptuales clave en inglés (`dni`, `firstName`, `birthDate`, `active`).
3. **Relaciones:**
   - `Actor --> Boundary`
   - `Boundary --> Control`
   - `Control --> Entity`
   - `Control --> AdaptadorExterno (Boundary)`

### Plantilla de Referencia (BCE):
```plantuml
@startuml
title CU-XXX-YY · Nombre del Caso de Uso en Español\nDiagrama de clases de análisis (BCE)
skinparam classAttributeIconSize 0
hide empty members

class "Actor Principal" as ActorPrincipal << actor >>

class SampleBoundary << (B,#9ecbff) boundary >> {
  captureData()
  showErrors()
  showConfirmation()
}

class SampleControl << (C,#ffd59e) control >> {
  processAction()
  validateData()
  logAudit()
}

class SampleEntity << (E,#b8e6b8) entity >> {
  id
  mainField
  status
  createdAt
}

class ExternalAdapter << (B,#9ecbff) boundary >> {
  syncCensus()
}

ActorPrincipal --> SampleBoundary
SampleBoundary --> SampleControl
SampleControl --> SampleEntity
SampleControl --> ExternalAdapter
@enduml
```

---

## 3. Diagramas de Secuencia de Análisis (`*-sequence.puml`)

Modelan la realización de la interacción entre los participantes del patrón BCE para los escenarios principales y alternativos.

### Reglas de Estilo de Secuencia:
1. **Participantes semánticos:** Usar las palabras clave nativas de PlantUML:
   ```plantuml
   actor "Nombre legible del Actor" as ActorAlias
   boundary BoundaryName
   control ControlName
   entity EntityName
   ```
2. **Llamadas y métodos en inglés:** Los métodos invocados entre objetos BCE deben usar identificadores en inglés (`validateData(data)`, `existsByDni(dni)`, `save(patient)`).
3. **Textos y flujos en español:** La descripción en lenguaje natural de lo que hace el actor, las respuestas mostradas al usuario y las condiciones de los bloques van en español:
   - `Actor -> Boundary : introduce los datos del formulario`
   - `Boundary --> Actor : muestra la confirmación`
   - `alt datos inválidos` / `else datos válidos`

### Plantilla de Referencia (Secuencia):
```plantuml
@startuml
title CU-XXX-YY · Nombre del Caso de Uso en Español\nDiagrama de secuencia de análisis

actor "Personal de Admisión" as Actor
boundary SampleBoundary
control SampleControl
entity SampleEntity
entity AuditLog

Actor -> SampleBoundary : introduce los datos del formulario
SampleBoundary -> SampleControl : processAction(requestData)
SampleControl -> SampleControl : validateData(requestData)

alt datos inválidos
  SampleControl --> SampleBoundary : validationErrors
  SampleBoundary --> Actor : muestra los campos con error
else datos válidos
  SampleControl -> SampleEntity : create(requestData)
  SampleControl -> AuditLog : logAudit(action)
  SampleControl --> SampleBoundary : operationConfirmed
  SampleBoundary --> Actor : muestra mensaje de confirmación
end
@enduml
```

---

## 4. Diagramas de Clases de Diseño (`*-classes.puml`)

Modelan la arquitectura técnica detallada conforme a la separación física en tres subsistemas del proyecto: `cliente-web`, `cliente-desktop` y `servidor`.

### Reglas de Estilo de Diseño:
1. **Nombres 100% en inglés:** Clases, métodos, atributos, parámetros, DTOs y tipos de retorno en inglés con notación CamelCase estándar (`PatientResponse`, `createPatient(request : CreatePatientRequest)`).
2. **Estructura fija de paquetes:**
   ```plantuml
   package "cliente-web" { ... }
   package "cliente-desktop" { ... }
   package "servidor" { ... }
   ```
3. **Estereotipos estándar por capa:**
   - Clientes: `View`, `Controller`, `Dialog`.
   - Servidor:
     - `<< RestController >>` para controladores REST (Spring Boot).
     - `interface I...Service` e implementación `<< Service >>`.
     - `interface ...Repository << Repository >>` (Spring Data JPA).
     - `<< DTO >>` para clases Request / Response.
     - `<< Entity >>` para entidades JPA persistentes.
     - Clases de excepción (`...Exception`).
4. **Notas de contrato REST:** Incluir al menos una nota en el controlador con el endpoint HTTP, cabeceras y códigos de respuesta:
   ```plantuml
   note bottom of SampleController
     POST /api/v1/sample
     Cabecera Authorization: Bearer <token>
     Respuestas: 201, 400, 401/403, 409, 500
   end note
   ```
5. **Relaciones entre capas:**
   - Controladores de cliente se comunican mediante dependencias con el RestController (`..>`).
   - El RestController delega en la interfaz del servicio (`..> IService`).
   - El Servicio implementa la interfaz (`..|>`) y accede a Repositorios (`..>`).

---

## 5. Bocetos de Interfaz de Usuario (`*-mockup.puml`)

Modelan wireframes rápidos de pantallas y formularios mediante el motor **Salt** de PlantUML (`@startsalt ... @endsalt`).

### Reglas de Estilo Salt:
1. **Comentario inicial:** Siempre iniciar con `' CU-XXX-YY - Boceto de...`.
2. **Encabezado y separación:**
   - Título de la ventana/formulario en negrita `<b>...</b>`.
   - Separadores horizontales `..` (secciones internas) o `--` (líneas principales de corte).
3. **Alineación de campos:** Usar la cuadrícula `{ Etiqueta | "                                " }` para garantizar anchos de columna consistentes.
4. **Botones y acciones:** Botones entre corchetes alineados en la parte inferior: `{ [Aceptar] | [Cancelar] }`.
5. **Idioma:** Etiquetas, botones y mensajes de interfaz van en **español**.

### Plantilla de Referencia (Mockup Salt):
```plantuml
@startsalt
' CU-XXX-YY - Boceto del formulario
{+
  <b>Título del Formulario
  ..
  {
    Campo 1 | "                              "
    Campo 2 | ^Seleccione opción^
  }
  ..
  Aviso o información contextual
  ..
  { [Guardar] | [Cancelar] }
}
@endsalt
```

---

## 6. Diagramas de Casos de Uso Globales y por Módulo (`cu_*.puml`, `cu-global*.puml`)

1. Orientación horizontal: `left to right direction`.
2. Skins limpios:
   ```plantuml
   skinparam backgroundColor white
   skinparam packageStyle rectangle
   skinparam monochrome false
   skinparam shadowing false
   ```
3. Actores de sistemas externos identificados con el estereotipo `<< Sistema >>` (p. ej. HIS, HCE, PACS).
4. Casos de uso con identificador y salto de línea: `usecase "CU-XXX-YY\nNombre del caso de uso" as CUXX`.
