# Diseño de Software / Interfaz UI/UX (Scrum). – TRANSAFE

### Servicio Nacional de Aprendizaje (SENA) | Regional Boyacá – Centro Minero

**Programa de Formación:** Tecnólogo en Análisis y Desarrollo de Software (ADSO)  
**Proyecto Formativo:** TRANSAFE – Plataforma web para la gestión, monitoreo y seguridad del transporte.  
**Empresa:** TranSoga S.A.S.  

---

## 1. Propósito del Repositorio

Este repositorio contiene la documentación, especificación del diseño de software interfaz del proyecto **TRANSAFE**, una plataforma web desarrollada para TranSoga S.A.S., orientada a centralizar la gestión de usuarios, conductores, vehículos, monitoreo, alertas, novedades e información administrativa de la empresa.

El propósito de este repositorio es documentar y centralizar los artefactos de diseño de software e interfaz de usuario (**UI/UX**) de **TRANSAFE**, siguiendo las prácticas de la metodología **Scrum**. 

* **Problema que resuelve:** La dispersión de información operativa, el seguimiento manual de novedades y la falta de canales ágiles de alerta y calificación en el servicio de transporte de TranSoga S.A.S.
* **Objetivo:** Diseñar una solución web intuitiva, segura y centralizada mediante prototipos de baja y alta fidelidad (wireframes y mockups), garantizando una experiencia de usuario consistente antes del desarrollo.
* **Público objetivo:** Administradores operativos de la empresa, conductores en ruta y pasajeros del servicio de transporte.

## 2. Tecnologías y Estructura del Repositorio

### Tecnologías y Herramientas Previstas
* **Control de versiones:** Git y GitHub (GitHub Projects para gestión Scrum).
* **Editor de código:** Visual Studio Code.
* **Diseño UI/UX y Prototipado:** Figma / Canva.
* **Desarrollo Frontend (previsto):** HTML5, CSS3, JavaScript.

### Estructura del Repositorio
La documentación y los artefactos de diseño del proyecto se organizarán de la siguiente manera:

```bash
├── docs/
│   ├── actas/
│   │   ├── Acta_01_Concertacion_y_Propuestas.pdf
│   │   └── Acta_02_Wireframes_y_Diseno_Final.pdf
│   ├── evidencias_git/              # Capturas de configuración local por integrante
│   └── requisitos/                  # Documentación base (SRS y matriz)
├── diseno_ui/
│   ├── 01_propuestas_individuales/  # Paletas de color, fuentes e íconos
│   ├── 02_wireframes/               # Bocetos estructurales sin color ni imágenes
│   └── 03_mockups_alta_fidelidad/   # Pantallas finales y enlace a Figma/Canva
└── README.md                        # Información general y guía del proyecto
```


## 3. Flujo de Trabajo y Metodología Scrum

Para diseñar la solución de software de TRANSAFE de forma colaborativa y ordenada, se establece el siguiente flujo de trabajo:

```text
[1. Configurar entorno local de Git y GitHub]
                    ↓
[2. Concertar tareas y propuestas visuales (Acta 1)]
                    ↓
[3. Diseñar wireframes / estructura sin color]
                    ↓
[4. Consensuar paleta de colores, fuentes e íconos]
                    ↓
[5. Crear prototipos de alta fidelidad (Acta 2)]
                    ↓
[6. Validar accesibilidad, contraste y enlaces públicos]
                    ↓
[7. Registrar trazabilidad en GitHub Projects]
```

## 4. Enlaces de Diseño y Gestión (Scrum)

* **Prototipo en Figma / Canva:** [Ver diseño UI/UX de TRANSAFE] ([https://www.figma.com/design/Ho3S1q7nzUeWE7jfxRuJq9/Sin-t%C3%ADtulo?node-id=45-295&m=dev&t=J7mBfaOqaV8mzl8C-1](https://www.figma.com/design/Ho3S1q7nzUeWE7jfxRuJq9/Sin-t%C3%ADtulo?node-id=45-295&m=dev&t=Ww43SLrADcYvskpO-1))
* **Tablero Scrum (GitHub Projects):** [Ver tablero de tareas y avances](https://github.com)

---

## 5. Equipo de Trabajo

| Integrante | Rol en el Proyecto | Perfil de GitHub |
| :--- | :--- | :--- |
| **Stephany Julieth Pesca Riveros** | Scrum Master / Diseño UI | [@JuliethPesca](https://github.com) |
| **José Santiago Peña González** | Desarrollador / Diseño UI | [@Jpsesantiagopena](https://github.com) |
| **Juliet Johana Ochoa Londoño** | Desarrolladora / Diseño UI | [@UsuarioGitHub](https://github.com) |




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




**TRANSAFE – Gestión, monitoreo y seguridad para el transporte.**  
**Vigencia:** Año 2026
