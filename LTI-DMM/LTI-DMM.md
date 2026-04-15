# LTI — Sistema de Seguimiento de Candidatos del Futuro

> **Versión:** 1.0 (Diseño Inicial)
> **Autores:** Equipo LTI
> **Fecha:** Abril 2026

---

## 1. Descripción Breve del Software LTI

**LTI** es un Sistema de Seguimiento de Candidatos (ATS, por sus siglas en inglés) de nueva generación diseñado para pequeñas y medianas empresas (PYMES) y agencias de selección que están cansadas de elegir entre herramientas potentes pero complejas o simples pero limitadas.

La promesa central de LTI: **IA que realmente funciona, no solo IA con marketing.**

### Valor Añadido

| Diferenciador | Cómo lo entrega LTI |
|---------------|---------------------|
| **95%+ de Precisión en Parsing de Currículums** | Modelos ML propietarios entrenados con más de 10M de currículums — sin más bucles de corrección manual |
| **Experiencia del Candidato Primero** | Flujo de solicitud hermoso y optimizado para móvil — candidatos comprometidos, no frustrados |
| **Precios Transparentes** | Publicados en nuestra web — sin llamada de ventas, sin extras sorpresa |
| **Colaboración en Tiempo Real** | Jefes de selección y reclutadores trabajan en el mismo sistema, con actualizaciones en vivo, comentarios y feeds de actividad |
| **Automatización con IA** | Enrutamiento inteligente, auto-programación, puntuación predictiva de candidatos — tareas repetitivas gestionadas automáticamente |

### Ventajas Competitivas

- **vs. BambooHR:** Potencia ATS completa, no una herramienta HR reducida
- **vs. Greenhouse/Ashby:** Precio un 40-50% inferior, sin complejidad empresarial
- **vs. legacy (Workday/Taleo):** UX moderna que no requiere 3 meses de onboarding
- **vs. todos los competidores:** Funciones de IA incluidas en el precio base — sin upsell de "nivel IA"

LTI apunta a empresas con **50–500 empleados** que necesitan herramientas de contratación de nivel empresarial sin el precio empresarial, los dolores de implementación, o la UX torpe.

---

## 2. Funciones Principales

### Funciones Core de ATS

1. **Publicación de Empleo y Distribución**
   - Crear y publicar empleos en la página de carreras de la empresa
   - Distribución con un clic a LinkedIn, Indeed, ZipRecruiter, Glassdoor
   - Páginas de carrera con marca y dominios personalizados

2. **Gestión de Candidatos**
   - Base de datos centralizada de candidatos con detección de duplicados
   - Historial completo de solicitudes por candidato
   - Etiquetas, notas, sistema de puntuación (1–5 estrellas)
   - Perfiles de candidatos con parsing de currículum, enlaces sociales, portafolio

3. **Gestión de Pipeline**
   - Tablero kanban visual por empleo (Aplicado → Screening → Entrevista → Oferta → Contratado)
   - Movimiento de candidatos arrastrar-y-soltar
   - Etapas de pipeline personalizadas por empleo/equipo
   - Acciones en masa (mover, etiquetar, email)

4. **Programación de Entrevistas**
   - Integración con calendario (Google Calendar, Outlook)
   - Round-robin, auto-programación, o reserva manual
   - Recordatorios automáticos a candidatos y entrevistadores
   - Generación automática de enlaces de videollamada (Zoom, Meet, Teams)

5. **Centro de Comunicación**
   - Plantillas de email con campos de fusión
   - Campañas de email en masa a candidatos
   - Notificaciones SMS (opcional)
   - Línea de tiempo de actividad por candidato

6. **Informes y Analíticas**
   - Seguimiento de tiempo-para-contratación
   - Efectividad de fuentes (qué portales de empleo traen los mejores candidatos)
   - Tasas de conversión del pipeline
   - Métricas de productividad del reclutador
   - Dashboards de contratación diversidad

### Funciones con IA (Incorporadas, no como Extra)

7. **Parsing Inteligente de Currículums**
   - Extrae automáticamente info de contacto, experiencia, educación, habilidades
   - Precisión del 95%+ en currículums estándar
   - Override manual con un clic
   - Soporte para PDF, DOCX, texto plano

8. **Emparejamiento de Candidatos con IA**
   - Puntuación de candidatos contra descripción del empleo usando emparejamiento semántico
   - Ranking de candidatos por puntuación de ajuste (0-100)
   - Destaca cualificaciones que faltan y que coinciden
   - Aprende de patrones de contratados/finalistas

