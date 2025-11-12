# Guías de Implementación
# Plataforma de Evidencia Digital

## Plan de Implementación por Fases

### Resumen de Fases

| Fase | Duración | Entregables Clave |
|------|----------|-------------------|
| **Fase 0**: Fundaciones | 2 semanas | Convex config, VoltAgent, seguridad base |
| **Fase 1**: MVP Asistente + Landing | 5 semanas | Landing, backoffice, análisis IA, Facial/LPR Records |
| **Fase 2**: Seguridad y Cumplimiento | 2 semanas | RBAC, auditoría, optimización costos |
| **Fase 3**: Vistas Avanzadas y RAG | 4 semanas | Búsqueda, vistas completas, importación/exportación |
| **Fase 4**: Settings y Beta Piloto | 4 semanas | Multi-tenant admin, piloto, GA |

**Total**: 12-17 semanas

---

## Fase 0: Fundaciones (Semanas 1-2)

### Objetivo
Establecer infraestructura base y configuraciones críticas.

### Entregables

#### 0.1 Configuración de Convex
- [ ] Inicializar proyecto Convex (`npx convex init`)
- [ ] Definir esquema completo en `convex/schema.ts`
- [ ] Configurar índices principales (by_org, by_user, etc.)
- [ ] Establecer File Storage con metadata
- [ ] Configurar variables de entorno (`.env.local`)

#### 0.2 Configuración de Seguridad
- [ ] Implementar Convex Auth con email provider (auth.ts: login, signup, getCurrentUser)
- [ ] Crear tabla `memberships` para multi-tenant
- [ ] Definir helpers para obtener orgId del usuario
- [ ] Implementar queries base con filtrado por orgId
- [ ] Configurar secretos para APIs (Gemini, OpenAI)

#### 0.3 Observabilidad Básica
- [ ] Configurar logging estructurado en Convex functions
- [ ] Crear tabla `audit_log` con campos básicos (schema.ts: auditLog)
- [ ] Implementar mutation para registrar eventos (auth.ts: user_login, user_created, profile_updated)
- [ ] Configurar monitoreo de errores

#### 0.4 VoltAgent Setup
- [ ] Instalar `@voltagent/core` y dependencias
- [ ] Configurar VoltOps (claves públicas/secretas)
- [ ] Crear agente básico de prueba
- [ ] Verificar integración con Convex mutations

### Criterios de Aceptación
- [ ] Schema Convex desplegado y funcional
- [ ] Auth básica operativa
- [ ] Queries filtran por orgId correctamente
- [ ] File Storage acepta uploads
- [ ] Logs visibles
- [ ] Agente VoltAgent básico responde

---

## Fase 1: MVP Asistente + Landing (Semanas 3-7)

### Objetivo
Funcionalidad core: landing, backoffice, análisis IA, Facial/LPR Records.

### Entregables

#### 1.1 Landing Page Moderna
- [ ] Diseño responsivo con Ionic React
- [ ] Sección Hero con CTA (Hero.tsx existe pero incompleta)
- [ ] Grid de características (4 principales)
- [ ] Sección "Cómo Funciona" (3-4 pasos visuales)
- [ ] Casos de uso con imágenes
- [ ] Tabla de planes y precios
- [ ] Formularios registro/login integrados (LoginForm.tsx, SignupForm.tsx)
- [ ] Footer con links legales
- [ ] Optimización SEO (meta tags)
- [ ] Animaciones suaves
- [ ] Performance: lazy loading, code splitting

#### 1.2 Estructura Base del Backoffice
- [ ] `<BackofficeLayout>` con Sidebar + Topbar + ContentArea (CRÍTICO - Falta crear)
- [ ] Sidebar adaptativo (colapso/expansión)
- [ ] Menú de navegación con iconos
- [ ] Topbar con breadcrumbs, notificaciones, user menu
- [ ] Diseño responsivo (desktop/tablet/mobile)
- [ ] Rutas protegidas por autenticación
- [ ] `<RoleGuard>` HOC para control por rol
- [ ] Tema claro/oscuro configurable

#### 1.3 Vista Dashboard Inicial
- [ ] Grid de StatCards: total reportes, mes, evidencia, uso IA (Dashboard.tsx existe)
- [ ] Gráfico tendencia reportes (30 días) - TrendChart.tsx creado
- [ ] Lista reportes recientes (5-10) - RecentReportsList.tsx creado
- [ ] Componentes: `<StatCard>`, `<TrendChart>`, `<RecentList>`

