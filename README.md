# Especificación y Diagramación de Casos de Uso UML – TRANSAFE

### Servicio Nacional de Aprendizaje (SENA) | Regional Boyacá – Centro Minero

**Programa de Formación:** Tecnólogo en Análisis y Desarrollo de Software (ADSO)  
**Proyecto Formativo:** TRANSAFE – Plataforma web para la gestión, monitoreo y seguridad del transporte.  
**Empresa:** TranSoga S.A.S.  
**Competencia:** `220501093` - Evaluar requisitos de la solución de software de acuerdo con metodologías de análisis y estándares.  
**Resultado de Aprendizaje (RAP):** `RAP 02` - Modelar las funciones del software de acuerdo con el informe de requisitos técnicos.

---

## 1. Propósito del Repositorio

Este repositorio contiene la documentación, especificación y diagramación de los casos de uso del proyecto **TRANSAFE**, una plataforma web desarrollada para TranSoga S.A.S., orientada a centralizar la gestión de usuarios, conductores, vehículos, monitoreo, alertas, novedades e información administrativa de la empresa.

El propósito de este repositorio es representar las funcionalidades del sistema mediante el Lenguaje Unificado de Modelado (**UML**), identificando las interacciones entre los actores y la plataforma, así como los procesos que se realizan para cumplir con los requisitos establecidos.

## 2. Estructura del Repositorio

La documentación del proyecto se organizará de la siguiente manera:

```bash
├── docs/
│   ├── requisitos/
│   │   ├── Especificacion_Requisitos_TRANSAFE.pdf
│   │   └── Matriz_Requisitos_TRANSAFE.xlsx
│   │
│   ├── casos_de_uso/
│   │   ├── especificaciones/             # Fichas de casos de uso
│   │   └── diagramas/                   # Diagramas UML
│   │       ├── gestion_usuarios/
│   │       ├── gestion_vehiculos/
│   │       ├── gestion_biometrica/
│   │       ├── monitoreo_y_seguridad/
│   │       ├── gestion_alertas/
│   │       ├── calificacion_servicio/
│   │       ├── rodamientos_y_polizas/
│   │       └── reportes_y_consultas/
│   │
│   └── documentacion/                   # Documentos complementarios
│
├── templates/
│   ├── plantilla_caso_de_uso.md
│   └── plantilla_caso_de_uso.docx
│
└── README.md                            # Información y guía del repositorio
```


## 3. Instrucciones Paso a Paso para el Desarrollo de los Casos de Uso

Para documentar y modelar correctamente las funcionalidades de TRANSAFE, se establece el siguiente flujo de trabajo:

```text
[1. Identificar los requisitos funcionales]
                    ↓
[2. Identificar los actores del sistema]
                    ↓
[3. Definir los casos de uso]
                    ↓
[4. Construir los diagramas UML]
                    ↓
[5. Diligenciar las especificaciones]
                    ↓
[6. Revisar y validar la documentación]
                    ↓
[7. Guardar los archivos en el repositorio]
```

### Paso 1: Identificación de Requisitos y Alcance

- Consultar el documento de Especificación de Requisitos de Software (SRS) y la matriz de requisitos funcionales de TRANSAFE.
- Identificar el requisito funcional relacionado con la funcionalidad que se va a documentar.
- Reconocer los códigos y las descripciones establecidos en la matriz.
- Determinar el objetivo, alcance y comportamiento esperado de cada funcionalidad.
- Evitar incluir procesos que no estén contemplados dentro del alcance del proyecto.

### Paso 2: Identificación de Actores

TRANSAFE contempla tres actores principales que interactúan con la plataforma:

**1. Administrador:**

Es el encargado de gestionar y supervisar la información de la plataforma. Puede administrar usuarios, conductores y vehículos, consultar ubicaciones y recorridos, recibir alertas, gestionar novedades, controlar pólizas y rodamientos, y consultar reportes del sistema.

**2. Conductor:**

Es el usuario encargado de realizar las actividades relacionadas con su servicio de transporte. Puede registrarse, completar y actualizar sus datos, consultar la información de su vehículo, autenticarse mediante los mecanismos de validación establecidos, iniciar y finalizar su turno y activar alertas de emergencia mediante una palabra clave.

**3. Pasajero:**

Es el usuario que accede al módulo de calificación mediante el escaneo del código QR personal del conductor. Puede visualizar el nombre del conductor correspondiente, calificar el servicio de 1 a 5 estrellas y registrar comentarios u observaciones. También puede reportar incidentes mediante las opciones habilitadas en el formulario, sin necesidad de crear una cuenta o iniciar sesión.

**Actores secundarios e integraciones externas:**

- **Proveedor del servicio GPS:** suministra la información de ubicación de los vehículos mediante la plataforma GPS que utiliza la empresa.
- **Servicio de notificaciones:** permite apoyar el envío de avisos y notificaciones relacionados con los procesos del sistema.

Los componentes internos de TRANSAFE, como la base de datos, los formularios y los procesos de validación, no deben representarse como actores externos.

### Paso 3: Construcción de los Diagramas UML