9. **Chatbot con IA (24/7 Compromiso con Candidatos)**
   - Responde FAQs sobre el rol, empresa, beneficios
   - Recoge información de pre-screening (disponibilidad, expectativas salariales, autorización de trabajo)
   - Reserva slots de entrevista directamente
   - Mantiene a candidatos animados mientras los reclutadores duermen

10. **Preparación de Entrevistas con IA**
    - Genera preguntas de entrevista específicas por rol
    - Proporciona respuestas ideales de ejemplo
    - Ofrece consejos para la cultura específica de la empresa
    - Resumen post-entrevista con IA desde notas

11. **Automatización Inteligente de Flujos de Trabajo**
    - Enrutamiento automático de candidatos basado en criterios (ubicación, experiencia, salario)
    - Auto-rechazo de solicitudes incompletas
    - Auto-email de actualizaciones de estado en hitos configurables
    - Dispara automatizaciones basadas en acciones del candidato

### Funciones de Colaboración

12. **Colaboración de Equipo**
    - Feed de actividad en tiempo real por empleo
    - @mencionar miembros del equipo en comentarios
    - Notas compartidas y scorecards
    - Acceso de jefe de selección (solo lectura o control total)

13. **Control de Acceso Basado en Roles**
    - Roles de Admin, Reclutador, Jefe de Selección, Entrevistador
    - Permisos configurables por rol
    - Registro de auditoría para cumplimiento

14. **Centro de Notificaciones**
    - Notificaciones in-app
    - Resúmenes por email (diarios/semanales)
    - Integración con Slack/Teams
    - Notificaciones push en app móvil

---

## 3. Lean Canvas

```mermaid
mindmap
  root((LTI ATS))
    PROBLEMA
      Los ATS legacy tienen UX pobre
      Precios elevados para PYMES
      La IA es mayormente marketing
      Experiencia del candidato descuidada
      Precios opacos
      Dolores de integración
    SOLUCIÓN
      ATS con IA al 95%+ de precisión
      UX móvil hermosa
      Precios transparentes publicados
      Enfoque en experiencia del candidato
      Integraciones con un clic
      Todas las funciones en precio base
    PROPUESTA ÚNICA DE VALOR
      IA que realmente funciona
      Hermosa y potente
      Sin costes sorpresa
    MÉTRICAS CLAVE
      Tiempo-para-contratar
      Puntuación calidad candidato
      Productividad reclutador
      Tasa aceptación oferta
      NPS del candidato
    VENTAJA INJUSTA
      Modelos ML propietarios de parsing
      Implementación rápida (48hrs)
      Plataforma todo-en-uno
      Precios transparentes
    CANALES
      Venta directa (web)
      Consultorías HR socias
      Integraciones portales empleo
      Anuncios LinkedIn (reclutadores)
      Marketing de contenidos (blog)
    SEGMENTOS DE CLIENTES
      PYMES 50-500 empleados
      Agencias de selección
      Startups de alto crecimiento
      Empresas remote-first
    ESTRUCTURA DE COSTES
      Infraestructura SaaS
      Compute ML
      Soporte humano
      Mantenimiento integraciones
    FLUJOS DE INGRESOS
      Suscripción 199-499€/mes
      Precio por usuario 8-15€/usuario/mes
      Extras opcionales (SMS, analíticas advanced)
```

---

## 4. Casos de Uso Principales

### Caso de Uso 1: Screening de Candidatos con IA

**Objetivo:** El reclutador publica un empleo y recibe cientos de solicitudes. En lugar de revisión manual, la IA de LTI criba automáticamente, puntúa y ordena candidatos — mostrando el top 20% que coinciden con la descripción del puesto.

**Actores:**
- **Reclutador** — inicia el screening, revisa resultados de IA
- **Motor de IA** — parsea currículums, puntúa candidatos, ordena resultados
- **Jefe de Selección** — recibe candidatos preseleccionados para revisión final

**Flujo:**

```mermaid
flowchart LR
    A[Reclutador publica empleo<br/>con descripción del puesto] --> B[IA parsea todos<br/>los currículums recibidos]
    B --> C[IA puntúa cada candidato<br/>contra JD usando emparejamiento semántico]
    C --> D[IA ordena candidatos<br/>por puntuación de ajuste 0-100]
    D --> E[Candidatos top marcados<br/>como 'Altamente Recomendado']
    E --> F[Reclutador revisa<br/>candidatos top]
    F --> G{¿Revisión aprobada?}
    G -->|Sí| H[Candidato pasa a<br/>etapa Screening/Entrevista]
    G -->|No| I[Candidato rechazado<br/>con email automático]
    H --> J[IA genera preguntas de<br/>entrevista para el reclutador]
```

