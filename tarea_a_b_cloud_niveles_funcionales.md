# # Tarea (a+b) · Cloud: niveles y funciones (DAW 1º)

## 🅰️ Tarea A — Niveles de cloud (IaaS/PaaS/SaaS)
Crea una tabla con 10 servicios reales. Incluye enlace oficial y justifica responsabilidades.

 Servicio | Proveedor | Nivel (IaaS/PaaS/SaaS) | Enlace oficial | ¿Qué gestiona el proveedor? | ¿Qué gestiona el equipo/usuario? |
|---------|----------|-------------------------|----------------|-----------------------------|----------------------------------|
| Amazon | AWS | IaaS | https://aws.amazon.com/ec2/ | Infraestructura física, virtualización, red y almacenamiento | Sistema operativo, aplicaciones, datos y seguridad |
| Google | Google Cloud | IaaS | https://cloud.google.com/compute | Hardware, red y virtualización | Sistema operativo, aplicaciones y datos |
| Azure Virtual Machines | Microsoft Azure | IaaS | https://azure.microsoft.com/services/virtual-machines/ | Servidores, almacenamiento y red | SO, middleware, aplicaciones y datos |
| AWS | AWS | IaaS | https://aws.amazon.com/s3/ | Infraestructura de almacenamiento y durabilidad | Gestión de datos, permisos y políticas |
| Heroku | Salesforce | PaaS | https://www.heroku.com/ | Plataforma, runtime, escalado y mantenimiento | Código de la aplicación y datos |
| Google App Engine | Google Cloud | PaaS | https://cloud.google.com/appengine | Plataforma de ejecución y escalado automático | Lógica de la aplicación y datos |
| Azure App Service | Microsoft Azure | PaaS | https://azure.microsoft.com/services/app-service/ | Servidores de aplicaciones, runtime y parches | Código, configuración y datos |
| Salesforce CRM | Salesforce | SaaS | https://www.salesforce.com/ | Software completo, infraestructura y mantenimiento | Configuración funcional y datos |
| Google Workspace | Google | SaaS | https://workspace.google.com/ | Aplicaciones, seguridad e infraestructura | Uso de aplicaciones y datos |
| Dropbox | Dropbox | SaaS | https://www.dropbox.com/ | Software, almacenamiento y mantenimiento | Archivos y permisos |

## 🅱️ Tarea B — Funciones principales de cloud (arquitectura)
Incluye un diagrama (ASCII/Mermaid/imagen) y una explicación breve.

### Diagrama
# Digitalización de una empresa de construcción

# Diagrama de flujo

   ┌──────────────────────────────┐
│ Diagnóstico de la empresa    │
│ - Tipo de empresa            │
│ - Clientes                   │
│ - Nivel digital actual       │
└──────────────┬───────────────┘
               ↓
┌──────────────────────────────┐
│ Definir objetivos digitales  │
│ - Captar clientes            │
│ - Mostrar proyectos          │
│ - Mejorar imagen             │
└──────────────┬───────────────┘
               ↓
┌──────────────────────────────┐
│ Contratar dominio y hosting  │
└──────────────┬───────────────┘
               ↓
┌──────────────────────────────┐
│ Instalar WordPress           │
└──────────────┬───────────────┘
               ↓
┌──────────────────────────────┐
│ Elegir tema profesional      │
│ (responsive y visual)        │
└──────────────┬───────────────┘
               ↓
┌──────────────────────────────┐
│ Crear estructura web         │
│ - Inicio                     │
│ - Servicios                  │
│ - Proyectos                  │
│ - Sobre nosotros             │
│ - Contacto                   │
└──────────────┬───────────────┘
               ↓
┌──────────────────────────────┐
│ Instalar plugins esenciales  │
│ - Seguridad                  │
│ - SEO                        │
│ - Formularios                │
│ - Copias de seguridad        │
└──────────────┬───────────────┘
               ↓
┌──────────────────────────────┐
│ Crear contenidos digitales   │
│ - Textos profesionales       │
│ - Fotos reales de obras      │
│ - Casos de éxito             │
└──────────────┬───────────────┘
               ↓
┌──────────────────────────────┐
│ Optimización SEO local       │
│ - Google Business Profile    │
│ - Palabras clave locales     │
└──────────────┬───────────────┘
               ↓
┌──────────────────────────────┐
│ Integración de contacto      │
│ - Formularios presupuesto    │
│ - WhatsApp                   │
│ - Redes sociales             │
└──────────────┬───────────────┘
               ↓
┌──────────────────────────────┐
│ Publicación de la web        │
└──────────────┬───────────────┘
               ↓
┌──────────────────────────────┐
│ Mantenimiento y mejora       │
│ continua                     │
│ - Actualizar proyectos       │
│ - Seguridad                  │
│ - SEO                        │
└──────────────┴───────────────┘
               ↓
        ┌──────────────┐
        │ Fin / Ciclo  │
        └──────────────┘

### Explicación (8–12 líneas)
(Describe el flujo front → API → BBDD/storage y dónde entra la cloud)

El proceso comienza en el **frontend**, la web en WordPress donde el usuario navega y rellena formularios.
La información enviada pasa al **backend/API**, que procesa y valida los datos.
WordPress conecta el frontend con la **base de datos (BBDD)** MySQL.
En la BBDD se almacenan clientes, contenidos y solicitudes.
Las imágenes y documentos se guardan en **storage en la nube**.
La **cloud** aloja web, base de datos y almacenamiento.
Esto permite acceso remoto, escalabilidad y alta disponibilidad.
También facilita seguridad, copias de seguridad y mantenimiento.


### Mapeo de funciones cloud a componentes (mínimo 3)
- Procesamiento → Servidor cloud (hosting WordPress) que gestiona las peticiones, formularios y lógica del backend.
- Ejecución → WordPress + PHP en la nube, donde se ejecutan plugins, temas y funciones de la web.
- Almacenamiento → Base de datos MySQL y storage cloud para imágenes, documentos y copias de seguridad.
- Intercambio → APIs y servicios cloud (correo, WhatsApp, formularios) para enviar y recibir información entre usuarios y sistemas.

## 📚 Fuentes (enlaces oficiales)
(Enlaces oficiales usados en la tabla A y en la B)