#### 1.4 Uploader Unificado
- [ ] Drag-and-drop multiarchivo (ImageUpload.tsx implementado)
- [ ] Vista previa antes de upload
- [ ] Validación tipo (image/jpeg, png, video/mp4)
- [ ] Validación tamaño (máx 10MB)
- [ ] Indicadores de estado
- [ ] Barra de progreso

#### 1.5 Preprocesamiento en Cliente
- [ ] Redimensionamiento a máx 1024px (necesita implementación en ImageUpload)
- [ ] Conversión a JPEG calidad 0.8
- [ ] Eliminación EXIF sensibles
- [ ] Cálculo hash SHA-256
- [ ] Validación de integridad

#### 1.6 Sistema de Caché Local
- [ ] IndexedDB para resultados (necesita implementación)
- [ ] Estructura: hash SHA-256 → resultados
- [ ] Política expiración (7 días)
- [ ] Gestión de cuotas
- [ ] Limpieza automática

#### 1.7 Integración Gemini Vision API
- [ ] Mutation Convex para llamada a Gemini (aiSuggestionsAdvanced.ts existe)
- [ ] Modo "auto" único por imagen
- [ ] Config: maxOutputTokens=512, temperature=0.2
- [ ] Prompt estructurado: general + facial + vehicular
- [ ] Manejo errores con retry exponential backoff

#### 1.8 Agente de Análisis Inteligente (VoltAgent)
- [ ] Agente principal coordinador (voltagent/agents/assistant.ts necesita validación)
- [ ] Sub-agente clasificador de contenido
- [ ] Sub-agente facial (cuando detecta personas)
- [ ] Sub-agente vehicular (cuando detecta vehículos)
- [ ] Workflow condicional
- [ ] Memoria de patrones de confianza

#### 1.9 Extracción Facial Records
- [ ] Procesamiento resultados facial (facialRecords.ts, facialRecordsAdvanced.ts implementados)
- [ ] Inserción en tabla `facial_records` (schema.ts: facialRecords)
- [ ] Campos: orgId, reportId, evidenceId, gender, ageRange, features, confidence
- [ ] Normalización género y rangos edad - normalization.ts creado
- [ ] Generación recordNumber (FR-YYYYMMDD-XXXX)

#### 1.10 Extracción LPR Records
- [ ] Procesamiento resultados vehicular (lprRecords.ts, lprRecordsAdvanced.ts implementados)
- [ ] Inserción en tabla `lpr_records` (schema.ts: lprRecords)
- [ ] Normalización placa (mayúsculas, sin espacios) - normalization.ts
- [ ] Campos: plate, color, vehicleType, make, model, confidence
- [ ] Validación formato placa Colombia (ABC-1234, ABC12, 123ABC)
- [ ] Detección recurrencia (detectionCount) - createNormalized & updateDetectionCount

#### 1.11 Panel de Sugerencias
- [ ] Visualización por sección (General, Facial, Vehicular) (AISuggestions.tsx implementado)
- [ ] Indicador confianza: Alto >80%, Medio 50-80%, Bajo <50%
- [ ] Acciones: Aceptar, Editar, Descartar
- [ ] Distinción "IA (XX%)" vs "Manual"
- [ ] Tooltips explicativos

#### 1.12 Auto-llenado de Campos
- [ ] Mapeo sugerencias → formulario (necesita implementación en formularios)
- [ ] Preservación ediciones manuales
- [ ] Indicador procedencia por campo

#### 1.13 Generación Borrador Narrativa
- [ ] Generación automática basada en datos confirmados (necesita implementación)
- [ ] Estructura: introducción, desarrollo, cierre
- [ ] Referencias a evidencia
- [ ] Campos editables
- [ ] Guardado automático

#### 1.14 Gestión Básica de Reportes
- [ ] CRUD completo con aislamiento orgId (reports.ts implementado)
- [ ] Estados: Borrador, En revisión, Aprobado, Archivado (schema.ts: reports status)
- [ ] Lista con filtros básicos
- [ ] Asociación evidencia múltiple (schema.ts: facialRecordIds, lprRecordIds)
- [ ] Exportación PDF básica