**Funciones Clave Utilizadas:**
- Publicación de empleo con JD completa
- Parsing de Currículums con IA (95%+ precisión)
- Emparejamiento de Candidatos con IA (puntuación semántica)
- Ordenamiento automático
- Plantillas de email para rechazo
- Transición de etapa del pipeline

**Beneficios:**
- Reduce tiempo de screening de 8 horas a 30 minutos
- Elimina sesgo inconsciente con criterios de puntuación consistentes
- Candidatos top nunca se escapan

---

### Caso de Uso 2: Coordinación Inteligente de Entrevistas

**Objetivo:** Programar entrevistas entre múltiples partes interesadas sin ping-pong de emails. La IA de LTI encuentra slots óptimos, envía invitaciones, genera enlaces de reunión y prepara a los entrevistadores con guías de preguntas generadas por IA.

**Actores:**
- **Reclutador** — coordina la programación
- **Jefe de Selección** — aprueba calendario final
- **Candidato** — recibe invitaciones, confirma disponibilidad
- **Motor de IA** — encuentra slots óptimos, genera materiales de preparación
- **Sistema de Calendario** — integración Google/Outlook

**Flujo:**

```mermaid
sequenceDiagram
    participant R as Reclutador
    participant AI as Motor de IA
    participant C as Candidato
    participant HM as Jefe de Selección
    participant Cal as Calendario

    R->>AI: Seleccionar 3 entrevistadores<br/>para puesto senior
    AI->>Cal: Comprobar disponibilidad<br/>para próximos 5 días
    Cal-->>AI: Slots disponibles devueltos
    AI->>AI: Encontrar slot óptimo que<br/>funcione para los 3 entrevistadores
    AI->>C: Enviar invitación entrevista<br/>con 3 opciones de horario
    C->>AI: Candidato selecciona<br/>Opción 2
    AI->>Cal: Reservar reunión para todos<br/>Generar enlace Zoom
    AI->>R: Confirmar reserva + enviar<br/>materiales de preparación
    R-->>HM: Notificar al jefe de selección<br/>entrevista programada
    Note over AI: IA genera preguntas específicas<br/>del rol + consejos
    AI->>HM: Enviar briefing con IA<br/>resumen del currículum del candidato
```

**Funciones Clave Utilizadas:**
- Integración con calendario (Google/Outlook)
- Auto-programación o slots sugeridos por IA
- Asignación round-robin
- Recordatorios automáticos (email + SMS)
- Generación automática de enlaces de videoconferencia
- Preparación de Entrevistas con IA (preguntas + consejos)

**Beneficios:**
- Elimina más de 10 intercambios de email por entrevista
- Candidatos obtienen programación 24/7
- Entrevistadores se presentan preparados, no improvisando

---

### Caso de Uso 3: Pipeline de Contratación Colaborativo

**Objetivo:** Múltiples miembros del equipo (reclutadores, jefes de selección, entrevistadores) trabajan juntos en la misma oferta de empleo en tiempo real — con visibilidad completa, notas compartidas y feedback transparente — para que las decisiones de contratación sean colaborativas, no en silos.

**Actores:**
- **Reclutador** — gestiona el pipeline, coordina equipo
- **Jefe de Selección** — aprueba contrataciones, define criterios
- **Entrevistador 1** — criba técnico
- **Entrevistador 2** — encaje cultural
- **Motor de IA** — detecta patrones, predice éxito

**Flujo:**

```mermaid
flowchart TB
    subgraph Pipeline["Empleo: Desarrollador Senior Frontend"]
        A1[Aplicado<br/>45 candidatos] -->|IA criba| A2[Screening<br/>12 candidatos]
        A2 -->|Reclutador revisa| A3[Etapa Entrevista<br/>5 candidatos]
        A3 -->|HM aprueba| A4[Ronda Final<br/>2 candidatos]
        A4 -->|Oferta| A5[Contratado<br/>1 candidato]
    end

    subgraph ColaboracionEquipo[" "]
        direction LR
        N1["👤 Reclutadora María<br/>Añadió nota: 'Strong React,<br/>pero gap salarial'"]
        N2["👤 JM Alex<br/>Aprobó progresión<br/>Comentario: 'Gran encaje cultural'"]
        N3["👤 Entrevistador Jordan<br/>Puntuación: 4.5/5<br/>Feedback: 'Mejor candidato técnico<br/>que hemos visto'"]
    end

    subgraph InsightsIA["Insights de IA"]
        direction TB
        I1["⚡ Insight IA: Candidato #12<br/>coincide 94% requisitos<br/>Alta probabilidad de retención"]
        I2["⚡ Insight IA: Pipeline estancado<br/>en etapa Entrevista desde<br/>10 Abril — considerar auto-seguimiento"]
    end

    A3 --> N1
    A3 --> N2
    A3 --> N3
    A3 --> I1
    A4 --> I2
```

