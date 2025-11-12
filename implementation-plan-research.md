# Plan de Implementación - Plataforma de Evidencia Digital

## 1. Introducción

Este documento define el plan estratégico de implementación para la Plataforma de Evidencia Digital, una solución multi-tenant para seguridad ciudadana. El plan establece la secuencia de desarrollo por fases, arquitectura de alto nivel, estrategias de integración con IA, y oportunidades identificadas para la aplicación de agentes inteligentes con VoltAgent.

### 1.1 Objetivos del Plan

- Establecer una ruta clara de desarrollo desde fundaciones hasta producción
- Definir la arquitectura y componentes del sistema
- Identificar puntos estratégicos para aplicación de agentes IA
- Optimizar costos de IA mediante estrategias inteligentes
- Garantizar cumplimiento legal y seguridad multi-tenant

### 1.2 Alcance

El plan abarca cuatro fases principales de implementación (12-16 semanas totales), integrando análisis de visión con Gemini Vision API, gestión multi-tenant con Convex, y oportunidades de automatización inteligente con VoltAgent.

---

## 2. Arquitectura de Alto Nivel

### 2.1 Vista General del Sistema

El sistema está estructurado en tres capas principales con separación clara de responsabilidades:

**Capa de Presentación (Frontend)**
- Aplicación híbrida construida con Ionic React + TypeScript
- Interfaces adaptativas para web y dispositivos móviles
- Preprocesamiento local de imágenes antes de envío
- Caché local con IndexedDB para resultados de análisis

**Capa de Lógica de Negocio (Backend)**
- Convex como BaaS (Backend as a Service)
- Funciones serverless para queries y mutations
- Aislamiento automático por tenant (orgId)
- Orquestación de workflows y validaciones

**Capa de Inteligencia Artificial**
- Gemini Vision API para análisis multimodal
- VoltAgent para orquestación de agentes especializados
- Sistema de caché multinivel (cliente y servidor)
- Procesamiento paralelo y optimización de tokens

### 2.2 Modelo de Datos Multi-Tenant

Todas las entidades principales incluyen identificadores de organización y usuario para garantizar aislamiento:

| Tabla | Campos Clave | Índices Principales |
|-------|--------------|---------------------|
| **organizations** | id, name, settings, plan, createdAt | by_id |
| **memberships** | userId, orgId, role | by_user, by_org |
| **reports** | id, orgId, createdBy, data, status, createdAt, updatedAt | by_org, by_status, by_created_at |
| **evidence** | id, orgId, reportId, storageId, mimeType, analysisResults, createdBy, createdAt | by_org, by_report |
| **facial_records** | id, orgId, reportId, evidenceId, gender, ageRange, features, confidence, createdAt | by_org, by_report, by_created_at |
| **lpr_records** | id, orgId, reportId, evidenceId, plate, color, vehicleType, make, model, confidence, createdAt | by_org, by_plate, by_created_at |
| **analysis_cache** | imageHash, orgId, provider, results, createdAt | by_hash, by_org |
| **report_embeddings** | id, reportId, orgId, embedding, incidentType, createdAt | by_report, vectorIndex("by_embedding") |
| **ai_suggestions** | id, orgId, reportId, evidenceId, field, suggestedValue, confidence, status, createdBy, createdAt | by_org, by_report, by_status |
| **audit_log** | id, orgId, userId, action, entityType, entityId, changes, timestamp, ipAddress | by_org, by_user, by_timestamp |

**Estrategia de Aislamiento:**
- Cada query/mutation filtra automáticamente por orgId del usuario autenticado
- Storage segrega archivos mediante metadata (orgId)
- RLS (Row Level Security) implementado a nivel de Convex
- Auditoría completa de accesos cross-tenant
- Vector search con filterFields=["orgId"] para aislamiento en RAG

**Nuevas Tablas para Funcionalidades Avanzadas:**

**facial_records**: Almacena registros específicos de detección facial extraídos del análisis de evidencia. Permite búsquedas y analítica especializada.

**lpr_records** (License Plate Recognition): Registros de placas vehiculares detectadas. Facilita búsquedas rápidas por placa y análisis de vehículos recurrentes.

**report_embeddings**: Vectores semánticos de narrativas de reportes para RAG. Usa Convex Vector Search nativo con índice vectorial de 1536 dimensiones.

**ai_suggestions**: Registro histórico de todas las sugerencias de IA generadas, su aceptación/rechazo y ediciones. Permite análisis de calidad del asistente.

### 2.2.1 Estructura Detallada de Facial Records

**Tabla: facial_records**

| Campo | Tipo | Descripción | Validación |
|-------|------|-------------|------------|
| **id** | ID | Identificador único del registro facial | Generado automáticamente |
| **imageId** | ID (storage) | Referencia a la imagen de evidencia en Storage | Requerido, debe existir |
| **reportId** | ID (reports) | Reporte asociado | Requerido, debe existir |
| **orgId** | ID (organizations) | Organización propietaria del registro | Requerido, para aislamiento |
| **recordNumber** | String | Número de registro único (formato: FR-YYYYMMDD-XXXX) | Auto-generado, único por org |
| **personalInfo** | Object | Información personal detectada | Ver subestructura |
| **personalInfo.gender** | String | Género detectado | Enum: "male", "female", "unknown" |
| **personalInfo.ageRange** | String | Rango de edad estimado | Formato: "25-35", "36-45", etc. |
| **personalInfo.estimatedAge** | Number | Edad estimada (centro del rango) | Opcional, número entero |
| **incidentClassification** | Object | Clasificación del incidente | Ver subestructura |
| **incidentClassification.type** | String | Tipo de incidente | Enum: "theft", "vandalism", "trespassing", "assault", "suspicious", "other" |
| **incidentClassification.severity** | String | Severidad | Enum: "low", "medium", "high", "critical" |
| **incidentClassification.category** | String | Categoría | Texto libre, máx 100 caracteres |
| **biometricFeatures** | Object | Características biométricas | Ver subestructura |
| **biometricFeatures.facialFeatures** | Array<String> | Rasgos distintivos faciales | Ej: ["beard", "glasses", "hat"] |
| **biometricFeatures.hairColor** | String | Color de cabello | Texto libre o enum |
| **biometricFeatures.skinTone** | String | Tono de piel | Texto descriptivo |
| **biometricFeatures.height** | String | Altura estimada | Ej: "170-180 cm" |
| **biometricFeatures.build** | String | Complexión | Enum: "slim", "average", "athletic", "heavy" |
| **biometricFeatures.distinctiveMarks** | Array<String> | Marcas distintivas | Ej: ["tattoo on left arm", "scar on forehead"] |
| **confidence** | Number | Confianza promedio de detección | 0-1 (porcentaje como decimal) |
| **confidenceByField** | Object | Confianza por campo individual | {gender: 0.95, age: 0.78, ...} |
| **status** | String | Estado del registro | Enum: "active", "under_review", "archived", "flagged" |
| **flags** | Array<String> | Banderas especiales | Ej: ["high_priority", "recurrent", "verified"] |
| **metadata** | Object | Metadatos adicionales | Ver subestructura |
| **metadata.detectionDate** | Number | Timestamp de detección | Epoch milliseconds |
| **metadata.location** | String | Ubicación del incidente | Texto libre |
| **metadata.cameraId** | String | ID de cámara (si aplica) | Opcional |
| **metadata.verifiedBy** | ID (users) | Usuario que verificó | Opcional |
| **metadata.verifiedAt** | Number | Timestamp de verificación | Opcional |
| **metadata.notes** | String | Notas adicionales | Texto libre, máx 1000 caracteres |
| **createdBy** | ID (users) | Usuario creador | Requerido |
| **createdAt** | Number | Timestamp de creación | Auto-generado |
| **updatedAt** | Number | Timestamp de última actualización | Auto-actualizado |
| **importedFrom** | String | Fuente de importación | Opcional: "csv", "json", "api", null (creado en app) |

**Índices:**
- `by_org`: ["orgId"] - Para aislamiento multi-tenant
- `by_report`: ["reportId"] - Para acceso por reporte
- `by_record_number`: ["orgId", "recordNumber"] - Búsqueda única
- `by_status`: ["orgId", "status"] - Filtrado por estado
- `by_incident_type`: ["orgId", "incidentClassification.type"] - Por tipo de incidente
- `by_created_at`: ["orgId", "createdAt"] - Ordenamiento temporal

### 2.2.2 Estructura Detallada de LPR Records

**Tabla: lpr_records**

| Campo | Tipo | Descripción | Validación |
|-------|------|-------------|------------|
| **id** | ID | Identificador único del registro LPR | Generado automáticamente |
| **plate** | String | Placa vehicular normalizada | Requerido, normalizado (mayúsculas, sin espacios) |
| **plateOriginal** | String | Placa tal como fue detectada | Original sin normalizar |
| **plateCountry** | String | País de la placa | Enum: "CO" (Colombia), "MX", "US", etc. |
| **plateRegion** | String | Región/estado de emisión | Ej: "Bogotá", "Antioquia" |
| **vehicle** | Object | Información del vehículo | Ver subestructura |
| **vehicle.type** | String | Tipo de vehículo | Enum: "car", "motorcycle", "truck", "van", "bus", "other" |
| **vehicle.make** | String | Marca | Texto libre, máx 50 caracteres |
| **vehicle.model** | String | Modelo | Texto libre, máx 50 caracteres |
| **vehicle.year** | Number | Año estimado | Opcional, 1900-2100 |
| **vehicle.color** | String | Color principal | Texto libre o enum |
| **vehicle.secondaryColor** | String | Color secundario | Opcional |
| **owner** | Object | Información del propietario | Ver subestructura |
| **owner.name** | String | Nombre del propietario | Texto libre, máx 200 caracteres |
| **owner.idNumber** | String | Número de identificación | Opcional, encriptado |
| **owner.phone** | String | Teléfono de contacto | Opcional, encriptado |
| **owner.email** | String | Email de contacto | Opcional, encriptado |
| **owner.address** | String | Dirección | Opcional, encriptado |
| **owner.verified** | Boolean | Si la información fue verificada | Default: false |
| **reason** | Object | Razón del registro | Ver subestructura |
| **reason.type** | String | Tipo de razón | Enum: "incident", "watchlist", "authorized", "restricted", "stolen", "investigation" |
| **reason.description** | String | Descripción de la razón | Texto libre, máx 500 caracteres |
| **reason.severity** | String | Nivel de severidad | Enum: "info", "low", "medium", "high", "critical" |
| **reason.relatedIncidents** | Array<ID> | IDs de reportes relacionados | Referencias a reports |
| **status** | String | Estado del registro | Enum: "active", "resolved", "monitoring", "archived", "flagged" |
| **orgId** | ID (organizations) | Organización propietaria | Requerido, para aislamiento |
| **reportId** | ID (reports) | Reporte asociado | Opcional (puede existir sin reporte) |
| **evidenceId** | ID (evidence) | Evidencia de imagen/video | Opcional |
| **detectionDate** | Number | Fecha/hora de detección | Epoch milliseconds, requerido |
| **location** | Object | Ubicación de detección | Ver subestructura |
| **location.name** | String | Nombre del lugar | Ej: "Entrada Principal" |
| **location.address** | String | Dirección completa | Opcional |
| **location.coordinates** | Object | Coordenadas GPS | {lat: Number, lng: Number} |
| **location.cameraId** | String | ID de cámara | Opcional |
| **detectionCount** | Number | Número de detecciones de esta placa | Contador incremental |
| **lastSeenAt** | Number | Última vez vista | Auto-actualizado |
| **firstSeenAt** | Number | Primera vez vista | Auto-generado en creación |
| **confidence** | Number | Confianza de detección OCR | 0-1 (porcentaje como decimal) |
| **flags** | Array<String> | Banderas especiales | Ej: ["recurrent", "watchlist", "stolen", "vip"] |
| **alerts** | Array<Object> | Alertas generadas | [{type, message, createdAt}] |
| **metadata** | Object | Metadatos adicionales | Ver subestructura |
| **metadata.direction** | String | Dirección del vehículo | Enum: "entry", "exit", "passing" |
| **metadata.speed** | Number | Velocidad estimada (km/h) | Opcional |
| **metadata.verifiedBy** | ID (users) | Usuario que verificó | Opcional |
| **metadata.verifiedAt** | Number | Timestamp de verificación | Opcional |
| **metadata.notes** | String | Notas adicionales | Texto libre, máx 1000 caracteres |
| **createdBy** | ID (users) | Usuario creador | Requerido |
| **createdAt** | Number | Timestamp de creación | Auto-generado |
| **updatedAt** | Number | Timestamp de última actualización | Auto-actualizado |
| **importedFrom** | String | Fuente de importación | Opcional: "csv", "json", "api", null |

**Índices:**
- `by_org`: ["orgId"] - Para aislamiento multi-tenant
- `by_plate`: ["orgId", "plate"] - Búsqueda rápida por placa
- `by_plate_global`: ["plate"] - Solo para SuperAdmin (cross-tenant)
- `by_report`: ["reportId"] - Por reporte
- `by_status`: ["orgId", "status"] - Filtrado por estado
- `by_detection_date`: ["orgId", "detectionDate"] - Ordenamiento temporal
- `by_vehicle_type`: ["orgId", "vehicle.type"] - Por tipo de vehículo
- `by_flags`: ["orgId", "flags"] - Por banderas (watchlist, etc.)

