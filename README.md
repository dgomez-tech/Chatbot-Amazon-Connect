# 🤖 Chatbot de Atención al Cliente con Amazon Connect y Amazon Lex

![AWS](https://img.shields.io/badge/AWS-Cloud-orange) ![Amazon Connect](https://img.shields.io/badge/Amazon-Connect-blue) ![Amazon Lex](https://img.shields.io/badge/Amazon-Lex-purple)

## 📌 Descripción del proyecto

Este proyecto consiste en el desarrollo de una solución de atención
al cliente mediante un chatbot conversacional para **Conecta Company**,
implementado utilizando servicios de Amazon Web Services (AWS).

El sistema permite que los clientes interactúen desde una página web
con un asistente virtual capaz de interpretar consultas en lenguaje
natural, navegar entre diferentes opciones de atención y transferir
conversaciones a agentes humanos cuando sea necesario.

La solución fue desarrollada como parte de un proyecto práctico de
formación en Amazon Connect, integrando automatización conversacional,
procesamiento de lenguaje natural y atención humana.

---

## 🎯 Objetivos del proyecto

- Implementar un centro de atención al cliente en Amazon Connect.
- Configurar agentes y colas de atención.
- Integrar un widget de chat en una página web.
- Desarrollar un chatbot utilizando Amazon Lex.
- Implementar reconocimiento de intenciones mediante lenguaje natural.
- Diseñar flujos conversacionales con menús y submenús.
- Automatizar el enrutamiento de las consultas.
- Transferir conversaciones a agentes humanos.
- Validar el funcionamiento completo de la solución.

---

## 🛠️ Tecnologías utilizadas

| Tecnología | Función |
|------------|---------|
| Amazon Connect | Plataforma de atención al cliente |
| Amazon Lex | Reconocimiento de intenciones y procesamiento de lenguaje natural |
| AWS | Infraestructura y servicios cloud |
| Amazon S3 | Almacenamiento de archivos del sitio web |
| HTML y CSS | Interfaz web |
| Contact Flows | Diseño de los flujos de atención |
| BasicQueue | Cola de atención para agentes humanos |

---

## 🏗️ Arquitectura de la solución

La arquitectura integra una interfaz web con Amazon Connect
y Amazon Lex para ofrecer atención automatizada y humana
desde un mismo canal de comunicación.

### Flujo general

```mermaid
flowchart TD
    A["Cliente - Web Chat"] --> B["Amazon Connect"]
    B --> C["Mensaje de bienvenida"]
    C --> D["Menú principal - Amazon Lex"]

    D --> E["1. Inscripciones"]
    D --> F["2. Cursos y capacitaciones"]
    D --> G["3. Soporte técnico"]
    D --> H["4. Información financiera"]
    D --> I["5. Equipo comercial"]
    D --> J["6. Hablar con un agente"]

    E --> K["Submenú de inscripciones"]
    F --> L["Submenú de cursos"]

    K --> M1["BasicQueue"]
    L --> M2["BasicQueue"]
    G --> M3["BasicQueue"]
    H --> M4["BasicQueue"]
    I --> M5["BasicQueue"]
    J --> M6["BasicQueue"]

    M1 --> N["Agente humano"]
    M2 --> N["Agente humano"]
    M3 --> N["Agente humano"]
    M4 --> N["Agente humano"]
    M5 --> N["Agente humano"]
    M6 --> N["Agente humano"]
```

### Características del flujo

El chatbot presenta seis opciones principales:

| Opción | Funcionalidad |
|--------|---------------|
| 1. Inscripciones | Información sobre cursos disponibles y procesos de inscripción |
| 2. Cursos y capacitaciones | Consultas sobre duración, contenido y certificados |
| 3. Soporte técnico | Transferencia al equipo de soporte |
| 4. Información financiera | Atención humana para consultas financieras |
| 5. Equipo comercial | Comunicación con el equipo comercial |
| 6. Hablar con un agente | Transferencia directa a un agente humano |

**Consideraciones del diseño:**

- Las opciones 1 y 2 presentan submenús.
- Las opciones 3 a 6 derivan directamente a atención humana.
- El sistema interpreta expresiones en lenguaje natural.
- Los números identifican las opciones, pero no requieren DTMF.
- Se contempla una espera de respuesta de 1 minuto.
- Se permiten hasta 2 repeticiones cuando no se comprende la solicitud.
- Las transferencias se realizan mediante la cola `BasicQueue`.

---

## ⚙️ Implementación


### 🔹 Configuración del entorno

Se preparó la infraestructura necesaria para implementar
una solución de atención al cliente en AWS.

Actividades:

- Configuración de Amazon Connect.
- Creación del entorno de atención.
- Configuración de agentes.
- Preparación de los recursos necesarios.
- Configuración del almacenamiento web en Amazon S3.


![Configuración de S3](img/1-bucket-folder-html-css.png)

![Creación de agentes](img/2-screenshot-agent-created.png)

---

### 🔹Integración y configuración de Amazon Connect

Se configuró la instancia de Amazon Connect y los recursos
necesarios para gestionar las conversaciones.

Se trabajó en:

- Configuración de la instancia.
- Preparación del canal de chat.
- Diseño del flujo de atención.
- Asociación de los recursos de atención.
- Configuración de las rutas de transferencia.


![Diseño del Contact Flow](img/4-Flow.png)

---

### 🔹Desarrollo e integración del chatbot

Se implementó un chatbot conversacional utilizando Amazon Lex.

El bot permite reconocer las intenciones de los usuarios
y dirigir las conversaciones según las opciones configuradas.

#### Configuración de intenciones

Se definieron intents para interpretar las diferentes
solicitudes de los clientes.

![Configuración de intents](img/5-Intents.png)

#### Expresiones de entrenamiento

Para mejorar el reconocimiento de las solicitudes,
se configuraron expresiones de ejemplo (utterances).

Estas expresiones permiten que los usuarios interactúen
utilizando lenguaje natural sin necesidad de escribir
comandos exactos.

![Configuración de utterances](img/6-Utterances.png)

#### Integración con Amazon Connect

El chatbot se integró con los flujos de contacto de
Amazon Connect mediante el bloque `Get Customer Input`.

Este bloque permite interactuar con Amazon Lex para
interpretar la intención del cliente y determinar
la siguiente ruta del flujo.

---

## 💬 Funcionamiento del chatbot

El proceso de atención comienza cuando un usuario
accede al sitio web y abre el widget de chat.

### 1. Inicio de la conversación

El cliente recibe un mensaje de bienvenida:

> ¡Bienvenido a Conecta Company!
> Cuéntanos cómo podemos ayudarte.

### 2. Selección de opciones

El bot presenta seis categorías de atención:

1. Inscripciones.
2. Cursos y capacitaciones.
3. Soporte técnico.
4. Información financiera.
5. Equipo comercial.
6. Hablar con un agente.

### 3. Reconocimiento de intenciones

Amazon Lex interpreta los mensajes escritos por
el usuario y determina la intención correspondiente.

### 4. Navegación conversacional

Dependiendo de la intención identificada:

- Se presenta un submenú.
- Se continúa con el flujo configurado.
- Se transfiere la conversación a un agente humano.

### 5. Atención humana

Cuando se requiere intervención humana, Amazon Connect
transfiere la conversación a la cola `BasicQueue`.

Desde allí, un agente puede atender la solicitud.

#### Evidencia de funcionamiento

![Chat con agente](img/7-chat-with-agent.png)

---

## 📸 Capturas del proyecto

A continuación, se presentan las principales evidencias
del proceso de implementación.

| N.º | Evidencia |
|-----|-----------|
| 1 | Configuración del almacenamiento web en S3 |
| 2 | Creación de agentes |
| 3 | Configuración de la instancia de Amazon Connect |
| 4 | Diseño del flujo de contacto |
| 5 | Configuración de intents |
| 6 | Configuración de utterances |
| 7 | Conversación con un agente humano |

Las imágenes se encuentran disponibles en el directorio
[`img/`](./img/).

---

## 🌐 Demostración del proyecto

La solución está integrada en una página web alojada en
Amazon S3, desde donde los usuarios pueden interactuar
con el chatbot de Conecta Company.

### 🚀 Probar el chatbot en vivo

🌐 **[Acceder al chatbot de Conecta Company](http://conecta-company-daniel-gomez.s3-website-us-east-1.amazonaws.com/)**

### 🎥 Video demostrativo

El siguiente video muestra el funcionamiento completo
de la solución implementada.

Durante la demostración se puede observar:

- La interacción desde el widget web.
- La navegación por el menú principal y los submenús.
- El reconocimiento de intenciones mediante Amazon Lex.
- La transferencia de conversaciones a agentes humanos.

▶️ **[Ver video del chatbot funcionando](https://drive.google.com/drive/folders/15KaNcC37mTDcAdHIm9oO85Xr4NWUkXTH?usp=sharing)**

---

## 🧠 Conocimientos aplicados

Durante el desarrollo del proyecto se aplicaron
conocimientos relacionados con:

- Arquitectura de soluciones en AWS.
- Configuración de Amazon Connect.
- Administración de agentes y colas.
- Diseño de Contact Flows.
- Integración entre Amazon Connect y Amazon Lex.
- Procesamiento de lenguaje natural.
- Creación de intents y utterances.
- Automatización de flujos conversacionales.
- Integración de chat web.
- Resolución de errores de configuración.
- Pruebas funcionales de soluciones cloud.

---

## 🔧 Desafíos técnicos

Uno de los principales desafíos del proyecto fue
integrar correctamente Amazon Lex con Amazon Connect.

Durante las pruebas se presentaron inconvenientes
relacionados con:

- Reconocimiento de intenciones desde el widget web.
- Configuración del idioma del chatbot.
- Asociación del bot con los Contact Flows.
- Configuración del bloque `Get Customer Input`.
- Enrutamiento de conversaciones entre menús y submenús.

El análisis de los registros de ejecución permitió
identificar errores de configuración y realizar
los ajustes necesarios.

Esta etapa fue importante para comprender cómo
interactúan los diferentes componentes de la solución.

---

## 📂 Estructura del repositorio

```text
aws-amazon-connect-chatbot/
│
├── README.md
│
└── img/
    ├── 1-bucket-folder-html-css.png
    ├── 2-screenshot-agent-created.png
    ├── 3-screenshot-instance-amazon-connect.png
    ├── 4-Flow.png
    ├── 5-Intents.png
    ├── 6-Utterances.png
    └── 7-chat-with-agent.png
```

---

## ✅ Estado del proyecto

**Proyecto completado.**

Se implementó una solución de atención al cliente que
integra Amazon Connect y Amazon Lex, permitiendo
automatizar la recepción inicial de consultas y
transferir conversaciones a agentes humanos.

---

## 👨‍💻 Autor

Proyecto desarrollado como parte de una formación
práctica en Amazon Web Services.

**Tecnologías:** AWS · Amazon Connect · Amazon Lex · Amazon S3

---

⭐ Si este proyecto te resultó interesante,
puedes darle una estrella al repositorio.