**Funciones Clave Utilizadas:**
- Pipeline compartido (vista kanban)
- Feed de actividad con @menciones
- Scorecards y feedback compartido
- Recomendaciones de IA (puntuación + predicción retención)
- Analíticas de pipeline (¿dónde está el atasco?)
- Permisos por rol (JM ve, entrevistadores no)

**Beneficios:**
- Todos alineados con actualizaciones en tiempo real
- Decisiones de contratación respaldadas por datos, no instinto
- Sin más sorpresas de "no sabía que habíamos contratado a alguien"

---

## 5. Modelo de Datos

```mermaid
erDiagram
    Organizacion ||--o{ Usuario : "tiene"
    Organizacion ||--o{ Empleo : "publica"
    Organizacion ||--o{ Candidato : "contiene"
    
    Usuario ||--o{ Entrevista : "conducta"
    Usuario ||--o{ Actividad : "crea"
    
    Empleo ||--o{ Solicitud : "recibe"
    Empleo ||--o{ EtapaPipeline : "tiene"
    Empleo ||--o{ PortalEmpleo : "publica en"
    
    Candidato ||--o{ Solicitud : "envía"
    Candidato ||--o{ Currículum : "carga"
    Candidato ||--o{ PuntuacionIA : "recibe"
    
    Solicitud ||--o{ Entrevista : "programa"
    Solicitud ||--o{ Nota : "tiene"
    Solicitud ||--o{ Email : "recibe"
    Solicitud ||--o{ HistorialEtapaSolicitud : "registra"
    
    EtapaPipeline ||--o{ HistorialEtapaSolicitud : "registra"
    
    Entrevista ||--o{ FeedbackEntrevista : "recibe"
    
    PortalEmpleo ||--o{ PublicacionPortalEmpleo : "publica"

    Organizacion {
        uuid id PK
        string nombre
        string dominio
        string url_logo
        timestamp creado_en
        timestamp actualizado_en
    }

    Usuario {
        uuid id PK
        uuid organizacion_id FK
        string email
        string hashed_password
        string nombre
        string apellido
        string rol "ADMIN|RECLUTADOR|JEFE_SELECCION|ENTREVISTADOR"
        string url_avatar
        boolean activo
        timestamp creado_en
        timestamp actualizado_en
    }

    Empleo {
        uuid id PK
        uuid organizacion_id FK
        uuid creado_por FK
        string titulo
        text descripcion
        string departamento
        string ubicacion
        string tipo_empleo "TIEMPO_COMPLETO|PARCIAL|CONTRATO|PRACTICAS"
        decimal salario_min
        decimal salario_max
        string moneda_salario
        boolean es_remoto
        jsonb requisitos
        jsonb beneficios
        timestamp publicado_en
        timestamp cerrado_en
        string estado "BORRADOR|ABIERTO|PAUSADO|CERRADO"
        timestamp creado_en
        timestamp actualizado_en
    }

    Candidato {
        uuid id PK
        uuid organizacion_id FK
        string email
        string nombre
        string apellido
        string telefono
        string ubicacion
        string url_linkedin
        string url_portfolio
        text texto_currículum
        string educacion_mas_alta
        float años_experiencia
        jsonb habilidades
        jsonb historial_laboral
        timestamp creado_en
        timestamp actualizado_en
    }

    Solicitud {
        uuid id PK
        uuid empleo_id FK
        uuid candidato_id FK
        uuid etapa_actual_id FK
        float puntuacion_ia
        string valoracion "1|2|3|4|5"
        string estado "NUEVA|EN_REVISION|ENTREVISTA|OFERTA|CONTRATADO|RECHAZADO|RETIRADO"
        timestamp aplicado_en
        timestamp ultima_actividad_en
        timestamp creado_en
        timestamp actualizado_en
    }

    EtapaPipeline {
        uuid id PK
        uuid empleo_id FK
        string nombre
        int orden_indice
        string color
        boolean es_final
        timestamp creado_en
    }

    HistorialEtapaSolicitud {
        uuid id PK
        uuid solicitud_id FK
        uuid etapa_id FK
        timestamp entrado_en
        timestamp salido_en
        string motivo_salida
    }

    Entrevista {
        uuid id PK
        uuid solicitud_id FK
        uuid entrevistador_id FK
        timestamp programado_en
        int duracion_minutos
        string url_reunion
        string tipo_reunion "VIDEO|TELEFONO|PRESENCIAL"
        string estado "PROGRAMADA|COMPLETADA|CANCELADA|NO_PRESENTADO"
        jsonb preguntas_generadas_ia
        text notas
        timestamp creado_en
        timestamp actualizado_en
    }

    FeedbackEntrevista {
        uuid id PK
        uuid entrevista_id FK
        uuid entrevistador_id FK
        int valoracion
        text fortalezas
        text preocupaciones
        text recomendacion "MUY_SI|SI|NO|MUY_NO"
        jsonb puntuaciones_estructuradas
        timestamp creado_en
    }

    Nota {
        uuid id PK
        uuid solicitud_id FK
        uuid autor_id FK
        text contenido
        string tipo "COMENTARIO|EVALUACION|MARCA"
        timestamp creado_en
    }

    Email {
        uuid id PK
        uuid solicitud_id FK
        uuid enviado_por FK
        string asunto
        text cuerpo
        string template_id
        string estado "ENVIADO|FALLIDO|ENTREGADO|ABIERTO|CLICKEADO"
        timestamp enviado_en
    }

    PuntuacionIA {
        uuid id PK
        uuid candidato_id FK
        uuid empleo_id FK
        float puntuacion_total
        jsonb puntuaciones_dimension
        text resumen_coincidencia
        timestamp calculado_en
    }

    Actividad {
        uuid id PK
        uuid organizacion_id FK
        uuid usuario_id FK
        string tipo_entidad "EMPLEO|CANDIDATO|SOLICITUD|USUARIO"
        uuid entidad_id
        string accion
        jsonb metadatos
        timestamp creado_en
    }

    PortalEmpleo {
        uuid id PK
        string nombre
        string url_logo
        string url_template_publicacion
        boolean activo
    }

    PublicacionPortalEmpleo {
        uuid id PK
        uuid empleo_id FK
        uuid portal_id FK
        string id_externo
        string estado "ACTIVO|PAUSADO|EXPIRADO|ERROR"
        timestamp publicado_en
        timestamp actualizado_en
    }

    Automatizacion {
        uuid id PK
        uuid organizacion_id FK
        string nombre
        string tipo_disparador "SOLICITUD_CREADA|ETAPA_CAMBIADA|UMBRAL_PUNTUACION|TEMPORAL"
        jsonb config_disparador
        jsonb acciones
        boolean activo
        timestamp creado_en
    }
```