### 2.2.3 Sistema de Importación/Exportación

**Formatos Soportados:**

**Importación:**
- **CSV**: Formato tabular con headers definidos
- **JSON**: Estructura de objetos con validación de schema
- **Excel (XLSX)**: Conversión a CSV en cliente antes de procesar

**Exportación:**
- **CSV**: Para análisis en Excel/Google Sheets
- **JSON**: Para integración con otros sistemas
- **PDF**: Reporte formateado con imágenes (opcional)

**Validaciones de Importación:**

| Validación | Facial Records | LPR Records |
|------------|----------------|-------------|
| Campos obligatorios | recordNumber o datos para generarlo, gender, ageRange | plate, vehicle.type, detectionDate |
| Formatos de fecha | ISO 8601 o timestamp | ISO 8601 o timestamp |
| Normalización | Género a enum, edad a rango | Placa a mayúsculas sin espacios |
| Deduplicación | Por recordNumber + orgId | Por plate + detectionDate + orgId |
| Límite de registros | 1000 por archivo | 1000 por archivo |
| Validación de imágenes | URLs válidas o base64 | Opcional |

**Proceso de Importación:**

```mermaid
graph TD
    A[Usuario sube archivo] --> B{Validar formato}
    B -->|Inválido| C[Error: formato no soportado]
    B -->|Válido| D[Parsear archivo]
    D --> E[Validar schema]
    E -->|Errores| F[Mostrar errores de validación]
    E -->|OK| G[Preview de registros]
    G --> H{Usuario confirma?}
    H -->|No| I[Cancelar importación]
    H -->|Sí| J[Mutation batch de Convex]
    J --> K[Insertar por lotes de 100]
    K --> L[Generar audit_log]
    L --> M[Retornar resumen]
    M --> N[Mostrar éxito + errores]
```

**Proceso de Exportación:**

```mermaid
graph TD
    A[Usuario selecciona registros/filtros] --> B[Query de Convex]
    B --> C[Aplicar filtros]
    C --> D[Limitar a 10,000 registros]
    D --> E{Formato seleccionado}
    E -->|CSV| F[Convertir a CSV]
    E -->|JSON| G[Serializar JSON]
    E -->|PDF| H[Generar PDF con template]
    F --> I[Descargar archivo]
    G --> I
    H --> I
    I --> J[Registrar en audit_log]
```

**Templates de Importación:**

**Facial Records CSV:**
```
recordNumber,gender,ageRange,incidentType,severity,facialFeatures,confidence,status,notes
FR-20250115-0001,male,25-35,theft,high,"beard,glasses",0.92,active,"Sospechoso principal"
FR-20250115-0002,female,18-25,suspicious,medium,"long hair",0.85,under_review,"Requiere verificación"
```

**LPR Records CSV:**
```
plate,vehicleType,make,model,color,ownerName,reasonType,severity,status,detectionDate,location
ABC123,car,Toyota,Corolla,red,Juan Perez,incident,high,active,2025-01-15T10:30:00Z,"Entrada Principal"
XYZ789,motorcycle,Honda,CBR,black,,watchlist,medium,monitoring,2025-01-15T11:45:00Z,"Parqueadero B"
```

### 2.3 Flujo de Análisis de Evidencia

```mermaid
graph TD
    A[Usuario carga imagen] --> B[Preprocesamiento Cliente]
    B --> C{Calcular SHA-256}
    C --> D{¿Existe en caché local?}
    D -->|Sí| E[Retornar resultados cached]
    D -->|No| F[Enviar a Convex Storage]
    F --> G{¿Existe en caché servidor?}
    G -->|Sí| H[Retornar desde caché servidor]
    G -->|No| I[Llamada a Gemini Vision API]
    I --> J[Análisis modo auto único]
    J --> K[Almacenar en caché servidor]
    K --> L[Retornar resultados]
    L --> M[Almacenar en caché local]
    M --> N[Presentar sugerencias al usuario]
    N --> O[Usuario valida/edita/descarta]
    O --> P[Aplicar a campos del reporte]
```

### 2.4 Arquitectura de Seguridad

**Autenticación y Autorización:**
- Convex Auth con soporte para Email/OTP/SSO
- MFA opcional para roles supervisores y administradores
- Tokens JWT con expiración configurable
- Renovación automática de sesiones

**Control de Acceso Basado en Roles (RBAC):**

| Rol | Permisos Principales |
|-----|---------------------|
| **Operador** | Crear borradores, cargar evidencia, ver propios reportes |
| **Analista** | Crear/editar reportes, analizar evidencia, validar sugerencias IA |
| **Supervisor** | Aprobar reportes, revisar auditoría, gestionar flujos de aprobación |
| **Admin** | Gestionar usuarios, configurar IA, definir políticas, acceso completo |

**Protección de Datos:**
- Cifrado en tránsito (HTTPS/TLS 1.3)
- Cifrado en reposo para almacenamiento
- URLs firmadas temporales para acceso a evidencia
- Eliminación de metadatos EXIF sensibles

---

## 2.5 Arquitectura de Interfaz: Landing y Backoffice

### 2.5.1 Landing Page Moderna

**Propósito:** Página pública de presentación del producto con información institucional, casos de uso y registro/login.

**Secciones Principales:**

| Sección | Contenido |
|---------|----------|
| **Hero** | Título impactante, subtítulo de valor, CTA ("Comenzar Gratis" / "Solicitar Demo"), imagen/video hero |
| **Características** | Grid de características principales con iconos (Análisis IA, Multi-tenant, Cumplimiento Legal, Optimización de Costos) |
| **Casos de Uso** | Centros comerciales, urbanismo, transporte - con imágenes y testimonios |
| **Estadísticas** | Métricas de impacto: "70% reducción en tiempo", "60% ahorro en costos IA", "99.5% disponibilidad" |
| **Cómo Funciona** | Proceso en 3-4 pasos visualizado (Cargar evidencia → Análisis IA → Validar → Exportar) |
| **Planes y Precios** | Tabla comparativa de planes (Free/Starter, Professional, Enterprise) |
| **Testimonios** | Carrusel de testimonios de clientes con foto, nombre, cargo, organización |
| **FAQ** | Accordion con preguntas frecuentes |
| **Footer** | Links legales (Privacidad, Términos), redes sociales, contacto |

**Tecnología:**
- Ionic React para consistencia con el backoffice
- Animaciones suaves con Framer Motion o similar
- Diseño responsivo (mobile-first)
- SEO optimizado (meta tags, structured data)
- Performance: Lazy loading de imágenes, code splitting

### 2.5.2 Backoffice con Sidebar Adaptativo

**Propósito:** Interfaz principal de trabajo para usuarios autenticados con navegación lateral intuitiva y adaptada por rol.

**Componentes Principales:**

```mermaid
graph LR
    A[Layout Principal] --> B[Sidebar]
    A --> C[Topbar]
    A --> D[Content Area]
    B --> E[Logo]
    B --> F[Menú Principal]
    B --> G[User Profile]
    C --> H[Breadcrumbs]
    C --> I[Notificaciones]
    C --> J[User Menu]
    D --> K[Vista Activa]
```

**Estructura de Sidebar:**

**Header del Sidebar:**
- Logo de la organización/plataforma
- Nombre de la organización (para tenants)
- Botón de colapsar/expandir sidebar

**Menú Principal (Adaptado por Rol):**

| Opción de Menú | Icono | Descripción | Roles con Acceso |
|----------------|-------|-------------|------------------|
| **Dashboard** | 📊 | Vista general con KPIs, gráficos de actividad, reportes recientes | Todos |
| **Buscar** | 🔍 | Búsqueda global de reportes con filtros avanzados, búsqueda semántica | Todos |
| **Reportes** | 📄 | Crear, editar, listar reportes con estados y filtros | Operador, Analista, Supervisor, Admin |
| **Facial Records** | 👤 | Listado de registros faciales detectados, búsqueda por características | Analista, Supervisor, Admin |
| **LPR Records** | 🚗 | Listado de placas detectadas, búsqueda por placa, análisis de recurrencia | Analista, Supervisor, Admin |
| **Evidencia** | 🖼️ | Galería de evidencia, filtros por tipo, fecha, análisis | Operador, Analista, Supervisor, Admin |
| **AI Sugerencias** | ✨ | Historial de sugerencias de IA, análisis de aceptación, calibración | Analista, Supervisor, Admin |
| **Auditar** | 🔒 | Logs de auditoría, actividad de usuarios, eventos de seguridad | Supervisor, Admin |
| **Settings** | ⚙️ | Configuración de perfil, organización, IA, usuarios (según rol) | Todos (contenido adaptado) |

**Subsecciones de Settings (Adaptadas por Rol):**

**Para Todos los Roles:**
- Mi Perfil: Información personal, cambio de contraseña, preferencias de notificación
- Apariencia: Tema claro/oscuro, tamaño de fuente

**Para Supervisores:**
- Organización: Información de la organización, configuración de políticas
- Usuarios y Roles: Gestión de usuarios del tenant (CRUD, asignación de roles)
- Configuración de IA: Umbrales de confianza, presupuesto mensual, proveedor preferido

**Para SuperAdmin (Gestión Multi-Tenant):**
- **Tenants:** CRUD completo de organizaciones
  - Crear nueva organización
  - Editar configuración de tenant (plan, límites, features habilitados)
  - Suspender/reactivar tenant
  - Ver métricas de uso por tenant
  - Configurar presupuesto de IA por tenant
- **Usuarios Globales:** Vista de todos los usuarios de todos los tenants
- **Métricas Globales:** Dashboard agregado de uso de plataforma
- **Configuración de Plataforma:** Features flags, configuración global de IA, límites por defecto

**Footer del Sidebar:**
- Avatar de usuario con nombre y rol
- Menú desplegable: Perfil, Cerrar sesión
- Indicador de plan actual (para tenants)

### 2.5.3 Flujo de Navegación

**Usuarios No Autenticados:**
1. Aterrizan en Landing Page
2. Clic en "Comenzar Gratis" o "Iniciar Sesión"
3. Formulario de registro/login (Convex Auth)
4. Verificación (email/OTP si aplica)
5. Redirección a Dashboard del Backoffice

**Usuarios Autenticados:**
1. Login directo a Dashboard
2. Navegación mediante Sidebar
3. Breadcrumbs en Topbar para ubicación
4. Acceso rápido mediante búsqueda global

### 2.5.4 Diseño Responsivo del Backoffice

**Desktop (>1024px):**
- Sidebar expandido por defecto (240-280px)
- Contenido principal ocupa el resto del ancho
- Menú siempre visible

**Tablet (768px - 1024px):**
- Sidebar colapsado por defecto (solo iconos, ~64px)
- Expandible mediante hover o clic
- Contenido se ajusta dinámicamente

**Mobile (<768px):**
- Sidebar oculto por defecto
- Accesible mediante botón hamburguesa en Topbar
- Sidebar como overlay de pantalla completa
- Cierre automático al seleccionar opción

### 2.5.5 Componentes Reutilizables del Backoffice

**Componentes de Layout:**
- `<BackofficeLayout>`: Container principal con Sidebar + Topbar + Content
- `<Sidebar>`: Navegación lateral adaptativa
- `<Topbar>`: Barra superior con breadcrumbs, notificaciones, user menu
- `<ContentArea>`: Área de contenido con padding y scroll

**Componentes de UI:**
- `<StatCard>`: Tarjeta de estadística para Dashboard (número, título, tendencia, icono)
- `<DataTable>`: Tabla con sorting, filtros, paginación, acciones por fila
- `<SearchBar>`: Barra de búsqueda global con autocompletado
- `<FilterPanel>`: Panel lateral de filtros avanzados
- `<ConfidenceBadge>`: Badge visual de nivel de confianza (Alto/Medio/Bajo con color)
- `<StatusBadge>`: Badge de estados (Borrador/En Revisión/Aprobado/Rechazado)
- `<RoleGuard>`: HOC para mostrar/ocultar contenido según rol

**Componentes Especializados:**
- `<EvidenceGallery>`: Galería de evidencia con zoom, lightbox, descarga
- `<FacialRecordCard>`: Tarjeta de registro facial con características
- `<LPRRecordCard>`: Tarjeta de registro de placa con detalles vehiculares
- `<AISuggestionPanel>`: Panel de sugerencias con acciones (aceptar/editar/descartar)
- `<AuditLogTable>`: Tabla especializada de logs con diff viewer
- `<TenantSelector>`: (SuperAdmin) Selector de tenant para vistas administrativas

### 2.5.6 Vistas Principales del Backoffice

**Dashboard:**
- Grid de StatCards con métricas principales
- Gráfico de tendencia de reportes (últimos 30 días)
- Lista de reportes recientes con acciones rápidas
- Alertas o notificaciones importantes
- (SuperAdmin) Métricas agregadas de todos los tenants

**Buscar:**
- SearchBar prominente con búsqueda global
- Opciones de búsqueda: texto completo, semántica (RAG), por campos específicos
- FilterPanel lateral con filtros avanzados
- Resultados en DataTable o Cards según preferencia
- Highlight de términos de búsqueda en resultados