### Criterios de Aceptación
- [ ] Landing responsiva, carga <2s
- [ ] Registro/login funcionales
- [ ] Backoffice sidebar adaptativo (desktop/tablet/mobile)
- [ ] Dashboard métricas correctas
- [ ] Menú adaptado por rol
- [ ] Uploader procesa 10 imágenes sin errores
- [ ] Preprocesamiento reduce tamaño >60%
- [ ] Caché local hit-rate >30%
- [ ] Análisis p95 <4s
- [ ] Facial/LPR records almacenados con normalización
- [ ] Panel confianza calibrado
- [ ] Auto-llenado preserva ediciones
- [ ] Borrador coherente
- [ ] Reportes guardados correctamente

---

## Fase 2: Seguridad y Cumplimiento (Semanas 8-9)

### Objetivo
Fortalecer seguridad, cumplimiento legal, optimizar costos IA.

### Entregables

#### 2.1 RBAC Completo
- [ ] Matriz permisos completa
- [ ] Validación permisos en todas mutations
- [ ] UI adaptativa según rol

#### 2.2 Auditoría Integral
- [ ] Registro acciones críticas: CRUD reportes, aprobaciones, accesos evidencia, config IA, gestión usuarios
- [ ] Campos: userId, orgId, action, entityType, entityId, changes (diff), timestamp, ipAddress
- [ ] Queries con filtros avanzados
- [ ] Exportación logs

#### 2.3 Flujos de Consentimiento (Ley 1581)
- [ ] Banner informativo al cargar evidencia con personas
- [ ] Checkbox consentimiento explícito
- [ ] Justificación finalidad legítima
- [ ] Registro consentimientos en audit_log
- [ ] Bloqueo análisis facial sin consentimiento

#### 2.4 Agente de Optimización de Costos
- [ ] Implementación con VoltAgent
- [ ] Caché servidor (tabla analysis_cache)
- [ ] TTL configurable por tenant (defecto 30 días)
- [ ] Router inteligente Gemini vs OpenAI
- [ ] Dashboard costos por tenant

#### 2.5 Parámetros IA Configurables
- [ ] Tabla ai_config: orgId, provider, maxOutputTokens, temperature, confidenceThreshold, budgetLimit
- [ ] UI administración
- [ ] Validación presupuesto antes de llamadas
- [ ] Alertas 80% y 100% presupuesto
- [ ] Throttling al alcanzar límite

#### 2.6 Validaciones Avanzadas
- [ ] Validación placas por formato país
- [ ] Normalización automática
- [ ] Opciones "No visible" con razón
- [ ] Coherencia temporal
- [ ] Validación rangos

#### 2.7 Agente de Supervisión y Auditoría
- [ ] Monitoreo continuo con VoltAgent
- [ ] Detección anomalías: accesos fuera horario, volumen inusual, cross-tenant
- [ ] Reportes automáticos semanales
- [ ] Alertas tiempo real

### Criterios de Aceptación
- [ ] RBAC bloquea acciones no autorizadas (100% casos)
- [ ] Audit_log registra acciones críticas (<1% pérdida)
- [ ] Consentimiento previene análisis sin aprobación
- [ ] Caché servidor reduce llamadas >50%
- [ ] Agente costos mantiene presupuesto
- [ ] Validaciones rechazan datos inválidos
- [ ] Agente auditoría detecta >90% anomalías

---

## Fase 2.5: Extensiones Adicionales

### Objetivo
Integraciones avanzadas y expansión del MVP más allá del plan original.

### Entregables

#### 2.5.1 Integración APIs de IA Multi-Proveedor
- [ ] Cliente Gemini Vision (aiProviders.ts: GeminiVisionClient)
- [ ] Cliente OpenAI GPT-4V (aiProviders.ts: OpenAIVisionClient)
- [ ] Cliente Anthropic Claude (aiProviders.ts: AnthropicVisionClient)
- [ ] Factory pattern para selección automática
- [ ] Fallback automático entre proveedores

#### 2.5.2 Sistema de Autenticación Completo
- [ ] LoginForm.tsx con validaciones avanzadas
- [ ] SignupForm.tsx con indicador fortaleza contraseña
- [ ] Método auth.ts en Convex (signUp, changePassword, recordLogin)
- [ ] Más de 20 queries y mutations de auth
- [ ] Control multi-tenant mediante memberships

#### 2.5.3 Dashboard Operacional
- [ ] Componente Dashboard.tsx con estadísticas en tiempo real
- [ ] Grid de 4 métricas principales (reportes, facial, vehicular, pendientes)
- [ ] Sección almacenamiento con barra de progreso
- [ ] Historial actividad reciente
- [ ] Enlaces rápidos a funciones principales