---

## 6. Diseño de Alto Nivel del Sistema

```mermaid
flowchart TB
    subgraph Clientes["Capa de Cliente"]
        WebApp["App Web<br/><small>React + TypeScript<br/>SPA Responsive</small>"]
        Mobile["App Móvil<br/><small>React Native<br/>iOS + Android</small>"]
        PortalC["Portal del Candidato<br/><small>Portal de empleo público<br/>Formulario de solicitud</small>"]
        PortalJ["Portal Jefe Selección<br/><small>Dashboard<br/>Vista pipeline</small>"]
    end

    subgraph API["Capa API"]
        Gateway["API Gateway<br/><small>Kong / AWS API GW<br/>Auth + Rate Limit</small>"]
        REST["REST API<br/><small>Node.js / Express<br/>o Next.js API routes</small>"]
        WS["Servidor WebSocket<br/><small>Actualizaciones real-time<br/>Feed de actividad</small>"]
    end

    subgraph Servicios["Capa de Servicios"]
        ServicioEmpleo["Servicio Empleo<br/><small>CRUD + publicar<br/>Gestión etapas</small>"]
        ServicioCandidato["Servicio Candidato<br/><small>Perfil + búsqueda<br/>Detección duplicados</small>"]
        ServicioSolicitud["Servicio Solicitud<br/><small>Pipeline + enrutamiento<br/>Transiciones estado</small>"]
        ServicioEntrevista["Servicio Entrevista<br/><small>Programación<br/>Sincronización calendario</small>"]
        ServicioNotificacion["Servicio Notificación<br/><small>Email + SMS + Push</small>"]
    end

    subgraph IA["Motor de IA"]
        MotorParsing["Motor de Parsing<br/><small>Extracción currículum<br/>Precisión 95%+</small>"]
        MotorEmparejamiento["Motor de Emparejamiento<br/><small>Puntuación semántica<br/>Embeddings vectoriales</small>"]
        MotorChatbot["Motor Chatbot<br/><small>NLP + Diálogo<br/>FAQ 24/7</small>"]
        MotorEntrevistaIA["Motor Entrevista IA<br/><small>Generación preguntas<br/>Resumen + consejos</small>"]
    end

    subgraph Datos["Capa de Datos"]
        Postgres[("PostgreSQL<br/><small>DB Principal<br/>Búsqueda full-text</small>")]
        Redis[("Redis<br/><small>Cache sesión<br/>Estado real-time</small>")]
        S3[("S3 / Almacenamiento Blob<br/><small>Ficheros currículum<br/>Assets media</small>")]
        ES[("Elasticsearch<br/><small>Búsqueda candidatos<br/>Consultas analíticas</small>")]
    end

    subgraph Externos["Integraciones Externas"]
        Calendario["Proveedores Calendario<br/><small>Google Calendar<br/>Outlook / M365</small>"]
        Portales["Portales de Empleo<br/><small>LinkedIn, Indeed<br/>ZipRecruiter, Glassdoor</small>"]
        VideoConf["Videoconferencia<br/><small>Zoom, Meet<br/>Teams</small>"]
        BackgroundCheck["Verificación Antecedentes<br/><small>Checkr<br/>Sterling</small>"]
        eSignature["Firma Electrónica<br/><small>DocuSign<br/>HelloSign</small>"]
        SlackTeams["Slack / Teams<br/><small>Notificaciones<br/>Integración búsqueda</small>"]
    end

    WebApp --> Gateway
    Mobile --> Gateway
    PortalC --> Gateway
    PortalJ --> Gateway

    Gateway --> REST
    Gateway --> WS

    REST --> ServicioEmpleo
    REST --> ServicioCandidato
    REST --> ServicioSolicitud
    REST --> ServicioEntrevista
    REST --> ServicioNotificacion

    ServicioCandidato --> MotorParsing
    ServicioSolicitud --> MotorEmparejamiento
    ServicioCandidato --> MotorChatbot
    ServicioEntrevista --> MotorEntrevistaIA

    ServicioEmpleo --> Postgres
    ServicioCandidato --> Postgres
    ServicioSolicitud --> Postgres
    ServicioEntrevista --> Postgres

    ServicioEmpleo --> Redis
    ServicioCandidato --> Redis
    ServicioSolicitud --> Redis

    ServicioCandidato --> S3
    ServicioEmpleo --> S3

    ServicioEmpleo --> Elasticsearch
    ServicioCandidato --> Elasticsearch

    ServicioNotificacion --> Calendario
    ServicioEntrevista --> Calendario

    ServicioEmpleo --> Portales
    ServicioSolicitud --> Portales

    ServicioEntrevista --> VideoConf

    ServicioSolicitud --> BackgroundCheck
    ServicioSolicitud --> eSignature

    ServicioNotificacion --> SlackTeams

    MotorParsing --> ModelosIA[("Modelos IA<br/><small>OpenAI / Anthropic<br/>Modelos ML custom</small>")]
    MotorEmparejamiento --> ModelosIA
    MotorChatbot --> ModelosIA
    MotorEntrevistaIA --> ModelosIA

    style MotorParsing fill:#9f7
    style MotorEmparejamiento fill:#9f7
    style MotorChatbot fill:#9f7
    style MotorEntrevistaIA fill:#9f7
```