**Facial Records:**
- Galería o tabla de registros faciales
- Filtros: género, rango de edad, fecha, confianza
- Vista detallada con evidencia asociada
- Exportación de registros filtrados
- Estadísticas: distribución de género, edad promedio

**LPR Records:**
- Tabla de placas detectadas
- Búsqueda rápida por placa (autocompletado)
- Filtros: color, tipo de vehículo, marca, modelo, fecha
- Vista detallada con evidencia asociada
- Análisis de recurrencia (placas vistas múltiples veces)
- Exportación y alertas para placas específicas

**AI Sugerencias:**
- Tabla de sugerencias históricas
- Filtros: estado (aceptada/editada/descartada), campo, confianza, fecha
- Métricas de calidad: tasa de aceptación por campo, confianza promedio
- Gráficos de tendencias de calidad del asistente
- Feedback loop: marcar sugerencias como incorrectas para mejora

**Auditar:**
- Tabla de eventos de auditoría con filtros temporales y por usuario
- Búsqueda por tipo de acción, entidad afectada
- Vista de diff para cambios en entidades
- Exportación de logs para auditorías externas
- Alertas automáticas para eventos críticos
- (SuperAdmin) Vista cross-tenant con selector de organización

---

## 3. Oportunidades de Aplicación de Agentes con VoltAgent

Basado en la investigación realizada, VoltAgent es un framework TypeScript de código abierto ideal para orquestar agentes IA con memoria, workflows y observabilidad integrada. Se identificaron las siguientes oportunidades estratégicas:

### 3.1 Agente de Análisis Inteligente de Evidencia

**Propósito:** Orquestar el análisis multimodal de evidencia con decisiones inteligentes sobre qué tipo de análisis aplicar.

**Capacidades:**
- Clasificación automática del tipo de evidencia (facial, vehicular, general, mixta)
- Selección dinámica del prompt óptimo según contenido detectado
- Manejo de análisis por lotes con priorización
- Retry inteligente en caso de fallos transitorios
- Aprendizaje de patrones de confianza por tipo de escena

**Implementación con VoltAgent:**
- Agente principal que coordina sub-agentes especializados
- Sub-agente de clasificación: determina tipo de contenido
- Sub-agente de análisis facial: especializado en extracción de rasgos
- Sub-agente de análisis vehicular: enfocado en placas y características
- Sub-agente de contexto general: ubicación, hora, objetos

**Beneficios:**
- Reducción de llamadas innecesarias a IA (hasta 40%)
- Mayor precisión mediante especialización
- Trazabilidad completa de decisiones
- Escalabilidad mediante paralelización

### 3.2 Agente Asistente de Redacción de Reportes (RAG)

**Propósito:** Asistir en la generación de narrativas coherentes y completas usando Retrieval-Augmented Generation.

**Capacidades:**
- Recuperación de reportes similares históricos como referencia
- Generación de narrativas basadas en plantillas y contexto
- Sugerencias de secciones faltantes o incompletas
- Verificación de consistencia entre evidencia y narrativa
- Adaptación a estilo de redacción del usuario o la organización

**Implementación con VoltAgent y Convex Vector Search:**
- **SIMPLIFICACIÓN CLAVE**: Uso de Convex Vector Search nativo (elimina necesidad de Pinecone u otro servicio externo)
- Tabla `report_embeddings` con índice vectorial nativo de Convex
- Embeddings generados con OpenAI text-embedding-3-small (1536 dimensiones)
- Retriever personalizado que ejecuta `ctx.vectorSearch` en Convex Actions
- Filtros por tenant (orgId) y tipo de incidente para búsquedas contextualizadas
- Agente VoltAgent generador que produce narrativas basadas en contexto recuperado
- Workflow que combina recuperación + validación + generación
- Memoria de conversación para iteración con el usuario

**Arquitectura de Vector Search en Convex:**

| Componente | Descripción |
|------------|-------------|
| **Schema** | `report_embeddings` con campo `embedding: v.array(v.float64())` |
| **Índice Vectorial** | `.vectorIndex("by_embedding", { vectorField: "embedding", dimensions: 1536, filterFields: ["orgId", "incidentType"] })` |
| **Generación** | Action que llama OpenAI API para crear embeddings de narrativas aprobadas |
| **Búsqueda** | Action con `ctx.vectorSearch` que retorna reportes similares por cosine similarity |
| **Filtrado** | Automático por orgId para mantener aislamiento multi-tenant |

**Beneficios:**
- Reducción del 50-70% en tiempo de redacción
- Consistencia en formato y terminología
- Aprendizaje continuo de mejores prácticas
- Cumplimiento automático de estándares legales
- **COSTO REDUCIDO**: Elimina suscripción a servicio de vector DB externo
- **SIMPLICIDAD**: Todo en una sola plataforma (Convex)
- **CONSISTENCIA**: Vector search reactivo y siempre actualizado

### 3.3 Agente de Validación y Control de Calidad

**Propósito:** Verificar automáticamente la completitud y coherencia de los reportes antes de aprobación.

**Capacidades:**
- Validación de campos obligatorios por tipo de incidente
- Verificación de coherencia entre datos estructurados y narrativa
- Detección de inconsistencias temporales o geográficas
- Comprobación de formatos (placas, fechas, identificadores)
- Sugerencias de mejora basadas en reglas de negocio

**Implementación con VoltAgent:**
- Agente supervisor que ejecuta suite de validaciones
- Sub-agentes especializados por tipo de validación
- Sistema de evals (evaluaciones) integrado
- Guardrails configurables por organización
- Flujo de trabajo condicional según resultados

**Beneficios:**
- Reducción de errores humanos en reportes
- Cumplimiento consistente de estándares
- Feedback inmediato al analista
- Reducción de rechazos en fase de supervisión

### 3.4 Agente de Optimización de Costos de IA

**Propósito:** Gestionar inteligentemente el uso de APIs de IA para minimizar costos sin sacrificar calidad.

**Capacidades:**
- Decisión dinámica sobre cuándo usar análisis completo vs ligero
- Gestión inteligente de caché (invalidación, prefetching)
- Selección de proveedor óptimo según tipo de análisis y costo
- Monitoreo en tiempo real de presupuesto por organización
- Alertas y throttling cuando se aproximan límites

**Implementación con VoltAgent:**
- Agente de routing que selecciona proveedor (Gemini vs OpenAI Vision)
- Memoria persistente de patrones de uso y costos
- Workflow con decisiones basadas en presupuesto restante
- Integración con VoltOps para observabilidad de costos
- Herramientas (tools) para consultar precios y uso actual

**Beneficios:**
- Reducción de 40-60% en costos de IA
- Transparencia total de gasto por tenant
- Prevención de sobrecostos inesperados
- Optimización continua basada en datos

### 3.5 Agente de Supervisión y Auditoría

**Propósito:** Monitorear actividad del sistema y detectar anomalías o patrones de cumplimiento.

**Capacidades:**
- Detección de accesos no autorizados o sospechosos
- Identificación de patrones de uso inusuales
- Verificación automática de cumplimiento de políticas
- Generación de reportes de auditoría automatizados
- Alertas en tiempo real para eventos críticos

**Implementación con VoltAgent:**
- Agente de monitoreo continuo con memoria de patrones normales
- Sub-agente de detección de anomalías
- Workflow de escalamiento según severidad
- Integración con sistema de audit_log
- Herramientas de notificación (email, Slack, webhooks)

**Beneficios:**
- Cumplimiento proactivo de Ley 1581
- Detección temprana de incidentes de seguridad
- Reducción de carga en equipos de compliance
- Trazabilidad completa para auditorías externas

### 3.6 Arquitectura de Integración con VoltAgent

```mermaid
graph TB
    subgraph "Frontend - Ionic React"
        UI[Interfaz Usuario]
    end
    
    subgraph "Convex Backend"
        API[Mutations/Queries]
        DB[(Database)]
        Storage[File Storage]
    end
    
    subgraph "VoltAgent Orchestration Layer"
        Supervisor[Agente Supervisor]
        
        subgraph "Agentes Especializados"
            A1[Análisis Evidencia]
            A2[Asistente Redacción RAG]
            A3[Validación QA]
            A4[Optimización Costos]
            A5[Supervisión Auditoría]
        end
        
        Memory[Sistema de Memoria]
        VoltOps[Observabilidad VoltOps]
    end
    
    subgraph "Servicios IA Externos"
        Gemini[Gemini Vision API]
        OpenAI[OpenAI Vision API]
        Vector[Vector DB - RAG]
    end
    
    UI --> API
    API --> Supervisor
    Supervisor --> A1
    Supervisor --> A2
    Supervisor --> A3
    Supervisor --> A4
    Supervisor --> A5
    
    A1 --> Gemini
    A1 --> OpenAI
    A2 --> Vector
    A2 --> Gemini
    A4 --> Gemini
    A4 --> OpenAI
    
    Supervisor --> Memory
    Supervisor --> VoltOps
    
    A1 --> DB
    A2 --> DB
    A3 --> DB
    A5 --> DB
    A1 --> Storage
```

### 3.7 Estrategia de Implementación de Agentes

**Fase 1: Fundaciones**
- Configurar VoltAgent core framework
- Implementar agente básico de análisis de evidencia
- Integrar VoltOps para observabilidad inicial

**Fase 2: Agentes Especializados**
- Desarrollar agente RAG para asistencia de redacción
- Implementar agente de optimización de costos
- Configurar sistema de memoria persistente

**Fase 3: Orquestación Avanzada**
- Desplegar agente supervisor multi-agente
- Implementar agente de validación y QA
- Integrar workflows condicionales complejos

**Fase 4: Inteligencia Avanzada**
- Activar agente de auditoría y supervisión
- Implementar aprendizaje continuo de patrones
- Optimización basada en métricas de producción

---

## 4. Plan de Implementación por Fases

### 4.1 Fase 0: Fundaciones (Semanas 1-2)

**Objetivo:** Establecer infraestructura base y configuraciones críticas.

**Entregables:**

**4.1.1 Configuración de Convex**
- Inicializar proyecto Convex
- Definir esquema de base de datos multi-tenant
- Configurar Convex Auth con proveedores necesarios
- Establecer índices principales para queries eficientes
- Configurar File Storage con metadata por tenant

**4.1.2 Configuración de Seguridad**
- Implementar RBAC con roles base (Operador, Analista, Supervisor, Admin)
- Configurar variables de entorno seguras
- Establecer secretos para APIs (Gemini, OpenAI)
- Implementar queries con filtrado automático por orgId
- Configurar HTTPS y políticas de seguridad

**4.1.3 Observabilidad Básica**
- Integrar logging estructurado
- Configurar métricas básicas (latencia, errores)
- Establecer audit_log para acciones críticas
- Configurar alertas para errores críticos

**4.1.4 Configuración Inicial de VoltAgent**
- Instalar @voltagent/core y dependencias
- Configurar VoltOps con claves públicas/secretas
- Establecer agente básico de prueba
- Verificar integración con Convex mutations

**Criterios de Aceptación:**
- Schema Convex desplegado y funcional
- Autenticación básica operativa con al menos un proveedor
- Queries filtran correctamente por orgId
- File Storage acepta uploads con metadata
- Logs y métricas visibles en dashboard
- Agente VoltAgent básico responde correctamente

**Riesgos y Mitigaciones:**
- Riesgo: Configuración incorrecta de índices → Mitigación: Testing de queries con datasets realistas
- Riesgo: Exposición de secretos → Mitigación: Validar variables de entorno en CI/CD
- Riesgo: Problemas de latencia en Convex → Mitigación: Establecer benchmarks tempranos

---

### 4.2 Fase 1: MVP Asistente + Evidencia + Landing (Semanas 3-7)

**Objetivo:** Implementar funcionalidad core de carga, análisis y gestión de evidencia con asistente de IA, además de landing page y estructura base del backoffice.

**Entregables:**

**4.2.1 Landing Page Moderna**
- Diseño responsivo con Ionic React
- Sección Hero con CTA prominente
- Grid de características principales con iconos
- Sección "Cómo Funciona" con proceso visual
- Casos de uso con imágenes representativas
- Tabla de planes y precios (Free, Professional, Enterprise)
- Formularios de registro y login integrados con Convex Auth
- Footer con links legales y contacto
- Optimización SEO (meta tags, structured data)
- Animaciones suaves con Framer Motion
- Performance: lazy loading, code splitting

**4.2.2 Estructura Base del Backoffice**
- Componente `<BackofficeLayout>` con Sidebar + Topbar + ContentArea
- Sidebar adaptativo con colapso/expansión
- Menú de navegación con iconos y labels
- Topbar con breadcrumbs, notificaciones, user menu
- Diseño responsivo (desktop/tablet/mobile)
- Sistema de rutas protegidas por autenticación
- `<RoleGuard>` HOC para control de acceso por rol
- Tema claro/oscuro configurable

**4.2.3 Vista Dashboard Inicial**
- Grid de StatCards con métricas básicas:
  * Total de reportes
  * Reportes del mes
  * Evidencia analizada
  * Tasa de uso de IA
