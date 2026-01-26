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

    A[Inicio] --> B[Diagnóstico de la empresa]

    B --> C{Identificar áreas a digitalizar}

    C -->|Administración| D[Digitalizar contabilidad y finanzas]
    C -->|Obra| E[Digitalizar gestión de obras]
    C -->|Compras| F[Digitalizar compras y almacén]
    C -->|RRHH| G[Digitalizar recursos humanos]

    D --> H[Seleccionar software ERP o contable]
    E --> I[Seleccionar software de control de obra]
    F --> J[Sistema de compras e inventarios]
    G --> K[Sistema de RRHH]

    H --> L[Capacitación del personal]
    I --> L
    J --> L
    K --> L

    L --> M[Integración de sistemas]
    M --> N[Automatización de procesos]
    N --> O[Monitoreo con KPIs]

    O --> P{¿Resultados correctos?}

    P -->|Sí| Q[Optimización continua]
    P -->|No| R[Ajustes y mejoras]
    R --> N

    Q --> S[Empresa digitalizada]


### Explicación (8–12 líneas)
(Describe el flujo front → API → BBDD/storage y dónde entra la cloud)

### Mapeo de funciones cloud a componentes (mínimo 3)
- Procesamiento → …
- Ejecución → …
- Almacenamiento → …
- Intercambio → … (opcional si ya tienes 3)

## 📚 Fuentes (enlaces oficiales)
(Enlaces oficiales usados en la tabla A y en la B)