### Responsabilidades de Componentes

| Componente | Responsabilidad |
|------------|-----------------|
| **App Web (React)** | UI del reclutador, pipeline drag-drop, feed de actividad, dashboards analíticos |
| **App Móvil (React Native)** | Notificaciones push, vista rápida candidato, preparación entrevista en movimiento |
| **Portal del Candidato** | Listado de empleos públicos, formulario de solicitud, seguimiento de estado, chatbot |
| **Portal del Jefe de Selección** | Vista pipeline, envío de feedback, aprobaciones de contratación |
| **API Gateway** | Autenticación (JWT), rate limiting, enrutamiento de requests, logging |
| **REST API** | Lógica de negocio, validación de datos, gestión de transacciones |
| **Servidor WebSocket** | Notificaciones en tiempo real, actualizaciones colaborativas |
| **Servicio Empleo** | CRUD de empleos, configuración de etapas, publicación a portales |
| **Servicio Candidato** | Gestión de perfiles, búsqueda, fusión de duplicados, parsing de currículums |
| **Servicio Solicitud** | Gestión de pipeline, transiciones de etapa, disparadores de automatización |
| **Servicio Entrevista** | Programación, sincronización con calendario, recogida de feedback |
| **Motor de IA** | Parsing, emparejamiento, chatbot, preparación de entrevistas — todas las funciones IA |
| **PostgreSQL** | Almacenamiento relacional principal de datos |
| **Redis** | Gestión de sesiones, cache en tiempo real |
| **Elasticsearch** | Búsqueda rápida de candidatos, agregaciones analíticas |
| **S3** | Almacenamiento de ficheros de currículum, assets media |