- Gráfico de tendencia de reportes (últimos 30 días)
- Lista de reportes recientes (5-10 más recientes)
- Componentes reutilizables: `<StatCard>`, `<TrendChart>`, `<RecentList>`

**4.2.4 Uploader Unificado**
- Componente drag-and-drop con soporte multiarchivo
- Vista previa de imágenes antes de upload
- Validación de tipo (image/jpeg, image/png, video/mp4)
- Validación de tamaño (máximo 10MB por archivo)
- Indicadores de estado (pendiente, validando, subiendo, completado, error)
- Barra de progreso para uploads

**4.2.5 Preprocesamiento en Cliente**
- Redimensionamiento automático a máximo 1024px (lado mayor)
- Conversión a JPEG con calidad 0.8
- Eliminación de metadatos EXIF sensibles
- Cálculo de hash SHA-256 para caché
- Validación de integridad pre-upload

**4.2.6 Sistema de Caché Local**
- Implementación de IndexedDB para resultados de análisis
- Estructura: clave = hash SHA-256, valor = resultados + timestamp
- Política de expiración (7 días por defecto)
- Gestión de cuotas de almacenamiento
- Limpieza automática de caché antigua

**4.2.7 Integración con Gemini Vision API**
- Mutation en Convex para orquestar llamada a Gemini
- Llamada única en modo "auto" por imagen
- Configuración: maxOutputTokens=512, temperature=0.2
- Prompt estructurado para extraer:
  * General: locationDetails, timeIndicator, objectsOfInterest
  * Facial: peopleCount, gender, estimatedAge, distinctiveFeatures
  * Vehicular: licensePlate, color, type, make, model
- Manejo de errores y retry con backoff exponencial

**4.2.8 Agente de Análisis Inteligente (VoltAgent)**
- Agente principal que coordina análisis de evidencia
- Sub-agente clasificador: determina tipo de contenido predominante
- Sub-agente facial: especializado cuando se detectan personas
- Sub-agente vehicular: especializado cuando se detectan vehículos
- Workflow condicional basado en clasificación inicial
- Memoria de patrones de confianza por tipo de escena

**4.2.9 Extracción y Almacenamiento de Facial Records**
- Procesamiento de resultados de análisis facial
- Inserción en tabla `facial_records` con campos:
  * orgId, reportId, evidenceId (referencias)
  * gender, ageRange (p.ej., "25-35"), features (array de strings)
  * confidence (promedio de confianza de detecciones)
  * createdAt
- Índices para búsqueda eficiente por fecha y reporte
- Normalización de género y rangos de edad
- Asociación automática con evidencia fuente

**4.2.10 Extracción y Almacenamiento de LPR Records**
- Procesamiento de resultados de análisis vehicular
- Inserción en tabla `lpr_records` con campos:
  * orgId, reportId, evidenceId
  * plate (normalizada: mayúsculas, sin espacios)
  * color, vehicleType, make, model
  * confidence
  * createdAt
- Índice especial por placa para búsquedas rápidas
- Validación de formato de placa según país (Colombia por defecto)
- Detección de placas recurrentes

**4.2.11 Panel de Sugerencias con Confianza**
- Visualización de resultados agrupados por sección (General, Facial, Vehicular)
- Indicador visual de nivel de confianza por campo (Alto >80%, Medio 50-80%, Bajo <50%)
- Acciones por sugerencia: Aceptar, Editar, Descartar
- Distinción visual entre datos "IA (XX%)" vs "Manual"
- Tooltips explicativos sobre procedencia de datos

**4.2.12 Auto-llenado de Campos Estructurados**
- Mapeo de sugerencias aceptadas a formulario de reporte
- Campos por sección:
  * General: Ubicación, Hora estimada, Objetos de interés
  * Facial: Conteo de personas, Género, Edad estimada, Rasgos distintivos
  * Vehículo: Placa, Color, Tipo, Marca, Modelo
- Preservación de ediciones manuales del usuario
- Indicador de procedencia junto a cada campo

**4.2.13 Generación de Borrador de Narrativa**
- Generación automática de narrativa inicial basada en datos confirmados
- Estructura coherente con introducción, desarrollo y cierre
- Inclusión de referencias a evidencia adjunta
- Campos editables para refinamiento manual
- Guardado automático de borradores

**4.2.14 Gestión Básica de Reportes**
- CRUD completo de reportes con aislamiento por orgId
- Estados: Borrador, En revisión, Aprobado, Archivado
- Lista con filtros básicos (estado, rango de fechas)
- Asociación de evidencia múltiple por reporte
- Exportación a PDF básica

**Criterios de Aceptación:**
- Landing page responsiva y atractiva con velocidad de carga <2s
- Formularios de registro/login funcionales con Convex Auth
- Backoffice con sidebar adaptativo funcionando en desktop/tablet/mobile
- Dashboard muestra métricas básicas correctamente
- Menú de navegación adaptado por rol (RoleGuard funcional)
- Uploader procesa hasta 10 imágenes simultáneas sin errores
- Preprocesamiento reduce tamaño promedio en >60%
- Caché local evita re-análisis con hit-rate >30% en testing
- Análisis retorna resultados en p95 <4s
- Facial records y LPR records se almacenan correctamente con normalización
- Panel muestra confianza correctamente calibrada
- Auto-llenado preserva ediciones manuales
- Borrador generado es coherente y completo
- Reportes se guardan correctamente con evidencia asociada

**Riesgos y Mitigaciones:**
- Riesgo: Latencia alta en Gemini API → Mitigación: Implementar timeout y feedback visual
- Riesgo: Errores de preprocesamiento en cliente → Mitigación: Testing extensivo en múltiples dispositivos
- Riesgo: Caché local llena almacenamiento → Mitigación: Limpieza automática y alertas al usuario
- Riesgo: Calidad de sugerencias baja → Mitigación: Iteración de prompts y ajuste de umbrales

---

### 4.3 Fase 2: Seguridad, Cumplimiento y Optimización (Semanas 7-9)

**Objetivo:** Fortalecer seguridad, cumplimiento legal y optimizar costos de IA.

**Entregables:**

**4.3.1 RBAC Completo y Refinado**
- Implementación completa de permisos por rol
- Matriz de permisos detallada:
  * Operador: create_draft, upload_evidence, view_own
  * Analista: create_report, edit_report, analyze_evidence, validate_suggestions
  * Supervisor: approve_report, view_all, audit_review
  * Admin: manage_users, manage_settings, configure_ai, full_access
- Validación de permisos en todas las mutations
- UI adaptativa según rol del usuario

**4.3.2 Auditoría Integral**
- Registro completo de acciones críticas:
  * Creación/edición/eliminación de reportes
  * Aprobación/rechazo de reportes
  * Acceso a evidencia sensible (facial)
  * Cambios en configuración de IA
  * Gestión de usuarios y roles
- Campos registrados: userId, orgId, action, entityType, entityId, changes (diff), timestamp, ipAddress
- Queries de auditoría con filtros avanzados
- Exportación de logs de auditoría

**4.3.3 Flujos de Aprobación para Biometría**
- Banner informativo al cargar evidencia con personas
- Checkbox de consentimiento para análisis facial
- Justificación de finalidad legítima (evento de seguridad)
- Registro de consentimientos en audit_log
- Bloqueo de análisis facial sin consentimiento

**4.3.4 Agente de Optimización de Costos**
- Implementación de agente con VoltAgent para gestión de costos
- Caché de resultados en servidor por hash de imagen
- Tabla analysis_cache con campos: imageHash, orgId, provider, results, tokenCount, cost, createdAt
- Política de TTL configurable por tenant (defecto 30 días)
- Router inteligente que decide entre Gemini y OpenAI según:
  * Tipo de análisis requerido
  * Costo por token de cada proveedor
  * Presupuesto restante del tenant
  * Historial de calidad por proveedor
- Dashboard de costos por tenant con métricas:
  * Tokens consumidos (mes actual vs anterior)
  * Costo total en USD
  * Hit-rate de caché
  * Distribución por tipo de análisis

**4.3.5 Parámetros de IA Configurables por Tenant**
- Tabla ai_config con campos: orgId, provider, maxOutputTokens, temperature, confidenceThreshold, budgetLimit
- UI de administración para configurar parámetros
- Validación de presupuesto antes de llamadas a IA
- Alertas cuando se alcanza 80% del presupuesto
- Throttling automático al alcanzar límite

**4.3.6 Validaciones Avanzadas de Datos**
- Validación de placas por formato de país (Colombia, México, etc.)
- Normalización automática de placas (mayúsculas, sin espacios)
- Opciones controladas para "No visible" con razón obligatoria
- Validación de coherencia temporal (fecha/hora del incidente vs evidencia)
- Validación de rangos (edad estimada, conteo de personas)

**4.3.7 Agente de Supervisión y Auditoría**
- Agente de monitoreo continuo con VoltAgent
- Detección de patrones anómalos:
  * Accesos fuera de horario normal
  * Volumen inusual de consultas
  * Intentos de acceso cross-tenant
  * Cambios masivos de configuración
- Generación automática de reportes de auditoría semanales
- Alertas en tiempo real para eventos críticos
- Integración con sistema de notificaciones

**Criterios de Aceptación:**
- RBAC bloquea acciones no autorizadas en 100% de casos de prueba
- Audit_log registra todas las acciones críticas con <1% de pérdida
- Flujo de consentimiento previene análisis facial sin aprobación
- Caché servidor reduce llamadas duplicadas en >50%
- Agente de costos mantiene gasto dentro de presupuesto configurado
- Validaciones rechazan datos inválidos con mensajes claros
- Agente de auditoría detecta >90% de anomalías simuladas

**Riesgos y Mitigaciones:**
- Riesgo: Overhead de auditoría afecta rendimiento → Mitigación: Escritura asíncrona de logs
- Riesgo: Caché servidor invalida datos críticos → Mitigación: Invalidación inteligente por contexto
- Riesgo: Complejidad en router de proveedores → Mitigación: Inicio con estrategia simple, iteración basada en datos
- Riesgo: Falsos positivos en detección de anomalías → Mitigación: Ajuste de umbrales con datos de producción

---

### 4.4 Fase 3: Vistas Avanzadas, RAG y Escalabilidad (Semanas 10-13)

**Objetivo:** Implementar vistas especializadas del backoffice (Búsqueda, Facial Records, LPR Records, AI Sugerencias), capacidades RAG con Convex Vector Search, y mejorar escalabilidad.

**Entregables:**

**4.4.1 Vista de Búsqueda Global**
- SearchBar prominente con autocompletado
- Tres modos de búsqueda:
  * **Texto Completo**: Búsqueda tradicional por keywords en reportes (Convex Full Text Search)
  * **Semántica (RAG)**: Búsqueda por significado usando Convex Vector Search
  * **Campos Específicos**: Búsqueda avanzada por placa, fecha, tipo de incidente
- FilterPanel lateral colapsable con filtros avanzados
- Resultados en DataTable con sorting y paginación
- Highlight de términos de búsqueda en resultados
- Guardado de búsquedas frecuentes
- Exportación de resultados (CSV/JSON)

**4.4.2 Vista de Facial Records**
- **Tabla/Galería de registros faciales** con columnas:
  * Miniatura de imagen (thumbnail)
  * ID / Número de Registro (FR-YYYYMMDD-XXXX)
  * Información Personal (género, edad estimada)
  * Organización (nombre del tenant)
  * Clasificación del Incidente (tipo, severidad con badge de color)
  * Características Biométricas (tags de rasgos distintivos)
  * Estado (badge: active/under_review/archived/flagged)
  * Acciones (ver detalle, editar, archivar, eliminar)
- **Filtros múltiples**:
  * Género (select: male/female/unknown)
  * Rango de edad (slider: 18-25, 26-35, 36-45, 46-60, 60+)
  * Tipo de incidente (multi-select)
  * Severidad (multi-select: low/medium/high/critical)
  * Estado (multi-select)
  * Fecha (date range picker)
  * Nivel de confianza (slider: 0-100%)
  * Banderas (checkboxes: high_priority, recurrent, verified)
- **Búsqueda**:
  * Por número de registro (autocompletado)
  * Por características distintivas (texto libre)
  * Por ubicación
- **Vista detallada modal** con tabs:
  * **Imagen**: Evidencia completa con zoom y lightbox
  * **Información Personal**: Género, edad estimada, altura, complexión
  * **Características Biométricas**: Rasgos faciales, color de cabello, tono de piel, marcas distintivas
  * **Incidente**: Tipo, severidad, categoría, reporte asociado (link)
  * **Confianza**: Nivel de confianza por campo (progress bars)
  * **Metadatos**: Fecha de detección, ubicación, cámara, notas
  * **Auditoría**: Creado por, fecha de creación, verificado por, última modificación
- **Estadísticas agregadas**:
  * Distribución de género (pie chart)
  * Distribución de edad (histogram)
  * Incidentes por tipo (bar chart)
  * Tendencia temporal (line chart: registros por día/semana/mes)
  * Top 10 ubicaciones
- **Importación/Exportación**:
  * Botón "Importar" con soporte CSV/JSON/Excel
  * Preview de registros antes de confirmar importación
  * Validación de schema con mensajes de error claros
  * Botón "Exportar" (registros filtrados o seleccionados)
  * Selección de formato: CSV/JSON/PDF
  * Descarga de template CSV para importación
  * Historial de importaciones con audit_log
