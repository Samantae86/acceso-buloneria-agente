# acceso-buloneria-agente
Agente autónomo de cobranzas con IA, RAG y n8n.
# ACCESO BULONERÍA
## Agente inteligente para atención y gestión de cobranzas

Proyecto final — Coderhouse

## 1. Descripción del proyecto

ACCESO BULONERÍA es una solución de automatización desarrollada con n8n que integra inteligencia artificial, Google Sheets, Telegram y generación de documentos PDF para optimizar la gestión de cobranzas y la atención de clientes.

El sistema permite consultar información de cuentas corrientes, responder consultas mediante un agente de IA, generar estados de cuenta y enviar recordatorios automáticos de pago.

La solución busca reducir tareas operativas repetitivas, mejorar el seguimiento de las cuentas y facilitar el acceso a la información.

## 2. Objetivos

- Automatizar tareas relacionadas con la gestión de cobranzas.
- Brindar atención conversacional mediante un agente de inteligencia artificial.
- Consultar información financiera almacenada en Google Sheets.
- Generar y enviar estados de cuenta en formato PDF.
- Programar recordatorios de pago.
- Detectar registros incompletos y derivarlos a revisión manual.

## 3. Arquitectura de la solución

El proyecto está compuesto por tres workflows independientes e integrados:

### Workflow 1 — Agente IA de atención y cobranzas

Recibe mensajes a través de Telegram, identifica al cliente y consulta su información en Google Sheets.

Utiliza Gemini para interpretar las consultas y generar respuestas. Integra memoria conversacional y un sistema RAG para recuperar información de una base de conocimiento documental.

También puede ejecutar la generación de estados de cuenta cuando el cliente lo solicita.

[Ver capturas del Workflow 1](capturas/Workflow%201%20-%20Agente%20IA/)

### Workflow 2 — Generación de Estado de Cuenta PDF

Consulta los movimientos de la cuenta corriente del cliente, procesa débitos y créditos, calcula el saldo y genera un documento PDF.

El archivo se genera mediante HTML y Gotenberg, y se envía al cliente a través de Telegram.

[Ver capturas del Workflow 2](capturas/Workflow%202%20%E2%80%94%20Generaci%C3%B3n%20de%20Estado%20de%20Cuenta%20PDF/)

### Workflow 3 — Gestión automática de cobranzas

Ejecuta campañas programadas de recordatorios de pago.

Consulta los registros de Google Sheets, verifica las condiciones de envío, valida datos y contempla los días no laborables mediante una API de feriados.

Los envíos se registran en Google Sheets. Los registros con información incompleta se derivan a una hoja de revisión manual.

[[Ver capturas del Workflow 3](capturas/Workflow%203%20-%20Gesti%C3%B3n%20autom%C3%A1tica%20de%20cobranzas/)](https://github.com/Samantae86/acceso-buloneria-agente/tree/main/capturas/Worflow%203%20-%20Gesti%C3%B3n%20autom%C3%A1tica%20de%20cobranzas)

## 4. Tecnologías utilizadas

| Tecnología | Función |
|---|---|
| n8n | Automatización y orquestación de workflows |
| Google Sheets | Almacenamiento y consulta de datos |
| Gemini | Modelo de lenguaje del agente IA |
| Ollama | Generación local de embeddings |
| nomic-embed-text | Modelo de embeddings |
| RAG | Recuperación de información documental |
| Gotenberg | Conversión de HTML a PDF |
| Telegram | Interfaz de comunicación y pruebas |
| Docker | Ejecución de servicios locales |
| API de feriados | Validación de días no laborables |

## 5. Inteligencia artificial y RAG

El agente utiliza Gemini para interpretar las consultas y decidir qué herramientas ejecutar según la necesidad del cliente.

La arquitectura incorpora:

- Memoria conversacional para conservar el contexto de las interacciones.
- Google Sheets como fuente de información financiera.
- RAG para recuperar información desde el documento de conocimiento de la empresa.
- Ollama con `nomic-embed-text:latest` para generar embeddings localmente.

La memoria conversacional no se utiliza como fuente de datos financieros. Las consultas de cuentas corrientes se realizan sobre Google Sheets.

El almacenamiento vectorial utilizado es InMemory, por lo que la base documental debe volver a cargarse después de reiniciar el servicio.

## 6. Pruebas y validaciones

Los tres workflows fueron ejecutados y probados en un entorno controlado.

Se verificaron:

- Recepción y procesamiento de consultas mediante Telegram.
- Identificación de clientes.
- Consulta de información en Google Sheets.
- Respuestas generadas por el agente IA.
- Recuperación de información mediante RAG.
- Generación y envío de estados de cuenta PDF.
- Ejecución de campañas de recordatorios.
- Registro de envíos.
- Derivación de registros incompletos a revisión manual.

Los datos utilizados durante las pruebas son ficticios.

## 7. Retorno de inversión estimado (ROI)

Se elaboró un escenario hipotético de trabajo con 100 clientes con cuenta corriente activa y dos campañas mensuales.

| Indicador | Estimación |
|---|---:|
| Tiempo de gestión manual | 9 h 10 min |
| Tiempo de supervisión automatizada | 45 min |
| Tiempo ahorrado | 8 h 25 min |
| Reducción estimada | 92 % |

Estos valores corresponden a una estimación de referencia y no a mediciones de una operación real.

## 8. Instalación y configuración

Requisitos principales:

- Docker Desktop.
- n8n.
- Ollama.
- Gotenberg.
- Cuenta de Google con acceso a Google Sheets.
- API Key de Gemini.
- Bot de Telegram.

Pasos generales:

1. Instalar y ejecutar los servicios necesarios.
2. Importar los tres workflows JSON en n8n.
3. Configurar las credenciales de Google Sheets, Gemini y Telegram.
4. Configurar las rutas de archivos y direcciones de los servicios locales.
5. Verificar los identificadores de las hojas de cálculo.
6. Cargar el documento de conocimiento para el sistema RAG.
7. Ejecutar las pruebas de cada workflow.

Los parámetros de conexión deben adaptarse al entorno donde se instale el proyecto.

Consultar la documentación técnica incluida en el repositorio para obtener el procedimiento detallado.

## 9. Alcance y mejoras futuras

La versión presentada utiliza Telegram como canal de comunicación y pruebas.

Se contempla como mejora futura la integración con WhatsApp Business, junto con la adaptación de la solución a un entorno de producción, mayor volumen de clientes y nuevas funcionalidades de seguimiento.

## 10. Estructura del repositorio

```text
ACCESO-BULONERIA/
│
├── workflows/
│   ├── workflow-1-agente-ia.json
│   ├── workflow-2-estado-de-cuenta-pdf.json
│   └── workflow-3-gestion-cobranzas.json
│
├── capturas/
│   ├── workflow-1/
│   ├── workflow-2/
│   └── workflow-3/
│
├── documentacion/
│   └── documentacion-tecnica.pdf
│
└── README.md