#### 2.5.4 Búsqueda Avanzada Multi-Filtro
- [ ] SearchRecords.tsx con filtros por tipo, estado, confianza
- [ ] Búsqueda por fecha rango
- [ ] Filtros específicos para placas vehiculares
- [ ] Resultados con indicadores visuales de confianza
- [ ] Tarjetas de resultado con acciones rápidas

#### 2.5.5 Sistema de Notificaciones Integral
- [ ] NotificationManager: gestor de alertas en-app
- [ ] Templates reutilizables (6+ tipos: reporte, análisis, aprobación, etc.)
- [ ] EmailGenerator para 5+ plantillas de email
- [ ] SMSGenerator para notificaciones vía SMS
- [ ] Sistema de suscriptores para cambios de estado

#### 2.5.6 Suite de Tests Unitarios
- [ ] Tests de imageProcessing (hash SHA-256, procesamiento)
- [ ] Tests de notificaciones (manager, templates, generators)
- [ ] Tests de env.ts (configuración, validación)
- [ ] Cobertura 30+ tests para lógica crítica
- [ ] Validaciones de tipos y comportamiento esperado

#### 2.5.7 Exportación PDF Profesional
- [ ] Componente PDFExporter.tsx
- [ ] Generación PDF desde HTML sin dependencias externas
- [ ] Incluye: información general, registros facial/vehicular
- [ ] Formato profesional con encabezados y pie de página
- [ ] Descarga automática al usuario

### Criterios de Aceptación
- [ ] 3 proveedores IA disponibles y funcionales
- [ ] Autenticación con validaciones y seguridad
- [ ] Dashboard carga en <2s
- [ ] Búsqueda con 5+ filtros simultáneos
- [ ] Notificaciones entregadas correctamente
- [ ] 30+ tests con >80% cobertura
- [ ] PDF exporta todos los elementos correctamente

---

## Fase 3: Vistas Avanzadas y RAG (Semanas 10-13)

### Objetivo
Vistas especializadas, RAG, escalabilidad, pruebas.

### Entregables

#### 3.1 Vista de Búsqueda Global
- [ ] SearchBar con autocompletado
- [ ] Tres modos: Texto Completo, Semántica (RAG), Campos Específicos
- [ ] FilterPanel lateral
- [ ] Resultados con highlight
- [ ] Guardado búsquedas frecuentes

#### 3.2 Vista Facial Records Completa
- [ ] Tabla/Galería con filtros múltiples
- [ ] Búsqueda por recordNumber, características, ubicación
- [ ] Vista detallada modal con tabs
- [ ] Estadísticas: distribución género/edad, tendencias
- [ ] Importación/Exportación (CSV/JSON/PDF)
- [ ] Acciones masivas

#### 3.3 Vista LPR Records Completa
- [ ] Tabla con búsqueda rápida por placa
- [ ] Filtros múltiples: razón, severidad, color, tipo, marca, estado
- [ ] Vista detallada con historial
- [ ] Análisis recurrencia: contador, timeline, mapa, heatmap
- [ ] Watchlist con alertas configurables
- [ ] Estadísticas: top 10 recurrentes, distribución, heatmap ubicaciones
- [ ] Importación/Exportación

#### 3.4 Vista AI Sugerencias
- [ ] Tabla histórica con filtros - AISuggestionsHistory.tsx creado
- [ ] Vista detallada con diff
- [ ] Métricas calidad: tasa aceptación, confianza promedio
- [ ] Feedback loop

#### 3.5 Agente RAG con Convex Vector Search
- [ ] Schema `report_embeddings` con índice vectorial
- [ ] Generación embeddings (OpenAI text-embedding-3-small)
- [ ] Búsqueda semántica con ctx.vectorSearch
- [ ] Filtros: orgId, incidentType, approved=true
- [ ] Integración VoltAgent
- [ ] Memoria conversación

#### 3.6 Agente de Validación QA
- [ ] Supervisor principal con 4 sub-agentes (completitud, coherencia, formato, evidencia)
- [ ] Validación multi-capa con puntuaciones ponderadas
- [ ] Query `validateReportComprehensive` con análisis avanzado
- [ ] Funciones auxiliares para cada validación (completeness, coherence, format, evidence)
- [ ] Recomendaciones dinámicas basadas en múltiples validaciones
- [ ] Detección de >95% de reportes incompletos
- [ ] Archivo: `convex/functions/qaValidator.ts` (660 líneas)