- **Acciones masivas**:
  * Selección múltiple con checkboxes
  * Cambiar estado de múltiples registros
  * Eliminar múltiples registros (con confirmación)
  * Exportar selección
- Componente `<FacialRecordCard>` reutilizable
- Componente `<ImportDialog>` para importación
- Componente `<ExportDialog>` para exportación

**4.4.3 Vista de LPR Records**
- **Tabla de placas detectadas** con columnas:
  * Miniatura de evidencia
  * Placa (normalizada + bandera de país)
  * Vehículo (tipo, marca, modelo, color con icono)
  * Propietario (nombre, teléfono - ofuscado si sensible)
  * Razón (tipo con icono, descripción breve)
  * Estado (badge: active/resolved/monitoring/archived/flagged)
  * Organización (nombre del tenant)
  * Fecha de Registro (timestamp con formato local)
  * Acciones (ver detalle, editar, alertar, eliminar)
- **Búsqueda rápida**:
  * Por placa con autocompletado y normalización automática
  * Búsqueda parcial (wildcards)
  * Por propietario (nombre o ID)
- **Filtros múltiples**:
  * Tipo de razón (multi-select: incident/watchlist/authorized/restricted/stolen/investigation)
  * Severidad (multi-select: info/low/medium/high/critical)
  * Color de vehículo (multi-select con color pickers visuales)
  * Tipo de vehículo (multi-select: car/motorcycle/truck/van/bus/other)
  * Marca (autocompletado con top marcas)
  * Modelo (texto libre)
  * Estado (multi-select)
  * Fecha de detección (date range con presets: hoy, últimos 7 días, mes, etc.)
  * País de placa (multi-select)
  * Nivel de confianza (slider: 0-100%)
  * Banderas (checkboxes: recurrent, watchlist, stolen, vip)
  * Número de detecciones (min-max)
- **Vista detallada modal** con tabs:
  * **Evidencia**: Imagen/video completo, zoom, descarga
  * **Placa**: Placa normalizada, original, país, región, confianza OCR
  * **Vehículo**: Tipo, marca, modelo, año, color primario/secundario, imágenes adicionales
  * **Propietario**: Nombre, ID, teléfono, email, dirección (con controles de privacidad), estado de verificación
  * **Razón**: Tipo, descripción, severidad, incidentes relacionados (links), timeline de eventos
  * **Historial**: Timeline de todas las detecciones de esta placa con:
    - Fecha/hora
    - Ubicación
    - Dirección (entry/exit)
    - Cámara
    - Velocidad (si disponible)
    - Link a reporte/evidencia
  * **Ubicación**: Nombre, dirección, coordenadas GPS, mapa interactivo, cámara, dirección del vehículo
  * **Alertas**: Lista de alertas generadas, tipo, mensaje, fecha
  * **Metadatos**: Notas, verificado por, velocidad, dirección
  * **Auditoría**: Creado por, fecha, última actualización, historial de cambios
- **Análisis de recurrencia**:
  * Contador de detecciones de la placa
  * Timeline visual de detecciones (gráfico de línea temporal)
  * Mapa con pins de ubicaciones donde fue vista
  * Patrón de horarios (heatmap: día de semana vs hora)
  * Frecuencia de visitas (diaria/semanal/mensual)
  * Alerta automática si supera umbral (ej: >5 detecciones en 24h)
- **Alertas configurables (Watchlist)**:
  * Agregar placa a watchlist con configuración:
    - Tipo de alerta (email, push, in-app)
    - Destinatarios
    - Condiciones (siempre, solo en ciertos horarios, solo en ciertas ubicaciones)
    - Nivel de prioridad
  * Lista de placas en watchlist
  * Historial de alertas disparadas
- **Estadísticas agregadas**:
  * Top 10 placas más recurrentes (tabla con contador)
  * Distribución por tipo de vehículo (pie chart)
  * Distribución por tipo de razón (bar chart)
  * Tendencia temporal (line chart: detecciones por día/semana/mes)
  * Heatmap de ubicaciones (mapa de calor)
  * Horarios pico de detección (heatmap: hora vs día de semana)
  * Top marcas y modelos detectados
- **Importación/Exportación**:
  * Botón "Importar" con soporte CSV/JSON/Excel
  * Preview de registros antes de confirmar
  * Validación: placas válidas, formatos de fecha, campos obligatorios
  * Deduplicación automática (por placa + fecha)
  * Botón "Exportar" (registros filtrados o seleccionados)
  * Formatos: CSV (con encabezados), JSON (estructura completa), PDF (reporte formateado)
  * Descarga de template CSV para importación
  * Opciones de exportación:
    - Incluir datos del propietario (sí/no - consideración de privacidad)
    - Incluir historial de detecciones
    - Incluir imágenes de evidencia (como URLs o embebidas)
  * Historial de importaciones/exportaciones en audit_log
- **Acciones masivas**:
  * Selección múltiple con checkboxes
  * Cambiar estado de múltiples registros
  * Agregar múltiples placas a watchlist
  * Eliminar múltiples registros (con confirmación y validación de permisos)
  * Exportar selección
  * Generar reporte masivo
- Componente `<LPRRecordCard>` reutilizable
- Componente `<PlateSearchBar>` con normalización y autocompletado
- Componente `<RecurrenceTimeline>` para visualizar historial
- Componente `<WatchlistDialog>` para configurar alertas
- Componente `<ImportDialog>` para importación
- Componente `<ExportDialog>` para exportación

**4.4.4 Vista de AI Sugerencias**
- Tabla de sugerencias históricas con paginación
- Filtros:
  * Estado (aceptada, editada, descartada, pendiente)
  * Campo sugerido (select múltiple)
  * Nivel de confianza (slider)
  * Fecha (date range)
  * Usuario que procesó (autocomplete)
- Columnas:
  * Timestamp
  * Campo
  * Valor sugerido
  * Confianza
  * Estado (badge con color)
  * Valor final (si fue editado)
  * Usuario
- Vista detallada con diff entre sugerido y final
- Métricas de calidad del asistente:
  * Tasa de aceptación por campo (bar chart)
  * Confianza promedio por campo (radar chart)
  * Tendencia de aceptación en el tiempo (line chart)
  * Precisión por tipo de análisis (facial vs vehicular vs general)
- Feedback loop:
  * Marcar sugerencias como incorrectas
  * Comentarios sobre calidad
  * Casos edge para mejora de prompts
- Exportación de métricas
- Dashboard de insights para calibración

**4.4.5 Mejoras en Lista de Reportes**
- Vista de tabla con columnas: ID, Tipo de incidente, Fecha, Responsable, Estado, Evidencia, Secciones
- Iconos indicadores:
  * Evidencia adjunta (ícono de imagen con contador)
  * Sección facial presente (ícono de persona)
  * Sección vehicular presente (ícono de auto)
- Filtros avanzados:
  * Por tipo de incidente (múltiple selección)
  * Por rango de fechas (fecha inicio - fecha fin)
  * Por responsable (autocompletado)
  * Por estado (múltiple selección)
  * Por presencia de secciones (facial, vehicular)
- Ordenamiento por cualquier columna
- Paginación eficiente (cursor-based)
- Exportación masiva a CSV/JSON

**4.4.6 Agente RAG de Asistencia de Redacción con Convex Vector Search**
- **SIMPLIFICACIÓN**: Uso de Convex Vector Search nativo (elimina Pinecone)
- Schema con tabla `report_embeddings`:
  ```
  report_embeddings: defineTable({
    reportId: v.id("reports"),
    orgId: v.id("organizations"),
    embedding: v.array(v.float64()),
    incidentType: v.string(),
    narrative: v.string(), // texto original para contexto
    approved: v.boolean(),
    createdAt: v.number(),
  }).vectorIndex("by_embedding", {
    vectorField: "embedding",
    dimensions: 1536,
    filterFields: ["orgId", "incidentType", "approved"],
  }).index("by_report", ["reportId"])
  ```
- Generación de embeddings:
  * Action de Convex que llama OpenAI text-embedding-3-small
  * Ejecutado al aprobar un reporte (narrativa de calidad)
  * Almacenamiento automático en `report_embeddings`
- Búsqueda semántica:
  * Action que recibe contexto del reporte actual
  * Genera embedding del contexto
  * Ejecuta `ctx.vectorSearch` con filtros: orgId (mismo tenant), incidentType (similar), approved=true
  * Retorna top-k=3 reportes más similares
- Integráción con VoltAgent:
  * Retriever personalizado que envuelve ctx.vectorSearch
  * Agente generador recibe contexto recuperado + datos actuales
  * Workflow: recuperar → generar borrador → usuario refina
- Memoria de conversación para iteración multi-turn
- Feedback loop: narrativas aprobadas automáticamente indexadas

**4.4.7 Agente de Validación y Control de Calidad**
- Agente supervisor que ejecuta suite de validaciones pre-aprobación
- Sub-agentes especializados:
  * Validador de completitud: verifica campos obligatorios
  * Validador de coherencia: compara datos estructurados vs narrativa
  * Validador de formato: verifica formatos de placas, fechas, etc.
  * Validador de evidencia: confirma evidencia relevante adjunta
- Sistema de evals con casos de prueba automatizados
- Guardrails configurables por organización
- Reporte de validación con sugerencias de mejora
- Flujo condicional: pasa directamente o requiere correcciones

**4.4.8 Optimización de Rendimiento**
- CDN para servir miniaturas de evidencia
- Lazy loading de imágenes en listas
- Paginación eficiente con cursors en todas las listas
- Caché de queries frecuentes en cliente (React Query)
- Optimización de índices Convex basada en patrones de uso
- Rate limiting por usuario (100 req/min) y tenant (1000 req/min)

**4.4.9 Accesibilidad e Internacionalización**
- Cumplimiento WCAG 2.1 AA:
  * Contraste de colores suficiente
  * Navegación por teclado completa
  * ARIA labels en componentes interactivos
  * Textos alternativos en imágenes
- Sistema de i18n con react-i18next
- Archivos de traducción para es-CO (español Colombia) como base
- Preparación para expansión a otros idiomas
- Formatos de fecha/hora localizados

**4.4.10 Pruebas Automatizadas**
- Pruebas unitarias (Vitest) para componentes críticos
- Pruebas de integración para flujos principales:
  * Carga y análisis de evidencia
  * Creación y guardado de reporte
  * Aplicación de sugerencias
  * Exportación a PDF
- Pruebas E2E (Playwright) para user journeys completos
- Cobertura objetivo: >80% en lógica de negocio
- CI/CD con ejecución automática de pruebas

**4.4.11 Panel de KPIs y Métricas**
- Dashboard para supervisores y administradores
- Métricas de eficiencia:
  * Tiempo promedio de creación de reporte
  * Número de campos auto-poblados por reporte
  * Porcentaje de sugerencias aceptadas vs editadas
- Métricas de calidad:
  * Tasa de corrección posterior
  * Precisión de extracción (placas, facial)
- Métricas de costo:
  * Tokens promedio por imagen
  * Costo por reporte
  * Hit-rate de caché
- Métricas de SLA:
  * Latencia de análisis (p50, p95, p99)
  * Tasa de errores
- Gráficos de tendencias temporales
- Exportación de métricas a CSV

**Criterios de Aceptación:**
- Vista de Búsqueda: tres modos funcionales, resultados en <1s para queries simples
- Facial Records: filtros y estadísticas funcionan correctamente, exportación exitosa
- LPR Records: búsqueda por placa instantánea (<200ms), detección de recurrencia precisa
- AI Sugerencias: métricas reflejan realidad, feedback loop operativo
- Filtros en lista retornan resultados en <500ms para datasets de 10k reportes
- Agente RAG con Convex genera narrativas coherentes valoradas >4/5 por usuarios
- Vector search con aislamiento por tenant funciona correctamente (0 fugas cross-tenant)
- Agente QA detecta >95% de reportes incompletos en testing
- CDN reduce tiempo de carga de imágenes en >70%
- Accesibilidad pasa auditoría automatizada (Lighthouse >90)
- Pruebas automatizadas cubren >80% de lógica crítica
- Dashboard de KPIs carga en <2s

**Riesgos y Mitigaciones:**
- Riesgo: Complejidad de vistas especializadas retrasa desarrollo → Mitigación: Componentes reutilizables, priorización
- Riesgo: Performance de Convex Vector Search no cumple expectativas → Mitigación: Testing temprano, optimización de índices, fallback a búsqueda tradicional
- Riesgo: Calidad de RAG inconsistente → Mitigación: Curación de conocimiento base, ajuste de retrievers, umbral de aprobación
- Riesgo: Complejidad de validaciones genera fricción → Mitigación: Validaciones graduales, no bloqueantes inicialmente
- Riesgo: Overhead de CDN no justificado → Mitigación: Medición de impacto real, activación condicional

---

### 4.5 Fase 4: Settings, Gestión Multi-Tenant y Beta Piloto (Semanas 14-17)

**Objetivo:** Implementar vistas de configuración adaptadas por rol, gestión completa de tenants para SuperAdmin, validar solución en entorno real y preparar para lanzamiento general.

**Entregables:**

