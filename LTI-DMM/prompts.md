# Prompts Utilizados para el Diseño del Sistema LTI

Este archivo documenta cada prompt de IA utilizado para generar los artefactos en `LTI-DMM.md`.

---

## Prompts de Investigación

### Prompt 1: Investigación de Mercado ATS

```
Investigar el mercado de ATS (Applicant Tracking System) para 2024-2025. Necesito entender:

1. Líderes del mercado (Greenhouse, Workday, Lever, Ashby, BambooHR, Freshteam, Bullhorn, Teamtailor, PINPOINT, Ceipal)
2. Características diferenciadoras clave en plataformas ATS modernas
3. Puntos de dolor comunes en herramientas ATS existentes (¿de qué se quejan los reclutadores?)
4. Funciones de IA que se están convirtiendo en estándar en ATS (parsing de currículums, emparejamiento de candidatos, chatbots, preparación de entrevistas)
5. Modelos de precios y mercados objetivo (PYME vs Enterprise)
6. Ecosistema de integraciones (portales de empleo, HRIS, calendarios, Slack, email)

Enfocarse en qué haría competitiva a una NUEVA startup de ATS. ¿Qué lagunas existen en el mercado? ¿Qué odian los usuarios de las soluciones actuales?

Devolver un resumen estructurado con puntos clave.
```

**Propósito:** Entender el panorama de mercado, posicionamiento competitivo y oportunidades para LTI.

**Salida Utilizada:** Secciones 1 (Descripción Breve), 2 (Funciones Principales), entradas de Lean Canvas, tabla de ventajas competitivas.

---

### Prompt 2: Estructura de Lean Canvas para SaaS/ATS

```
¿Cuál es la estructura del Lean Canvas y cómo lo lleno para un producto B2B SaaS (ATS - Sistema de Seguimiento de Candidatos)?

Explicar cada bloque con ejemplos relevantes para una startup HR tech.
```

**Propósito:** Entender el formato de Lean Canvas antes de diseñar el diagrama.

**Salida Utilizada:** Sección 3 (Estructura del diagrama Lean Canvas).

---

## Prompts de Generación de Secciones

### Prompt 3: Descripción Breve + Ventajas Competitivas

```
Eres un product manager de LTI, una startup que construye un ATS (Sistema de Seguimiento de Candidatos).

Escribe una descripción breve del software LTI enfocándote en:
- Qué hace
- Valor añadido vs. competidores
- Ventajas competitivas

Considera estos insights de mercado:
- Los ATS legacy (Workday, Taleo) tienen UX torpe, innovación lenta
- Los ATS modernos (Greenhouse, Ashby) son buenos pero caros para PYMEs
- BambooHR es simple pero limitado
- La mayoría de "funciones IA" en ATS existentes son marketing superficial
- El mercado PYME está desatendido - necesita herramienta potente a precio de mid-market
- La opacidad de precios es estándar en la industria - oportunidad para transparencia

Cliente objetivo: PYMES con 50-500 empleados, agencias de selección

Incluir una tabla comparando LTI vs. competidores en: Precio, Calidad IA, UX, Velocidad Implementación, Experiencia Candidato
```

**Propósito:** Generar Sección 1 con posicionamiento competitivo.

---

### Prompt 4: Lista de Funciones Principales

```
Listar las funciones/características principales para un ATS con IA (Sistema de Seguimiento de Candidatos).

Incluir:
1. Funciones core de ATS (publicación de empleo, gestión de candidatos, pipeline, programación, comunicación, reporting)
2. Funciones con IA (parsing de currículums, emparejamiento de candidatos, chatbot, preparación de entrevistas, automatización de flujos de trabajo)
3. Funciones de colaboración (notas de equipo, acceso basado en roles, feed de actividad, dashboard de jefe de selección)

Para cada función, dar una descripción de 1-2 líneas de qué hace.

Agrupar por categoría y numerar cada elemento.
```

**Propósito:** Generar Sección 2 (Lista de Funciones Principales).

---

### Prompt 5: Diagrama de Lean Canvas