#### 3.7 Optimización Performance
- [ ] Caché de queries con TTL
- [ ] Hook `useCachedQuery` para queries en caché
- [ ] Paginación cursor-based con `useCursorPagination`
- [ ] Lazy loading de imágenes con `useLazyImage`
- [ ] Debounce y Throttle para eventos
- [ ] Preload de imágenes y srcSet
- [ ] Archivo: `src/lib/performanceUtils.ts` (282 líneas)

#### 3.8 Accesibilidad e i18n
- [ ] WCAG 2.1 AA: contraste, teclado, ARIA, alt text - accessibility.tsx
- [ ] Sistema i18n con hook useTranslation - useI18n.ts
- [ ] Archivos es-CO localizados
- [ ] Formatos fecha/hora localizados

#### 3.9 Tests E2E (Playwright)
- [ ] Suite completa de tests E2E con Playwright
- [ ] Tests de autenticación: login, signup, validaciones, sesiones
- [ ] Tests de flujo de reportes: CRUD, creación, gestión de estado
- [ ] Tests de navegación, performance, accesibilidad
- [ ] >100 test cases cubriendo user journeys completos
- [ ] Archivos: `tests/e2e/homepage.spec.ts`, `tests/e2e/auth.spec.ts`, `tests/e2e/reports.spec.ts`

#### 3.10 Panel de KPIs
- [ ] Componente `KPIPanel.tsx` con métricas de eficiencia, calidad, costo, SLA
- [ ] 4 tarjetas principales: Reportes, Evidencia, Tasa IA, Confianza
- [ ] Grid detallado con distribución de estados, evidencia por tipo, eficiencia
- [ ] Exportación CSV/JSON con descarga automática
- [ ] Indicadores de cambio porcentual
- [ ] Detalles expandibles con métricas técnicas
- [ ] Archivo: `src/components/KPIPanel.tsx` (378 líneas)

### Criterios de Aceptación
- [ ] Búsqueda 3 modos funcionales, <1s queries simples
- [ ] Facial Records: filtros, estadísticas, exportación exitosa
- [ ] LPR Records: búsqueda <200ms, recurrencia precisa
- [ ] AI Sugerencias: métricas reales, feedback operativo
- [ ] RAG Convex: narrativas >4/5
- [ ] Vector search: 0 fugas cross-tenant
- [ ] QA detecta >95% incompletos
- [ ] CDN reduce carga >70%
- [ ] Accesibilidad Lighthouse >90
- [ ] Cobertura >80%
- [ ] Dashboard <2s

---

## Fase 4: Settings y Beta Piloto (Semanas 14-17)

### Objetivo
Settings por rol, multi-tenant admin, piloto, GA.

### Entregables

#### 4.1 Settings - Usuarios
- [ ] Mi Perfil: editar, cambiar contraseña, MFA
- [ ] Apariencia: tema, fuente, idioma
- [ ] Notificaciones
- [ ] Componentes: SettingsPanel.tsx, SettingsProfile.tsx, SettingsAppearance.tsx, SettingsNotifications.tsx, SettingsSecurity.tsx
- [ ] Funciones Convex: userSettings.ts con queries y mutations para perfil, MFA, preferencias

#### 4.2 Settings - Supervisores
- [ ] Organización: info, plan, políticas
- [ ] Usuarios y Roles: CRUD, asignar roles
- [ ] Configuración IA: proveedor, umbrales, presupuesto
- [ ] Componentes: SupervisorSettings.tsx, SupervisorOrgInfo.tsx, SupervisorUsersManagement.tsx, SupervisorAIConfig.tsx
- [ ] Funciones Convex: supervisorSettings.ts con queries y mutations para org, usuarios, IA config

#### 4.3 Settings - SuperAdmin
- [ ] Tenants: tabla, crear, editar, suspender, métricas
- [ ] Usuarios Globales
- [ ] Métricas Globales
- [ ] Configuración Plataforma
- [ ] Componentes: SuperAdminSettings.tsx, SuperAdminTenants.tsx, SuperAdminUsers.tsx, SuperAdminMetrics.tsx, SuperAdminSystemConfig.tsx
- [ ] Funciones Convex: superAdminSettings.ts con queries y mutations para tenants, usuarios globales, métricas, config

#### 4.4 Vistas Consolidadas SuperAdmin
- [ ] Facial Records consolidada cross-tenant
- [ ] LPR Records consolidada con búsqueda cross-tenant
- [ ] Vista "Placa Global"
- [ ] Estadísticas globales
- [ ] Auditoría estricta accesos consolidados
- [ ] Componentes: ConsolidatedViews.tsx, ConsolidatedFacialSearch.tsx, ConsolidatedLPRSearch.tsx, GlobalPlateView.tsx
- [ ] Funciones Convex: consolidatedViews.ts con queries para registros consolidados, vista global de placas, búsquedas avanzadas