**4.5.1 Vista de Settings - Todos los Usuarios**
- Navegación con tabs/acordeon para subsecciones
- **Mi Perfil**:
  * Formulario de edición: nombre, email, foto de perfil
  * Cambio de contraseña (si auth por email)
  * Configuración de MFA (activar/desactivar, QR code)
  * Preferencias de notificaciones (email, push, in-app)
- **Apariencia**:
  * Selector de tema (claro/oscuro/automático)
  * Tamaño de fuente (pequeño/mediano/grande)
  * Idioma (español por defecto, preparado para más)
- Guardado automático de preferencias

**4.5.2 Vista de Settings - Supervisores**
- **Organización**:
  * Información básica: nombre, logo, dirección, contacto
  * Plan actual y límites (solo lectura)
  * Políticas de retención de datos (días)
  * Políticas de privacidad personalizadas
- **Usuarios y Roles**:
  * Tabla de usuarios del tenant
  * CRUD de usuarios: invitar (email), editar rol, desactivar
  * Vista de permisos por rol
  * Historial de cambios de roles
- **Configuración de IA**:
  * Proveedor preferido (Gemini/OpenAI)
  * Umbrales de confianza por tipo de análisis (sliders)
  * Presupuesto mensual de IA (USD)
  * Alertas de presupuesto (% para notificar)
  * Dashboard de uso actual vs presupuesto

**4.5.3 Vista de Settings - SuperAdmin (Gestión Multi-Tenant)**
- **Tenants (Organizaciones)**:
  * Tabla de todas las organizaciones con:
    - Nombre
    - Plan (Free/Professional/Enterprise)
    - Estado (activo/suspendido/trial)
    - Número de usuarios
    - Uso de IA (mes actual)
    - Fecha de creación
  * Acciones por tenant:
    - Ver detalles completos
    - Editar configuración
    - Suspender/reactivar
    - Ver métricas de uso
    - Acceder como (impersonation para soporte)
  * Crear nueva organización:
    - Formulario: nombre, plan, límites, features habilitados
    - Creación automática de admin inicial
    - Configuración de presupuesto de IA por defecto
  * Editar organización existente:
    - Cambio de plan (upgrade/downgrade)
    - Ajuste de límites: usuarios máx, storage máx, reportes/mes
    - Features flags: habilitar/deshabilitar RAG, facial analysis, LPR, etc.
    - Presupuesto de IA personalizado
    - Configuración de retención forzada
  * Métricas por tenant:
    - Usuarios activos (DAU/MAU)
    - Reportes creados (mes/total)
    - Evidencia almacenada (GB)
    - Costos de IA acumulados
    - Hit-rate de caché
    - Tendencias de uso (gráficos)
- **Usuarios Globales**:
  * Vista de todos los usuarios de todos los tenants
  * Filtros por organización, rol, estado
  * Búsqueda rápida por nombre/email
  * Acciones administrativas: desactivar usuario, cambiar organización, resetear contraseña
- **Métricas Globales de Plataforma**:
  * Dashboard agregado:
    - Total de organizaciones (activas/trial/suspendidas)
    - Total de usuarios activos
    - Reportes generados (hoy/semana/mes)
    - Costos de IA totales (mes actual vs anterior)
    - Storage total utilizado
    - Distribución de planes (pie chart)
    - Tendencia de crecimiento de tenants (line chart)
    - Top 10 tenants por uso de IA
    - Tenants cerca del límite de presupuesto
- **Configuración Global de Plataforma**:
  * Feature flags globales (habilitar/deshabilitar features en beta)
  * Configuración de IA por defecto para nuevos tenants
  * Límites por defecto por plan
  * Mensajes de mantenimiento/anuncios globales
  * Políticas de seguridad globales
- **Auditoría Cross-Tenant**:
  * Vista de audit_log con selector de organización
  * Filtros especiales: eventos cross-tenant, cambios de plan, suspensiones
  * Exportación de auditoría global

**Componentes para SuperAdmin:**
- `<TenantSelector>`: Dropdown para seleccionar tenant en vistas administrativas
- `<TenantCard>`: Tarjeta con información resumida de tenant
- `<TenantMetricsChart>`: Gráficos especializados de métricas por tenant
- `<PlanBadge>`: Badge visual del plan (Free/Pro/Enterprise con colores)
- `<UsageProgressBar>`: Barra de progreso de uso vs límite
- `<ImpersonationBanner>`: Banner prominente cuando admin accede como otro usuario

**4.5.3.1 Vista Consolidada de Facial Records (SuperAdmin)**
- **Propósito**: Lista unificada de TODOS los registros faciales de TODOS los tenants
- **Acceso**: Solo para SuperAdmin
- **Tabla consolidada** con columnas adicionales:
  * Todas las columnas de vista normal de Facial Records
  * **Organización** (columna destacada con badge de plan)
  * Indicador visual de tenant con colorístico
- **Filtros adicionales**:
  * Selección de organización (multi-select con buscador)
  * Plan del tenant (Free/Pro/Enterprise)
  * Estado del tenant (activo/suspendido/trial)
  * Todos los filtros de la vista normal
- **Funcionalidades especiales**:
  * Vista agregada sin romper aislamiento (queries cross-tenant autorizadas)
  * Selector "Todos los tenants" o selección individual
  * Estadísticas globales:
    - Total de registros faciales en la plataforma
    - Distribución por organización (bar chart)
    - Comparativa de uso entre tenants
    - Tendencias globales de detección
  * Exportación consolidada:
    - Incluye columna de organización
    - Filtrable por tenants específicos
    - Formato CSV/JSON con separación por tenant
  * **NO permite edición directa** de registros (solo visualización y análisis)
  * Botón "Ver en contexto de tenant" que abre vista normal filtrada
- **Dashboard de Métricas Consolidadas**:
  * Total de registros faciales por tenant (ranking)
  * Promedio de confianza por tenant
  * Tipos de incidentes más comunes globalmente
  * Tenants con mayor actividad de detección
  * Comparativa temporal (crecimiento de registros por tenant)
- **Query de Convex especial**:
  ```
  // Query consolidada que omite filtro por orgId para SuperAdmin
  export const getAllFacialRecordsForSuperAdmin = query({
    args: { 
      filters: v.optional(v.object({...})),
      selectedOrgIds: v.optional(v.array(v.id("organizations"))),
    },
    handler: async (ctx, args) => {
      // Validar que el usuario es SuperAdmin
      const user = await auth().getUserIdentity();
      if (user.role !== "superadmin") throw new Error("Unauthorized");
      
      // Query sin filtro de orgId o con orgIds específicos
      let query = ctx.db.query("facial_records");
      if (args.selectedOrgIds) {
        // Filtrar por organizaciones seleccionadas
      }
      return await query.collect();
    },
  });
  ```
- **Componentes adicionales**:
  * `<TenantBadge>`: Badge con nombre y plan del tenant
  * `<ConsolidatedStatsPanel>`: Panel de estadísticas cross-tenant
  * `<TenantComparisonChart>`: Gráficos comparativos entre tenants

**4.5.3.2 Vista Consolidada de LPR Records (SuperAdmin)**
- **Propósito**: Lista unificada de TODOS los registros LPR de TODOS los tenants
- **Acceso**: Solo para SuperAdmin
- **Tabla consolidada** con columnas adicionales:
  * Todas las columnas de vista normal de LPR Records
  * **Organización** (columna destacada con badge de plan)
  * Indicador visual de tenant
- **Filtros adicionales**:
  * Selección de organización (multi-select con buscador)
  * Plan del tenant (Free/Pro/Enterprise)
  * Estado del tenant (activo/suspendido/trial)
  * Todos los filtros de la vista normal
- **Funcionalidades especiales**:
  * Búsqueda de placa **cross-tenant** (encontrar placa en cualquier organización)
  * **Análisis de placas compartidas entre tenants**:
    - Detectar placas vistas en múltiples organizaciones
    - Timeline consolidado de detecciones cross-tenant
    - Alerta de placa sospechosa vista en múltiples ubicaciones/tenants
  * Vista "Placa Global":
    - Historial completo de una placa a través de todos los tenants
    - Mapa de ubicaciones global
    - Timeline unificado
  * Estadísticas globales:
    - Total de placas únicas detectadas en la plataforma
    - Placas recurrentes cross-tenant (top 20)
    - Distribución de detecciones por organización
    - Comparativa de uso de LPR entre tenants
  * Exportación consolidada:
    - Incluye columna de organización
    - Opción de agrupar por placa (consolidar detecciones)
    - Formato CSV/JSON con información de tenant
  * **NO permite edición directa** de registros (solo visualización)
  * Botón "Ver en contexto de tenant" para vista filtrada
- **Dashboard de Métricas Consolidadas**:
  * Total de registros LPR por tenant (ranking)
  * Placas más recurrentes globalmente
  * Distribución de tipos de vehículos por tenant
  * Tenants con mayor actividad de LPR
  * Placas en watchlist global (agregadas de todos los tenants)
  * Alertas disparadas por tenant
- **Funcionalidad de Inteligencia Cross-Tenant** (opcional, con consideraciones de privacidad):
  * **Detección de patrones sospechosos**:
    - Placa vista en múltiples tenants en corto periodo
    - Vehículo con cambios de placa sospechosos
    - Patrones de movimiento inusuales
  * **Base de datos compartida opcional**:
    - Tenants pueden optar por compartir placas en watchlist
    - Sistema de reputación de placas (con anónimo de tenant)
    - Notificaciones automáticas si placa reportada por un tenant es vista en otro
  * **Consideraciones de privacidad**:
    - Datos del propietario NO se comparten entre tenants
    - Solo información de placa y vehículo
    - Opt-in por tenant para compartir información
    - Auditoría estricta de accesos cross-tenant
- **Query de Convex especial**:
  ```
  // Query consolidada para SuperAdmin
  export const getAllLPRRecordsForSuperAdmin = query({
    args: { 
      filters: v.optional(v.object({...})),
      selectedOrgIds: v.optional(v.array(v.id("organizations"))),
      plate: v.optional(v.string()), // Búsqueda cross-tenant
    },
    handler: async (ctx, args) => {
      // Validar SuperAdmin
      const user = await auth().getUserIdentity();
      if (user.role !== "superadmin") throw new Error("Unauthorized");
      
      // Query sin filtro de orgId o con orgIds específicos
      let query = ctx.db.query("lpr_records");
      
      if (args.plate) {
        // Búsqueda por placa en todos los tenants
        query = query.withIndex("by_plate_global", (q) => 
          q.eq("plate", args.plate.toUpperCase())
        );
      } else if (args.selectedOrgIds) {
        // Filtrar por tenants seleccionados
      }
      
      return await query.collect();
    },
  });
  
  // Acción para análisis de placas cross-tenant
  export const analyzePlateAcrossTenants = action({
    args: { plate: v.string() },
    handler: async (ctx, args) => {
      // Validar SuperAdmin
      // Buscar placa en todos los tenants
      // Generar timeline consolidado
      // Detectar patrones sospechosos
      // Retornar análisis completo
    },
  });
  ```
- **Componentes adicionales**:
  * `<CrossTenantPlateAnalysis>`: Análisis detallado de placa cross-tenant
  * `<GlobalPlateMap>`: Mapa con ubicaciones de detección en todos los tenants
  * `<TenantComparisonLPR>`: Comparativa de uso de LPR entre tenants
  * `<SharedWatchlistManager>`: Gestión de watchlist compartida (opcional)

**Seguridad y Auditoría para Vistas Consolidadas:**
- Registro obligatorio en `audit_log` de:
  * Cada acceso a vistas consolidadas
  * Búsquedas cross-tenant (especialmente por placa)
  * Exportaciones consolidadas
  * Cualquier acción que acceda datos de múltiples tenants
- Campos de auditoría:
  * `action`: "superadmin_view_consolidated_facial" / "superadmin_view_consolidated_lpr"
  * `userId`: ID del SuperAdmin
  * `metadata`: { selectedOrgIds, searchQuery, exportFormat, recordCount }
  * `timestamp`: Marca temporal
- Validación estricta de rol antes de cada query consolidada
- Rate limiting especial para queries consolidadas (más restrictivo)
- Alertas automáticas para SuperAdmin ante accesos sospechosos

**4.5.4 Piloto en Centros Comerciales**
- Selección de 1-2 centros comerciales como beta testers
- Onboarding de usuarios (2-3 operadores, 1-2 analistas, 1 supervisor por centro)
- Creación de organizaciones y asignación de roles
- Configuración inicial de parámetros de IA
- Carga de evidencia y reportes reales (mínimo 50 reportes por centro)

**4.5.5 Recolección de Feedback**
- Encuestas semanales a usuarios beta
- Sesiones de observación de uso (user testing)
- Recolección de métricas de uso real
- Identificación de pain points y fricción
- Análisis de calidad de sugerencias de IA

**4.5.6 Ajustes Basados en Feedback**
- Refinamiento de prompts según precisión observada
- Ajuste de umbrales de confianza por tipo de análisis
- Mejoras de UX en flujos con mayor fricción
- Corrección de bugs reportados
- Optimización de validaciones según patrones reales

**4.5.7 Optimización de Agentes VoltAgent**
- Ajuste fino de workflows basado en patrones de uso
- Refinamiento de memoria de agentes con datos reales
- Optimización de retriever RAG según feedback
- Calibración de guardrails del agente QA
- Ajuste de thresholds del agente de auditoría