```
Crear un Lean Canvas para LTI ATS (Sistema de Seguimiento de Candidatos).

Llenar cada bloque con contenido realista y específico para ATS:

PROBLEMA: Puntos de dolor de ATS legacy (UX pobre, caro, IA es marketing, experiencia candidato descuidada, precios opacos)

SOLUCIÓN: ATS con IA al 95%+ de precisión parsing, UX hermosa, precios transparentes, enfoque en candidato, integraciones con un clic

PROPUESTA ÚNICA DE VALOR: IA que realmente funciona + experiencia candidato primero

MÉTRICAS CLAVE: Tiempo-para-contratar, puntuación calidad candidato, productividad reclutador, tasa aceptación oferta

VENTAJA INJUSTA: Modelos ML propietarios, implementación rápida 48hrs, plataforma todo-en-uno

CANALES: Venta directa, consultorías HR socias, integraciones portales empleo, anuncios LinkedIn, marketing contenidos

SEGMENTOS DE CLIENTES: PYMES 50-500 empleados, agencias de selección, startups alto crecimiento, empresas remote-first

ESTRUCTURA DE COSTES: Infraestructura SaaS, compute ML, soporte humano, mantenimiento integraciones

FLUJOS DE INGRESOS: Suscripción 199-499€/mes, por usuario 8-15€/usuario/mes, extras opcionales (SMS, analíticas advanced)

Formatear como tabla markdown estructurada o texto estructurado.
```

**Propósito:** Generar contenido para Sección 3 (Lean Canvas).

---

### Prompt 6: Caso de Uso 1 — Screening con IA

```
Diseñar un caso de uso detallado para "Screening de Candidatos con IA" en un ATS.

Incluir:
1. Objetivo del caso de uso
2. Actores involucrados (Reclutador, Motor IA, Jefe de Selección, Candidato)
3. Flujo paso a paso (pasos numerados)
4. Funciones clave utilizadas del ATS
5. Beneficios / resultados

Hacerlo realista y específico para flujos de trabajo ATS modernos.
Incluir un diagrama de flujo Mermaid mostrando el flujo.
```

**Propósito:** Generar Caso de Uso 1 (Screening de Candidatos con IA).

---

### Prompt 7: Caso de Uso 2 — Coordinación Inteligente de Entrevistas

```
Diseñar un caso de uso detallado para "Coordinación Inteligente de Entrevistas" en un ATS.

Incluir:
1. Objetivo del caso de uso
2. Actores involucrados (Reclutador, Jefe de Selección, Candidato, Motor IA, Calendario)
3. Flujo paso a paso
4. Funciones clave utilizadas (integración calendario, programación con IA, generación enlaces reunión, materiales preparación entrevista)
5. Beneficios / resultados

Incluir un diagrama de secuencia Mermaid mostrando la interacción entre actores a lo largo del tiempo.
```

**Propósito:** Generar Caso de Uso 2 (Coordinación Inteligente de Entrevistas).

---

### Prompt 8: Caso de Uso 3 — Pipeline de Contratación Colaborativo

```
Diseñar un caso de uso detallado para "Pipeline de Contratación Colaborativo" en un ATS.

Incluir:
1. Objetivo del caso de uso
2. Actores involucrados (Reclutador, Jefe de Selección, Entrevistadores)
3. Cómo múltiples miembros del equipo colaboran en tiempo real
4. Funciones utilizadas (pipeline compartido, feed actividad, @menciones, notas compartidas, recomendaciones IA)
5. Beneficios / resultados

Incluir un diagrama de flujo Mermaid mostrando las etapas del pipeline con elementos de colaboración de equipo e insights de IA.
```

**Propósito:** Generar Caso de Uso 3 (Pipeline de Contratación Colaborativo).

---

### Prompt 9: Modelo de Datos para ATS

