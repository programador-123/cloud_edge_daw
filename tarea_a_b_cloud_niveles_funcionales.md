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

flowchart TD
    A[Inicio del proyecto] --> B[Analizar la empresa<br/>- Qué tipo de empresa es<br/>- A qué clientes va dirigida<br/>- Qué uso hace de  la tecnología]
    B --> C[Decidir qué se quiere conseguir<br/>- Conseguir más clientes<br/>- Enseñar trabajos realizados<br/>- Dar una mejor imagen]
    C --> D[Comprar dominio y hosting]
    D --> E[Instalar WordPress]
    E --> F[Elegir un diseño sencillo y profesional<br/>(que se vea bien en móvil)]
    F --> G[Crear las páginas principales<br/>- Inicio<br/>- Servicios<br/>- Proyectos<br/>- Quiénes somos<br/>- Contacto]
    G --> H[Añadir plugins necesarios<br/>- Seguridad<br/>- SEO<br/>- Formularios<br/>- Copias de seguridad]
    H --> I[Subir contenido a la web<br/>- Textos explicativos<br/>- Fotos de obras<br/>- Ejemplos de trabajos]
    I --> J[Mejorar la visibilidad en Google<br/>- Perfil de empresa<br/>- Palabras clave locales]
    J --> K[Añadir formas de contacto<br/>- Formulario de presupuesto<br/>- WhatsApp<br/>- Redes sociales]
    K --> L[Publicar la página web]
    L --> M[Mantener la web actualizada<br/>- Nuevos proyectos<br/>- Seguridad<br/>- SEO]
    M --> N[Fin / mejora continua]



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