**4.5.8 Endurecimiento de Seguridad**
- Auditoría de seguridad completa (interna o externa)
- Penetration testing básico
- Revisión de configuraciones de producción
- Verificación de cumplimiento Ley 1581
- Documentación de políticas de privacidad y términos de uso
- Plan de respuesta a incidentes

**4.5.9 Preparación para Escala**
- Load testing con 100+ usuarios concurrentes
- Optimización de queries lentas identificadas
- Configuración de rate limiting definitivo
- Establecimiento de alertas de producción
- Plan de escalamiento de infraestructura
- Configuración de backups automáticos

**4.5.10 Documentación Completa**
- Manual de usuario por rol
- Guías de administración (gestión de usuarios, configuración IA, análisis de costos)
- Documentación técnica de arquitectura
- Runbooks para operaciones comunes
- Documentación de APIs internas
- Guías de troubleshooting

**4.5.11 Capacitación y Soporte**
- Sesiones de capacitación para nuevos usuarios
- Videos tutoriales para funcionalidades principales
- Base de conocimiento (FAQ)
- Canal de soporte (email, chat)
- SLA de respuesta definido

**4.5.12 Lanzamiento General (GA)**
- Migración de datos de piloto a producción definitiva
- Activación de monitoreo completo
- Comunicación de lanzamiento
- Onboarding de centros comerciales adicionales
- Revisión post-lanzamiento (semana 1, mes 1)

**Criterios de Aceptación:**
- Settings funcional para todos los roles con vistas adaptadas
- SuperAdmin puede crear, editar, suspender tenants exitosamente
- Gestión de usuarios por tenant operativa (invitar, cambiar rol, desactivar)
- Configuración de IA por tenant se aplica correctamente en análisis
- Métricas globales reflejan datos reales con <5 min de latencia
- Impersonation funciona con banner visible y audit_log registrado
- **Facial Records consolidada muestra registros de todos los tenants para SuperAdmin**
- **LPR Records consolidada permite búsqueda cross-tenant de placas**
- **Importación de Facial Records valida schema y previene duplicados**
- **Importación de LPR Records normaliza placas y detecta recurrencia**
- **Exportación en CSV/JSON/PDF funciona correctamente con datos completos**
- **Templates de importación descargables y documentados**
- **Auditoría registra todas las importaciones/exportaciones y accesos consolidados**
- **Análisis cross-tenant de placas funciona y detecta patrones sospechosos**
- Piloto completa mínimo 50 reportes reales por centro
- Satisfacción de usuarios beta >4/5
- Bugs críticos identificados resueltos al 100%
- Load testing soporta 100+ usuarios sin degradación
- Auditoría de seguridad aprobada sin hallazgos críticos
- Documentación completa y revisada
- Equipo de soporte entrenado y operativo

**Riesgos y Mitigaciones:**
- Riesgo: Adopción baja en piloto → Mitigación: Incentivos, acompañamiento cercano
- Riesgo: Bugs críticos en producción → Mitigación: Testing exhaustivo, rollback plan
- Riesgo: Resistencia al cambio de usuarios → Mitigación: Capacitación efectiva, demostración de valor
- Riesgo: Costos de producción exceden proyecciones → Mitigación: Monitoreo estricto, optimizaciones agresivas

---

## 5. Estrategia de Optimización de Costos de IA

### 5.1 Optimizaciones Implementadas

**5.1.1 Llamada Única "Auto" por Imagen**
- Eliminación de fan-out de 3 contextos a 1 solo
- Reducción de tokens de entrada en ~66%
- Prompt estructurado para extracción multimodal

**5.1.2 Preprocesamiento en Cliente**
- Downscaling a máximo 1024px reduce tokens de imagen
- JPEG calidad 0.8 reduce tamaño sin pérdida perceptual significativa
- Eliminación de EXIF reduce payload
- Reducción estimada de costos: 30-40%

**5.1.3 Caché Multinivel**
- Caché local (IndexedDB): evita re-upload y re-análisis
- Caché servidor (analysis_cache): evita llamadas duplicadas cross-usuarios
- Invalidación inteligente por TTL configurable
- Hit-rate objetivo: >30% en producción

**5.1.4 Limitación de Tokens de Salida**
- maxOutputTokens=512 para análisis estándar
- Previene respuestas verbosas innecesarias
- Reducción estimada: 20-30% de tokens de salida

**5.1.5 Agente de Routing Inteligente**
- Selección dinámica entre Gemini y OpenAI según:
  * Tipo de análisis (facial vs vehicular vs general)
  * Precio por token de cada proveedor
  * Historial de calidad por proveedor/tipo
- Monitoreo continuo de costos por tenant
- Throttling automático cerca de límites

### 5.2 Métricas de Costo Objetivo

| Métrica | Baseline (sin optimización) | Objetivo Optimizado | Reducción |
|---------|----------------------------|---------------------|------------|
| Tokens por imagen | ~3000 | <1000 | -66% |
| Costo por imagen | $0.015 | <$0.006 | -60% |
| Costo por reporte (promedio 3 imágenes) | $0.045 | <$0.018 | -60% |
| Hit-rate caché | 0% | >30% | +30pp |

### 5.3 Monitoreo de Costos

**Dashboard de Costos por Tenant:**
- Gasto acumulado (diario, semanal, mensual)
- Comparativa vs presupuesto configurado
- Distribución por tipo de análisis
- Tokens consumidos vs promedio del tenant
- Alertas automáticas al 80% y 100% del presupuesto

**Métricas de Eficiencia:**
- Porcentaje servido desde caché
- Tokens promedio por tipo de análisis
- Costo por reporte finalizado
- ROI de optimizaciones (ahorro vs inversión en caché)

---

## 6. Seguridad y Cumplimiento Legal

### 6.1 Cumplimiento Ley 1581 (Colombia)

**Principios Aplicados:**

**6.1.1 Finalidad Legítima**
- Tratamiento de datos personales y sensibles (biometría) justificado por finalidad de seguridad ciudadana
- Respuesta y análisis de eventos de seguridad en centros comerciales
- Documentación clara de finalidad en políticas de privacidad

**6.1.2 Consentimiento Informado**
- Banner informativo al cargar evidencia con personas
- Descripción clara del tratamiento de datos biométricos
- Checkbox de consentimiento explícito
- Registro de consentimientos en audit_log con timestamp
- Opción de procesar sin análisis facial si no hay consentimiento

**6.1.3 Minimización de Datos**
- Eliminación de EXIF con datos de ubicación GPS
- Almacenamiento solo de datos necesarios para finalidad
- No se almacenan vectores biométricos, solo descriptores textuales
- Anonimización de identificadores cuando es posible

**6.1.4 Seguridad de Datos**
- Cifrado en tránsito (HTTPS/TLS 1.3)
- Cifrado en reposo de base de datos y storage
- Acceso mediante URLs firmadas temporales (expiración <1 hora)
- Segregación estricta por tenant
- Auditoría de todos los accesos a datos sensibles

**6.1.5 Derechos de los Titulares**
- Derecho de acceso: consulta de datos personales procesados
- Derecho de rectificación: corrección de datos inexactos
- Derecho de supresión: eliminación de datos cuando aplique
- Derecho de oposición: opt-out de ciertos tratamientos
- Procedimiento documentado para ejercer derechos

**6.1.6 Retención y Eliminación**
- Políticas de retención configurables por tenant (defecto: 180 días)
- Eliminación automática de evidencia cumplido el plazo
- Eliminación segura (no solo borrado lógico)
- Certificado de eliminación para auditorías
- Excepciones por requerimientos legales documentadas

### 6.2 Arquitectura de Seguridad Multi-Tenant

**6.2.1 Aislamiento de Datos**
- Todas las queries filtran por orgId automáticamente
- Validación de pertenencia en mutations
- Storage con metadata de orgId verificada en acceso
- Índices optimizados para queries por tenant
- Testing de aislamiento en suite de seguridad

**6.2.2 Control de Acceso (RBAC)**
- Roles jerárquicos: Operador < Analista < Supervisor < Admin
- Permisos granulares por acción
- Validación de permisos en backend (no solo UI)
- Registro de intentos de acceso no autorizado
- Revisión periódica de roles asignados

**6.2.3 Autenticación Robusta**
- Convex Auth con múltiples proveedores
- MFA obligatorio para roles Supervisor y Admin
- Políticas de contraseñas fuertes
- Expiración y renovación de tokens
- Bloqueo temporal tras intentos fallidos

**6.2.4 Auditoría Completa**
- Registro de acciones críticas con contexto completo
- Inmutabilidad de registros de auditoría
- Retención extendida de logs (mínimo 1 año)
- Exportación periódica para archivo externo
- Alertas de patrones sospechosos

### 6.3 Plan de Respuesta a Incidentes

**Detección:**
- Monitoreo automatizado de anomalías
- Alertas en tiempo real para eventos críticos
- Revisión manual periódica de logs

**Contención:**
- Procedimiento de bloqueo de usuario comprometido
- Invalidación inmediata de tokens
- Aislamiento de tenant afectado si es necesario

**Investigación:**
- Análisis de logs de auditoría
- Determinación de alcance del incidente
- Documentación de hallazgos

**Remediación:**
- Corrección de vulnerabilidad identificada
- Restauración de datos si hay corrupción
- Notificación a afectados según regulación

**Mejora:**
- Post-mortem documentado
- Actualización de procedimientos
- Implementación de controles adicionales

---

## 7. Gestión de Riesgos del Proyecto

### 7.1 Riesgos Técnicos

| Riesgo | Probabilidad | Impacto | Mitigación | Contingencia |
|--------|--------------|---------|------------|---------------|
| Latencia alta de Gemini API | Media | Alto | Caché agresivo, timeout adecuado, feedback visual | Cambio a OpenAI Vision, análisis asíncrono |
| Bugs en VoltAgent (framework nuevo) | Media | Medio | Testing exhaustivo, monitoreo VoltOps | Rollback a lógica directa sin agentes |
| Problemas de escalabilidad Convex | Baja | Alto | Load testing temprano, optimización de queries | Migración a infraestructura custom |
| Calidad inconsistente de análisis IA | Alta | Alto | Iteración de prompts, validación humana | Ajuste de umbrales, análisis manual para casos críticos |
| Complejidad de multi-tenancy | Media | Alto | Diseño cuidadoso, testing de aislamiento | Simplificación de modelo si es necesario |

### 7.2 Riesgos de Adopción

| Riesgo | Probabilidad | Impacto | Mitigación | Contingencia |
|--------|--------------|---------|------------|---------------|
| Resistencia al cambio de usuarios | Alta | Alto | Capacitación efectiva, demostración de valor, acompañamiento | Adopción gradual, incentivos |
| Curva de aprendizaje pronunciada | Media | Medio | UI intuitiva, onboarding guiado, soporte proactivo | Videos tutoriales, asistencia dedicada |
| Expectativas no realistas sobre IA | Alta | Medio | Comunicación clara de capacidades, transparencia de confianza | Educación continua, ajuste de expectativas |

### 7.3 Riesgos de Cumplimiento

| Riesgo | Probabilidad | Impacto | Mitigación | Contingencia |
|--------|--------------|---------|------------|---------------|
| Incumplimiento Ley 1581 | Baja | Crítico | Asesoría legal, flujos de consentimiento, auditorías | Corrección inmediata, notificación proactiva |
| Vulnerabilidad de seguridad | Media | Crítico | Auditorías de seguridad, penetration testing, actualizaciones | Plan de respuesta a incidentes, parches urgentes |
| Filtración de datos entre tenants | Baja | Crítico | Testing riguroso de aislamiento, code reviews | Notificación, investigación, compensación |

### 7.4 Riesgos de Costo

| Riesgo | Probabilidad | Impacto | Mitigación | Contingencia |
|--------|--------------|---------|------------|---------------|
| Costos de IA exceden proyecciones | Media | Alto | Optimizaciones agresivas, monitoreo estricto, límites por tenant | Throttling, análisis selectivo, cambio de proveedor |
| Costos de vector DB para RAG | Media | Medio | Evaluación de alternativas self-hosted, indexación selectiva | Desactivación temporal de RAG, búsqueda tradicional |
| Overhead de VoltOps/observabilidad | Baja | Bajo | Plan gratuito o self-hosted si es posible | Observabilidad básica custom |

---

## 8. Definición de Éxito y KPIs

### 8.1 Métricas de Eficiencia

**Tiempo de Creación de Reporte:**
- Baseline: 30-45 minutos (proceso manual completo)
- Objetivo: 10-15 minutos (reducción del 60-70%)
- Medición: Timestamp de inicio (primer upload) vs guardado final

**Campos Auto-Poblados:**
- Objetivo: Promedio de 8-12 campos por reporte
- Distribución: >70% aceptados sin edición, <30% editados

**Tasa de Uso de Sugerencias:**
- Objetivo: >70% de reportes utilizan al menos una sugerencia de IA
- Métrica de valor: usuarios encuentran utilidad en el asistente

### 8.2 Métricas de Calidad