---

## 7. Diagrama C4 — Motor de IA (Deep Dive)

### Nivel 1: Contexto

```mermaid
flowchart LR
    subgraph LTI["Sistema LTI ATS"]
        MotorIA["Motor de IA"]
        Core["Servicios Core<br/>ATS"]
    end

    R["Reclutador"] --> MotorIA
    R --> Core
    JM["Jefe de Selección"] --> MotorIA
    JM --> Core
    C["Candidato"] --> MotorIA
    C --> Core

    MotorIA -.->|Usa| IAExterna["IA Externa<br/>OpenAI / Anthropic"]

    style MotorIA fill:#9f7
    style Core fill:#cdf
```

### Nivel 2: Contenedor — Motor de IA

```mermaid
flowchart TB
    subgraph MotorIA["Contenedor Motor de IA"]
        direction TB
        APIGatewayIA["API Gateway de IA<br/><small>Punto de entrada unificado<br/>Auth + enrutamiento</small>"]
        
        subgraph ContainerParsing["Servicio de Parsing de Currículums"]
            ControladorParser["Controlador Parser"]
            Extractores["Extractores<br/><small>Experiencia, Educación<br/>Habilidades, Contacto</small>"]
            Normalizador["Normalizador de Datos"]
        end

        subgraph ContainerEmparejamiento["Servicio de Emparejamiento de Candidatos"]
            ControladorMatcher["Controlador Matcher"]
            Vectorizador["Vectorizador<br/><small>Empleo + Currículum → vectores</small>"]
            Calculador["Calculador<br/><small>Similitud coseno<br/>Puntuación compuesta</small>"]
        end

        subgraph ContainerChatbot["Servicio de Chatbot con IA"]
            ControladorBot["Controlador Bot"]
            NLU["Motor NLU<br/><small>Detección intención<br/>Extracción entidades</small>"]
            GestorDialogo["Gestor de Diálogo"]
            GeneradorRespuestas["Generador de Respuestas"]
        end

        subgraph ContainerEntrevista["Servicio de Entrevista IA"]
            ControladorEntrevista["Controlador Entrevista"]
            GeneradorPreguntas["Generador de Preguntas"]
            Resumidor["Resumidor de Entrevista"]
            MotorConsejos["Motor de Consejos"]
        end

        Modelos["Modelos IA<br/><small>GPT-4, Claude-3<br/>Custom fine-tuned</small>"]
        DBVectorial["DB Vectorial<br/><small>Pinecone / Weaviate<br/>Store de embeddings</small>"]
    end

    MotorIA --> APIGatewayIA
    APIGatewayIA --> ContainerParsing
    APIGatewayIA --> ContainerEmparejamiento
    APIGatewayIA --> ContainerChatbot
    APIGatewayIA --> ContainerEntrevista

    ContainerParsing --> Modelos
    ContainerEmparejamiento --> Modelos
    ContainerEmparejamiento --> DBVectorial
    ContainerChatbot --> Modelos
    ContainerEntrevista --> Modelos

    style ContainerParsing fill:#9f7,stroke:#2d8,stroke-width:2px
    style ContainerEmparejamiento fill:#9f7,stroke:#2d8,stroke-width:2px
    style ContainerChatbot fill:#9f7,stroke:#2d8,stroke-width:2px
    style ContainerEntrevista fill:#9f7,stroke:#2d8,stroke-width:2px
```

### Nivel 3: Componente — Servicio de Parsing de Currículums