Para elaborar los diagramas de casos de uso se pueden utilizar las siguientes herramientas:

- [Draw.io](https://app.diagrams.net/)
- [StarUML](https://staruml.io/)
- [PlantUML](https://plantuml.com/)

**Reglas de modelado UML:**

- **Límite del sistema (Boundary):** representa la plataforma TRANSAFE y encierra los casos de uso correspondientes a sus funcionalidades.
- **Actores (Stickman):** representan los usuarios o servicios externos que interactúan con el sistema.
- **Asociación:** representa la comunicación entre un actor y un caso de uso.
- **Relación `<<include>>`:** representa una funcionalidad obligatoria que forma parte de otro caso de uso. Su flecha discontinua apunta al caso de uso incluido.
- **Relación `<<extend>>`:** representa una funcionalidad adicional u opcional que se ejecuta bajo determinadas condiciones. Su flecha discontinua apunta al caso de uso base.

Los diagramas deben representar de manera clara las responsabilidades de cada actor y las funcionalidades disponibles en la plataforma, respetando los permisos y las condiciones establecidos en los requisitos.

### Paso 4: Diligenciamiento de la Especificación

Cada caso de uso debe contar con su respectiva ficha técnica, incluyendo el código, nombre, descripción, actores, requisitos asociados, precondiciones, flujo normal, flujos alternativos y postcondiciones.

La información debe ser clara, coherente con la matriz de requisitos funcionales y representar el comportamiento esperado de TRANSAFE.

### Paso 5: Validación y Control de Versiones

- Comprobar que los diagramas correspondan con las especificaciones documentadas.
- Verificar que cada caso de uso esté relacionado con sus requisitos funcionales.
- Revisar que las relaciones UML estén correctamente representadas.
- Guardar los diagramas y las fichas técnicas en las carpetas correspondientes.
- Mantener actualizada la documentación mediante el control de versiones de Git y GitHub.

---

## 4. Organización de los Requisitos y Casos de Uso

La documentación de los casos de uso se organizará tomando como referencia los seis requisitos funcionales generales establecidos en el documento SRS y los códigos específicos registrados en la matriz del proyecto.

### Requisitos funcionales generales

| Código | Requisito funcional | Descripción |
|---|---|---|
| RF1 | Gestión de Usuarios | Permite registrar, validar, autenticar, actualizar y eliminar o inactivar cuentas de usuarios autorizados. |
| RF2 | Gestión Biométrica | Permite verificar la identidad del conductor mediante los mecanismos de autenticación establecidos. |
| RF3 | Monitoreo y Seguridad | Permite monitorear al conductor y al vehículo durante el recorrido mediante la integración GPS y consultar información de los recorridos. |
| RF4 | Gestión de Alertas | Permite generar alertas automáticas cuando se detecten situaciones de emergencia mediante la palabra clave establecida. |
| RF5 | Calificación del Servicio | Permite a los pasajeros calificar el servicio y registrar observaciones mediante un código QR. |
| RF6 | Reportes y Consultas | Permite consultar y generar reportes relacionados con conductores, monitoreo, alertas, calificaciones y demás información operativa. |

### Organización de los módulos y códigos específicos

**1. Gestión de Usuarios y Conductores**

Códigos de referencia:
- `GU-01` a `GU-07`: registro, consulta, validación, actualización, inactivación y asignación de roles de usuarios.
- `GA-01` a `GA-05`: registro y configuración de cuentas administrativas.

**2. Gestión de Vehículos**

Códigos de referencia:
- `GV-01` a `GV-07`: registro y actualización de información, consulta de vehículos, modificación de datos, inactivación, asignación de vehículos a conductores y consulta de estados.

**3. Gestión Biométrica y Sesiones**

Códigos de referencia:
- `S-01` a `S-05`: inicio de sesión, validación de identidad, denegación de acceso, finalización del turno y registro de inicio y finalización de la jornada.

**4. Monitoreo y Seguridad**

Código general de referencia: `RF3`.

Incluye el seguimiento de vehículos mediante la integración GPS existente, la consulta de recorridos y el registro de información relacionada con la seguridad durante la prestación del servicio.

**5. Gestión de Alertas y Novedades**

Código general de referencia: `RF4`.

Códigos específicos:
- `MS-01` a `MS-07`: registro de datos de contacto ante incidentes, registro y clasificación de novedades, generación de notificaciones, almacenamiento de evidencias, consulta del historial y actualización del estado de las novedades.

**6. Calificación del Servicio**

Código general de referencia: `RF5`.

Incluye el acceso mediante código QR, la identificación del conductor correspondiente y el registro de calificaciones y observaciones por parte de los pasajeros.

**7. Gestión de Rodamientos y Pólizas**

Códigos de referencia:
- `PS-02`: periodo de vigencia de las pólizas.
- `PS-03`: registro de pagos y deudas de pólizas.
- `PS-04`: generación de alertas de vencimiento.

También contempla la consulta del historial de pagos y la generación de reportes de rodamientos.

**8. Reportes y Consultas**

Código general de referencia: `RF6`.

Códigos específicos:
- `RC-02`: consultar reporte biométrico.
- `RC-03`: consultar reporte de monitoreo.
- `RC-04`: consultar reporte de alertas.
- `RC-05`: consultar reporte de calificaciones.
- `RC-06`: generar reportes.
- `RC-07`: filtrar y buscar información.
- `RC-08`: generar reporte de rodamientos.

Los códigos anteriores se toman como referencia de la matriz del proyecto. Su asociación definitiva con cada caso de uso debe conservar la trazabilidad establecida en los documentos de requisitos.


## 5. Plantilla de Especificación de Casos de Uso

Cada funcionalidad de TRANSAFE deberá documentarse utilizando la siguiente estructura:

| Campo | Detalle / Especificación |
|---|---|
| **Código** | Código asignado al caso de uso. |
| **Versión** | 1.0 (Borrador / Revisión / Aprobado). |
| **Fecha de Creación** | DD/MM/AAAA. |
| **Autor(es)** | Nombres y apellidos de los aprendices responsables. |
| **Requisito(s) Asociado(s)** | Código del requisito funcional general y código específico de la matriz. |
| **Descripción** | Resumen del objetivo y resultado esperado de la funcionalidad. |
| **Actor(es)** | Principal: usuario que inicia la interacción. Secundarios: servicios externos que participan. |
| **Precondiciones** | Condiciones que deben cumplirse antes de ejecutar el caso de uso. |
| **Flujo Normal (Principal)** | Acciones realizadas por el actor y respuestas correspondientes del sistema. |
| **Flujo Alternativo / Excepciones** | Situaciones que pueden modificar o impedir el desarrollo normal del caso de uso. |
| **Postcondiciones** | Resultado obtenido después de ejecutar correctamente la funcionalidad. |
| **Prioridad** | Alta / Media / Baja, según la matriz de requisitos. |
| **Reglas de Negocio (RN)** | Condiciones y validaciones propias del funcionamiento de TRANSAFE. |
| **Observaciones** | Consideraciones técnicas, integraciones y dependencias externas. |



## 6. Criterios de Evaluación y Buenas Prácticas

| Aspecto | Criterio de Aceptación |
|---|---|
| **Consistencia** | Los nombres de los casos de uso deben iniciar con un verbo en infinitivo, como Registrar, Consultar, Actualizar, Validar o Generar. |
| **Trazabilidad** | Cada caso de uso debe estar relacionado con uno o varios requisitos funcionales de TRANSAFE. |
| **Completitud de Flujos** | El flujo normal debe describir las acciones del actor y las respuestas del sistema. |
| **Manejo de Errores** | Los flujos alternativos deben contemplar situaciones como datos inválidos, errores de autenticación o fallos de conexión. |
| **Claridad de Actores** | Los actores deben representar usuarios o servicios externos que interactúan con la plataforma. |
| **Coherencia Funcional** | Los casos de uso deben respetar las funcionalidades y restricciones establecidas en el alcance del proyecto. |
| **Relaciones UML** | Las relaciones `<<include>>` y `<<extend>>` deben utilizarse correctamente según el comportamiento de cada funcionalidad. |
| **Trazabilidad Documental** | Los diagramas deben coincidir con las fichas técnicas y los requisitos registrados en la matriz. |

### Consideraciones y Restricciones del Proyecto

La documentación de los casos de uso debe respetar las siguientes condiciones:

- **GPS:** TRANSAFE no desarrolla un sistema de posicionamiento propio; utiliza la integración con la plataforma GPS existente de la empresa.
- **Mapas:** se utilizan servicios externos de mapas y no se desarrollan mapas propios.
- **Autenticación:** la validación de identidad del conductor contempla reconocimiento facial y los mecanismos de verificación definidos para el proyecto.
- **Datos biométricos:** la información biométrica debe contar con medidas de protección y cifrado.
- **Alertas:** la detección de voz se limita al reconocimiento de la palabra clave de emergencia durante el turno activo.
- **Inteligencia artificial:** no se contempla la predicción de accidentes ni el reconocimiento de emociones.
- **Comandos de voz:** no se implementan comandos generales para controlar la aplicación mediante la voz.
- **Pasajeros:** el acceso al formulario de calificación se realiza mediante el código QR, sin necesidad de crear una cuenta.
- **Infraestructura:** el sistema utiliza servicios de almacenamiento en la nube y depende de la disponibilidad de los servicios externos integrados.


## Equipo de Trabajo y Créditos

**Institución:** Servicio Nacional de Aprendizaje (SENA).  
**Regional:** Boyacá.  
**Centro de Formación:** Centro Minero.  
**Programa:** Tecnólogo en Análisis y Desarrollo de Software (ADSO).  
**Proyecto Formativo:** TRANSAFE – Plataforma web para la gestión, monitoreo y seguridad del transporte.  
**Empresa:** TranSoga S.A.S.

**Aprendices responsables:**

- José Santiago Peña González.
- Stephany Julieth Pesca Riveros.
- Juliet Johana Ochoa Londoño.

**Vigencia:** Año 2026.

**TRANSAFE – Gestión, monitoreo y seguridad para el transporte.**