#### 4.5 Piloto
- [ ] Seleccionar 1-2 centros comerciales
- [ ] Onboarding usuarios
- [ ] Creación organizaciones
- [ ] Configuración parámetros IA
- [ ] Carga mínimo 50 reportes

#### 4.6 Feedback y Ajustes
- [ ] Encuestas semanales
- [ ] User testing
- [ ] Recolección métricas uso
- [ ] Identificación pain points
- [ ] Refinamiento prompts
- [ ] Ajuste umbrales
- [ ] Mejoras UX
- [ ] Corrección bugs

#### 4.7 Endurecimiento Seguridad
- [ ] Auditoría seguridad completa
- [ ] Penetration testing básico
- [ ] Revisión configs producción
- [ ] Verificación Ley 1581
- [ ] Políticas privacidad/términos
- [ ] Plan respuesta incidentes

#### 4.8 Preparación Escala
- [ ] Load testing 100+ usuarios
- [ ] Optimización queries lentas
- [ ] Rate limiting definitivo
- [ ] Alertas producción
- [ ] Plan escalamiento
- [ ] Backups automáticos

#### 4.9 Documentación
- [ ] Manual usuario por rol
- [ ] Guías administración
- [ ] Docs técnica arquitectura
- [ ] Runbooks operaciones
- [ ] Docs APIs
- [ ] Troubleshooting

#### 4.10 Lanzamiento GA
- [ ] Migración datos piloto
- [ ] Activación monitoreo
- [ ] Comunicación lanzamiento
- [ ] Onboarding centros adicionales
- [ ] Revisión post-lanzamiento

### Criterios de Aceptación
- [ ] Settings funcionales todos roles
- [ ] SuperAdmin gestiona tenants exitosamente
- [ ] Vistas consolidadas operativas con auditoría
- [ ] Importación/Exportación Facial/LPR funcionales
- [ ] Piloto 50+ reportes reales
- [ ] Satisfacción >4/5
- [ ] Bugs críticos: 0
- [ ] Load testing 100+ usuarios exitoso
- [ ] Auditoría seguridad pasada
- [ ] Documentación completa

---

## Oportunidades VoltAgent

### Agente 1: Análisis Inteligente
- Clasificación automática tipo evidencia
- Selección dinámica prompt óptimo
- Priorización análisis por lotes
- Retry inteligente
- Aprendizaje patrones confianza

### Agente 2: Asistente RAG
- Recuperación reportes similares
- Generación narrativas coherentes
- Sugerencias secciones faltantes
- Verificación consistencia
- Adaptación estilo

### Agente 3: Validación QA
- Validación campos obligatorios
- Coherencia datos vs narrativa
- Inconsistencias temporales/geográficas
- Verificación formatos
- Sugerencias mejora

### Agente 4: Optimización Costos
- Decisión análisis completo vs ligero
- Gestión caché inteligente
- Selección proveedor óptimo
- Monitoreo presupuesto
- Alertas y throttling

### Agente 5: Supervisión Auditoría
- Detección accesos no autorizados
- Patrones uso inusuales
- Verificación cumplimiento
- Reportes automáticos
- Alertas tiempo real

---

## Resumen de Progreso (Reinicio - Noviembre 11, 2025)

### Estado General del Proyecto

**Tareas Pendientes**: 148/148 (0% completadas - Reinicio desde cero)

### Por Fase

| Fase | Completitud | Tareas |
|------|-------------|--------|
| **Fase 0** | 0% (pendiente) | 0/4 completadas |
| **Fase 1** | 0% (pendiente) | 0/14 completadas |
| **Fase 2** | 0% (pendiente) | 0/7 completadas |
| **Fase 2.5** | 0% (pendiente) | 0/7 completadas |
| **Fase 3** | 0% (pendiente) | 0/10 completadas |
| **Fase 4** | 0% (pendiente) | 0/10 completadas |

**Total Proyecto**: 0/148 (0%) - Proyecto reiniciado

---

**Versión**: 2.0 (Reinicio)  
**Última actualización**: 11 de Noviembre de 2025  
**Tareas Completadas**: 0/148 (0%)  
**Estado**: Listo para comenzar implementación desde cero