```mermaid
flowchart TB
    subgraph ParserContainer["Servicio de Parsing de Currículums"]
        direction LR

        In["Entrada<br/><small>Currículum raw<br/>PDF/DOCX/TXT</small>"]
        
        Preprocesador["Preprocesador<br/><small>Extracción texto<br/>Detección codificación</small>"]
        
        ParserML["Parser ML<br/><small>GPT-4 + fine-tune custom<br/>Precisión 95%+</small>"]
        
        Extractor["Extractor Estructurado<br/><small>Experiencia → JSON<br/>Educación → JSON<br/>Habilidades → JSON</small>"]
        
        Deduplicador["Deduplicador<br/><small>Coincidencia con candidatos<br/>existentes por email</small>"]
        
        Normalizador["Normalizador<br/><small>Formato fechas<br/>Estandarización títulos<br/>Mapeo habilidades</small>"]
        
        Out["Salida<br/><small>Perfil Candidato Parsed<br/>Puntuaciones de confianza</small>"]
    end

    In --> Preprocesador
    Preprocesador --> ParserML
    ParserML --> Extractor
    Extractor --> Deduplicador
    Deduplicador --> Normalizador
    Normalizador --> Out

    DB[("DB Candidato<br/>PostgreSQL")]
    Deduplicador -.->|Verificar duplicados| DB

    style In fill:#fcc
    style Out fill:#cfc
```

### Nivel 4: Flujo de Datos del Parsing de Currículums

```mermaid
sequenceDiagram
    participant Cliente as Reclutador sube<br/>currículum
    participant API as API Gateway IA
    participant Pre as Preprocesador
    participant ML as Parser ML
    participant Dedup as Deduplicador
    participant Norm as Normalizador
    participant DB as PostgreSQL

    Cliente->>API: POST /parse-resume<br/>multipart/form-data
    API->>Pre: Bytes fichero raw
    Pre->>Pre: Extraer texto (PDF.js / mammoth)<br/>Detectar codificación
    Pre-->>API: String texto limpio
    API->>ML: Enviar texto a GPT-4
    Note over ML: System prompt: Extraer<br/>JSON estructurado de<br/>este currículum
    ML-->>API: JSON raw (puede tener<br/>inconsistencias)
    API->>Dedup: { nombre, email, teléfono }
    Dedup->>DB: SELECT * FROM candidatos<br/>WHERE email = ?
    DB-->>Dedup: ¿Candidato existente encontrado?
    Dedup-->>API: Resultado dedup + confianza
    API->>Norm: Normalizar fechas, títulos, habilidades
    Note over Norm: "Ene 2020-Mar 2022" →<br/>{ inicio: 2020-01, fin: 2022-03 }<br/>"Sr. Developer" → "Senior Developer"<br/>"React, Redux" → ["React", "Redux"]
    Norm-->>API: JSON normalizado
    API->>DB: INSERT candidato<br/>O UPDATE si duplicado
    API-->>Cliente: { candidate_id, parsed_data,<br/>confidence: 0.97, is_duplicate: false }
```

### Decisiones Clave del Motor de IA

| Decisión | Opción | Justificación |
|----------|--------|---------------|
| **Proveedor LLM** | OpenAI GPT-4 + Anthropic Claude | Mejor en su clase para parsing + generación; fallback si uno falla |
| **Store Vectorial** | Pinecone o Weaviate | Gestionado, escalable, soporta búsqueda híbrida |
| **Fallback Parsing** | Parser basado en reglas para currículums mal formados | Si LLM timeout, fallback a patrones regex |
| **Puntuación Confianza** | Confianza por campo + puntuación total | Reclutador sabe qué campos revisar |
| **Rate Limiting** | Cuotas por organización | Prevenir que un tenant consuma todo el presupuesto IA |
| **Manejo PII** | Sin PII enviada a LLMs externos sin consentimiento | Cumplimiento GDPR/CCPA; capa de anonimización interna |
| **Loop de Aprendizaje** | Resultados de contratado/finalista alimentan modelo de emparejamiento | Mejora precisión de puntuación con el tiempo |

---

## Apéndice: Stack Tecnológico Recomendado

| Capa | Tecnología |
|------|------------|
| **Frontend** | Next.js 14 (App Router), React 18, TypeScript, Tailwind CSS |
| **Móvil** | React Native, Expo |
| **API** | Next.js API Routes / Node.js + Express |
| **Tiempo real** | Socket.io o Pusher |
| **Base de datos** | PostgreSQL 15 (con pgvector para embeddings) |
| **Cache** | Redis (Upstash para serverless) |
| **Búsqueda** | PostgreSQL full-text + Elasticsearch para analíticas |
| **Almacenamiento Ficheros** | AWS S3 + CloudFront CDN |
| **Proveedores IA** | OpenAI GPT-4, Anthropic Claude, Hugging Face |
| **Auth** | NextAuth.js / Clerk |
| **Email** | SendGrid / Resend |
| **Calendario** | Google Calendar API, Microsoft Graph |
| **Video** | Zoom API, Google Meet API |
| **Hosting** | Vercel (frontend) + AWS / Railway (backend) |

---

*Documento generado como parte del ejercicio de diseño del sistema LTI.*