**Tasa de Corrección:**
- Objetivo: <30% de campos auto-poblados requieren corrección posterior
- Tendencia: decreciente conforme mejoran prompts y modelos

**Precisión de Extracción:**
- Placas (casos claros): >85% de precisión
- Rasgos faciales (descriptivos): valoración >4/5 por analistas
- Contexto general: >80% de relevancia

**Satisfacción de Usuario:**
- Encuestas mensuales: >4/5 de satisfacción general
- Net Promoter Score (NPS): >40

### 8.3 Métricas de Costo

**Tokens por Imagen:**
- Baseline: ~3000 tokens
- Objetivo: <1000 tokens (reducción del 66%)

**Costo por Reporte:**
- Baseline: $0.045 (3 imágenes x $0.015)
- Objetivo: <$0.018 (reducción del 60%)

**Hit-Rate de Caché:**
- Objetivo: >30% de análisis servidos desde caché
- Indicador de eficiencia de reutilización

### 8.4 Métricas de SLA

**Latencia de Análisis:**
- p50: <2 segundos
- p95: <4 segundos
- p99: <6 segundos

**Tasa de Errores:**
- Análisis de IA: <2% de fallos
- API general: <0.5% de errores 5xx

**Disponibilidad:**
- Uptime: >99.5% (máximo 3.6 horas de downtime mensual)

### 8.5 Métricas de Adopción

**Usuarios Activos:**
- DAU (Daily Active Users): crecimiento sostenido
- MAU (Monthly Active Users): >80% de usuarios registrados

**Reportes Generados:**
- Objetivo: >100 reportes/mes por centro comercial piloto
- Crecimiento: +20% mensual post-GA

**Retención:**
- Retención semana 1: >90%
- Retención mes 1: >70%
- Retención mes 3: >60%

---

## 9. Dependencias y Precondiciones

### 9.1 Dependencias Técnicas

**Infraestructura:**
- Cuenta Convex con plan adecuado (Pro o superior para producción)
- API keys de Gemini Vision (Google AI Studio o Vertex AI)
- API keys de OpenAI (para embeddings text-embedding-3-small y router opcional)
- Cuenta VoltOps para observabilidad de agentes (opcional, puede ser self-hosted)
- **NO SE REQUIERE**: Pinecone u otro servicio de vector DB externo (Convex Vector Search nativo)

**Herramientas de Desarrollo:**
- Node.js 18+ y npm/yarn
- TypeScript 5+
- Ionic CLI y dependencias de React
- Git y GitHub para control de versiones
- Entorno de CI/CD (GitHub Actions o similar)

### 9.2 Dependencias de Equipo

**Roles Necesarios:**
- Desarrollador Full-Stack (Ionic React + Convex): 1-2 personas
- Especialista en IA/ML (prompts, integración, agentes): 1 persona
- Diseñador UX/UI: 0.5-1 persona (especialmente Fases 1 y 3)
- QA/Tester: 0.5-1 persona (intensivo en Fases 3 y 4)
- DevOps/SRE: 0.25-0.5 persona (configuración, despliegue, monitoreo)
- Product Owner/Manager: 1 persona (tiempo parcial)

### 9.3 Precondiciones de Negocio

**Acuerdos Legales:**
- Políticas de privacidad y términos de uso redactados y revisados legalmente
- Acuerdos de procesamiento de datos con centros comerciales piloto
- Consentimientos informados diseñados conforme a Ley 1581

**Recursos Financieros:**
- Presupuesto para licencias de servicios cloud (Convex, APIs de IA)
- Presupuesto para herramientas de desarrollo y monitoreo
- Presupuesto para posible asesoría legal y auditorías de seguridad

**Compromiso de Usuarios:**
- Centros comerciales piloto identificados y comprometidos
- Usuarios beta dispuestos a participar y dar feedback
- Tiempo asignado para capacitaciones y onboarding

---

## 10. Estrategia de Despliegue y Rollout

### 10.1 Ambientes

**Desarrollo:**
- Convex proyecto dev con datos sintéticos
- API keys de prueba (quotas limitadas)
- Deployment automático desde rama `develop`

**Staging:**
- Convex proyecto staging
- Réplica de configuración de producción
- Datos anonimizados de producción o sintéticos realistas
- Testing manual y automatizado pre-release

**Producción:**
- Convex proyecto production con configuración hardened
- API keys de producción con quotas adecuadas
- Monitoreo completo y alertas activas
- Deployment desde rama `main` solo tras aprobación

### 10.2 Estrategia de Rollout

**Fase Beta (Semanas 13-14):**
- Deployment a producción con acceso restringido
- Onboarding de 1-2 centros comerciales piloto
- Monitoreo intensivo y soporte dedicado
- Iteraciones rápidas basadas en feedback

**Fase Early Access (Semanas 15-16):**
- Apertura a 3-5 centros comerciales adicionales
- Validación de escalabilidad con carga real
- Refinamiento de documentación y capacitación

**Fase General Availability (GA - Post Semana 16):**
- Apertura a todos los centros comerciales interesados
- Onboarding gradual para controlar carga
- Marketing y comunicación de lanzamiento
- Soporte escalado según demanda

### 10.3 Criterios de Go/No-Go

**Para pasar de Beta a Early Access:**
- [ ] Satisfacción de usuarios beta >4/5
- [ ] Bugs críticos: 0, bugs mayores: <3
- [ ] Métricas de rendimiento dentro de objetivos (p95 <4s)
- [ ] Costos de IA dentro de proyecciones (+/- 20%)
- [ ] Auditoría de seguridad básica pasada

**Para pasar a GA:**
- [ ] Satisfacción de usuarios Early Access >4/5
- [ ] Bugs críticos: 0, bugs mayores: <2
- [ ] Load testing de 100+ usuarios concurrentes exitoso
- [ ] Documentación completa y revisada
- [ ] Equipo de soporte entrenado y disponible
- [ ] Cumplimiento legal verificado (Ley 1581)

### 10.4 Plan de Rollback

**Triggers de Rollback:**
- Bugs críticos que afectan funcionalidad core
- Vulnerabilidad de seguridad identificada
- Degradación severa de rendimiento (p95 >10s)
- Filtración de datos entre tenants

**Procedimiento:**
1. Decisión de rollback por Product Owner o Tech Lead
2. Comunicación inmediata a usuarios afectados
3. Deployment de versión anterior estable
4. Investigación de causa raíz
5. Corrección en ambiente de desarrollo
6. Re-deployment tras validación exhaustiva

---

## 11. Mantenimiento y Evolución Post-GA

### 11.1 Actividades de Mantenimiento

**Semanal:**
- Revisión de métricas de uso y rendimiento
- Monitoreo de costos de IA vs presupuesto
- Revisión de logs de errores y excepciones
- Respuesta a tickets de soporte

**Mensual:**
- Análisis de KPIs vs objetivos
- Revisión de feedback de usuarios
- Actualización de dependencias (parches de seguridad)
- Optimización de queries lentas identificadas
- Revisión de auditoría y cumplimiento

**Trimestral:**
- Evaluación de nuevas capacidades de IA (modelos, proveedores)
- Roadmap de mejoras basado en feedback
- Auditoría de seguridad
- Revisión de roles y accesos de usuarios
- Análisis de costo-beneficio de optimizaciones

### 11.2 Evoluciones Futuras Potenciales

**Corto Plazo (3-6 meses):**
- Soporte para video (análisis de frames clave)
- Análisis de audio (reconocimiento de voz, transcripción)
- Integración con sistemas CCTV existentes
- App móvil nativa (iOS/Android) optimizada

**Medio Plazo (6-12 meses):**
- Búsqueda semántica de reportes históricos
- Dashboard de analítica avanzada para supervisores
- Detección de patrones y tendencias (hotspots, horarios)
- Integración con autoridades (exportación directa)
- Multi-idioma completo (inglés, portugués)

**Largo Plazo (12+ meses):**
- Reconocimiento facial para identificación (con controles estrictos)
- Análisis predictivo de riesgos
- Integración con IoT (sensores, beacons)
- Plataforma abierta para terceros (API pública)
- Expansión a otros verticales (urbanismo, transporte)

### 11.3 Estrategia de Feedback Continuo

**Canales:**
- Botón de feedback in-app en cada pantalla
- Encuestas trimestrales de satisfacción
- Sesiones de user testing periódicas
- Canal de soporte (email, chat) con categorización
- Comunidad de usuarios (foro o Slack)

**Procesamiento:**
- Categorización de feedback (bug, mejora, nueva feature)
- Priorización en backlog según impacto y esfuerzo
- Comunicación de roadmap a usuarios
- Cierre del loop: notificar cuando se implementa una sugerencia

---

## 12. Consideraciones de Observabilidad

### 12.1 Métricas de Sistema

**Infraestructura (Convex):**
- Latencia de queries/mutations (p50, p95, p99)
- Tasa de errores por endpoint
- Uso de funciones serverless (invocaciones, duración)
- Tamaño de base de datos y storage
- Throughput (req/s) por tenant

**APIs Externas:**
- Latencia de Gemini Vision API
- Latencia de OpenAI API
- Tasa de errores por proveedor
- Tokens consumidos por proveedor
- Costo acumulado diario/mensual

### 12.2 Métricas de Negocio

**Uso:**
- Usuarios activos (DAU, WAU, MAU)
- Reportes creados (diario, semanal, mensual)
- Evidencia analizada (imágenes/videos procesados)
- Distribución por tipo de incidente
- Distribución por centro comercial/tenant

**Eficiencia:**
- Tiempo promedio de creación de reporte
- Tasa de uso de sugerencias de IA
- Tasa de aceptación vs edición de sugerencias
- Hit-rate de caché (local y servidor)

**Calidad:**
- Tasa de corrección de datos auto-poblados
- Satisfacción de usuario (encuestas)
- Reportes rechazados en supervisión (tasa y razones)

### 12.3 Observabilidad de Agentes (VoltOps)

**Tracing:**
- Ejecución completa de workflows de agentes
- Decisiones tomadas por agentes (clasificación, routing)
- Herramientas (tools) invocadas y resultados
- Tiempo de ejecución por paso de workflow

**Memoria:**
- Consultas a memoria de agentes
- Actualizaciones de patrones aprendidos
- Uso de contexto histórico en decisiones

**Evals:**
- Resultados de suites de evaluación de agentes
- Casos de prueba pasados/fallados
- Tendencias de calidad de agentes en el tiempo

### 12.4 Alertas

**Críticas (Pagerduty/On-call):**
- Servicio completamente caído (downtime)
- Tasa de errores >5% sostenida >5 min
- Vulnerabilidad de seguridad detectada
- Filtración de datos entre tenants

**Altas (Email inmediato):**
- Latencia p95 >6s sostenida >10 min
- Tasa de errores >2% sostenida >10 min
- Costos de IA exceden 120% del budget diario
- Disco o storage >80% de capacidad

**Medias (Email diario):**
- Latencia p95 >4s en últimas 24h
- Hit-rate caché <20% en últimas 24h
- Bugs reportados por usuarios >5 en un día
- Satisfacción de usuario <3.5/5 en encuestas

---

## 13. Anexos

### 13.1 Glosario

- **Multi-tenant**: Arquitectura donde una sola instancia de software sirve a múltiples organizaciones (tenants) con aislamiento de datos
- **RAG (Retrieval-Augmented Generation)**: Técnica que combina recuperación de información con generación de lenguaje para respuestas contextualizadas
- **VoltAgent**: Framework TypeScript open-source para construir y orquestar agentes de IA con memoria y workflows
- **Gemini Vision**: API de Google para análisis multimodal de imágenes y videos con modelos de IA
- **Convex**: Backend-as-a-Service (BaaS) con base de datos, autenticación, storage y funciones serverless
- **RBAC**: Role-Based Access Control, control de acceso basado en roles
- **Ley 1581**: Ley de protección de datos personales de Colombia
- **Confianza (Confidence)**: Nivel de certeza de un modelo de IA en una predicción, expresado como porcentaje
- **Prompt**: Instrucciones en lenguaje natural dadas a un modelo de IA para guiar su respuesta
- **Embedding**: Representación vectorial de texto para búsquedas semánticas

### 13.2 Referencias

**Documentación Técnica:**
- Convex Documentation: https://docs.convex.dev/
- VoltAgent Documentation: https://voltagent.dev/docs/
- Gemini API Documentation: https://ai.google.dev/docs
- Ionic React Documentation: https://ionicframework.com/docs/react

**Regulación:**
- Ley 1581 de 2012 (Colombia): Protección de datos personales
- Decreto 1377 de 2013: Reglamentación de Ley 1581

**Mejores Prácticas:**
- Multi-Tenancy Best Practices: Documentación específica de Convex
- AI Safety Best Practices: OpenAI Guidelines
- WCAG 2.1 Accessibility Guidelines: https://www.w3.org/WAI/WCAG21/quickref/

### 13.3 Contactos Clave

**Equipo Técnico:**
- Tech Lead: [Por definir]
- AI/ML Specialist: [Por definir]
- UX Designer: [Por definir]

**Equipo de Negocio:**
- Product Owner: [Por definir]
- Centros Comerciales Piloto: [Por definir]

**Soporte Externo:**
- Asesor Legal (Ley 1581): [Por definir]
- Auditor de Seguridad: [Por definir]