```
Diseñar un modelo de datos completo para un ATS (Sistema de Seguimiento de Candidatos).

Entidades a incluir:
- Organizacion (multi-tenant)
- Usuario (diferentes roles: Admin, Reclutador, Jefe de Selección, Entrevistador)
- Empleo (con requisitos, beneficios, rango salarial)
- Candidato (perfil, habilidades, historial laboral)
- Solicitud (vincula Empleo + Candidato, tiene estado y puntuación IA)
- EtapaPipeline (etapas personalizadas por empleo)
- HistorialEtapaSolicitud (registra movimiento por etapas)
- Entrevista (programada con entrevistador, tiene enlace reunión)
- FeedbackEntrevista (scorecard del entrevistador)
- Nota (comentarios, evaluaciones en solicitudes)
- Email (log de comunicación)
- PuntuacionIA (resultados puntuación IA por candidato por empleo)
- Actividad (log auditoría para cumplimiento)
- PortalEmpleo (integración para distribución de empleo)
- PublicacionPortalEmpleo (estado de publicación por empleo en cada portal)
- Automatizacion (reglas de flujo de trabajo)

Para cada entidad incluir:
- UUID clave primaria
- Campos requeridos con tipos
- Relaciones clave externa
- Timestamps

Formatear como diagrama ER de Mermaid.
```

**Propósito:** Generar Sección 5 (Modelo de Datos) con todas las entidades y relaciones.

---

### Prompt 10: Arquitectura de Sistema de Alto Nivel

```
Diseñar una arquitectura de sistema de alto nivel para un ATS con IA (Sistema de Seguimiento de Candidatos).

Capas a incluir:
1. Capa de Cliente (App Web, App Móvil, Portal Candidato, Portal Jefe de Selección)
2. Capa API (API Gateway, REST API, WebSocket para tiempo real)
3. Capa de Servicios (Servicio Empleo, Servicio Candidato, Servicio Solicitud, Servicio Entrevista, Servicio Notificación)
4. Motor de IA (Motor Parsing, Motor Emparejamiento, Motor Chatbot, Motor Entrevista IA)
5. Capa de Datos (PostgreSQL, Redis, S3, Elasticsearch)
6. Integraciones Externas (Calendario, Portales Empleo, Videoconferencia, Verificación Antecedentes, Firma Electrónica, Slack/Teams)

Para cada componente incluir:
- Qué hace (1 línea)
- Recomendación de tecnología

Formatear como diagrama de flujo Mermaid mostrando cómo se conectan los componentes.
Incluir una tabla resumen de responsabilidades.
```

**Propósito:** Generar Sección 6 (Diseño de Alto Nivel del Sistema).

---

### Prompt 11: Diagrama C4 — Motor de IA

```
Crear un diagrama C4 (Niveles de Contexto, Contenedor, Componente) para el Motor de IA de un ATS.

Nivel 1 (Contexto): Mostrar Motor de IA como componente dentro del sistema LTI, con actores externos (Reclutador, Jefe de Selección, Candidato) y proveedores IA externos.

Nivel 2 (Contenedor): Expandir Motor de IA para mostrar 4 sub-servicios:
- Servicio de Parsing de Currículums (extrae datos estructurados de currículums)
- Servicio de Emparejamiento de Candidatos (emparejamiento semántico contra descripciones de empleo)
- Servicio de Chatbot con IA (respuesta FAQs 24/7, pre-screening)
- Servicio de Entrevista IA (generación preguntas, consejos preparación entrevista)

Nivel 3 (Componente): Deep dive en Servicio de Parsing de Currículums mostrando:
- Preprocesador (extracción texto de PDF/DOCX)
- Parser ML (GPT-4 + fine-tune custom)
- Deduplicador (verificar contra candidatos existentes)
- Normalizador (formato fechas, estandarización títulos)

Nivel 4: Diagrama de secuencia de flujo de datos mostrando cómo un currículum va desde subida a perfil de candidato parseado.

Incluir tabla de decisiones arquitectónicas clave (proveedor LLM, store vectorial, rate limiting, manejo PII, loop de aprendizaje).
```

**Propósito:** Generar Sección 7 (Diagrama C4 para Motor de IA).

---

## Resumen

| Sección | Prompt Utilizado |
|---------|------------------|
| 1. Descripción Breve | #3 |
| 2. Funciones Principales | #4 |
| 3. Lean Canvas | #2, #5 |
| 4. Casos de Uso | #6, #7, #8 |
| 5. Modelo de Datos | #9 |
| 6. Diseño de Alto Nivel | #10 |
| 7. Diagrama C4 (Motor IA) | #11 |
| Investigación de Mercado | #1 |

*Prompts utilizados en total: 11*

*Nota: Todos los diagramas generados en formato Mermaid para compatibilidad con GitHub, GitLab y renderizadores Markdown.*