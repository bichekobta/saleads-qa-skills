# SaleADS QA Agent - Sistema Dinámico de Pruebas

Sistema de QA automatizado para SaleADS que genera planes de prueba **dinámicamente** basándose en screenshots del flujo de la aplicación.

## Concepto Principal

```
┌─────────────────────────────────────────────────────────────┐
│  IMÁGENES DEL FLUJO (screenshots/)                          │
│  01-login.png, 02-registro.png, 03-dashboard.png...         │
└──────────────────────────────┬──────────────────────────────┘
                               ▼
┌─────────────────────────────────────────────────────────────┐
│  ANÁLISIS VISUAL (flow-analyzer)                            │
│  Claude VE las imágenes → identifica elementos y flujos     │
└──────────────────────────────┬──────────────────────────────┘
                               ▼
┌─────────────────────────────────────────────────────────────┐
│  PLAN DINÁMICO (test-planner)                               │
│  Genera casos de prueba basados en lo que SE VE             │
└──────────────────────────────┬──────────────────────────────┘
                               ▼
┌─────────────────────────────────────────────────────────────┐
│  EJECUCIÓN EN CHROME (ui-tester)                            │
│  Ejecuta el plan usando Claude in Chrome                    │
└──────────────────────────────┬──────────────────────────────┘
                               ▼
┌─────────────────────────────────────────────────────────────┐
│  ANÁLISIS DE LOGS (k8s-log-analyzer)                        │
│  Correlaciona errores UI con backend via MCP K8s            │
└──────────────────────────────┬──────────────────────────────┘
                               ▼
┌─────────────────────────────────────────────────────────────┐
│  REPORTE DINÁMICO (reporter)                                │
│  Genera reporte basado en lo que SE PROBÓ                   │
└─────────────────────────────────────────────────────────────┘
```

## Estructura de Carpetas

```
saleads-qa-skills/
├── README.md                    # Este archivo
├── qa-master/                   # Orquestador principal
│   └── SKILL.md
├── flow-analyzer/               # Analiza imágenes del flujo
│   ├── SKILL.md
│   └── screenshots/             # ⭐ PON TUS SCREENSHOTS AQUÍ
│       ├── 01-login.png
│       ├── 02-registro.png
│       ├── 03-dashboard.png
│       └── ...
├── test-planner/                # Genera plan dinámico
│   └── SKILL.md
├── microservices-knowledge/     # Lee docs de servicios
│   └── SKILL.md
├── ui-tester/                   # Ejecuta tests en Chrome
│   └── SKILL.md
├── k8s-log-analyzer/            # Analiza logs de K8s
│   └── SKILL.md
├── reporter/                    # Genera reportes
│   └── SKILL.md
└── reports/                     # Reportes generados
```

## Configuración Inicial

### 1. Capturar Screenshots del Flujo

Toma screenshots de TODA tu aplicación en orden:

```
flow-analyzer/screenshots/
├── 01-login.png              # Pantalla de login
├── 02-registro.png           # Formulario de registro
├── 03-dashboard.png          # Dashboard principal
├── 04-busqueda.png           # Búsqueda de anuncios
├── 05-resultados.png         # Resultados de búsqueda
├── 06-detalle-anuncio.png    # Detalle de un anuncio
├── 07-guardar-coleccion.png  # Guardar en colección
├── 08-checkout.png           # Proceso de pago
├── 09-perfil.png             # Perfil de usuario
├── 10-conectar-meta.png      # Conectar cuenta Meta
└── ...
```

**El número al inicio determina el orden del flujo.**

### 2. Configurar en Claude Desktop (Cowork)

Conectar las carpetas:
- `/path/to/saleads-qa-skills` - Las skills
- `/path/to/sa-docs/services/` - Tu documentación de microservicios

### 3. Habilitar Extensiones

- **Claude in Chrome** - Para ejecutar tests en el browser
- **MCP Kubernetes** - Para análisis de logs (opcional)

## Comandos de Uso

### QA Completo
```
Ejecutar QA completo de SaleADS en staging
```
Ejecuta todas las fases: análisis → plan → ejecución → logs → reporte

### Solo Analizar Flujo
```
Analizar las imágenes en flow-analyzer/screenshots/
```
Solo lee y analiza las imágenes, sin ejecutar tests

### Solo Generar Plan
```
Generar plan de pruebas basado en las imágenes
```
Analiza imágenes y genera plan, sin ejecutar

### Solo Ejecutar Tests
```
Ejecutar el plan de pruebas en staging
```
Ejecuta un plan ya generado

### Solo Revisar Logs
```
Analizar logs de Kubernetes de los últimos 30 minutos
```
Solo análisis de logs sin ejecutar tests

### Probar Flujo Específico
```
Probar el flujo de login en staging
```
Prueba solo las pantallas relacionadas con login

## Cómo Funciona

### 1. El Plan NO está predefinido

A diferencia de frameworks tradicionales de QA, aquí **no hay casos de prueba escritos de antemano**. Claude:

1. VE las imágenes que pusiste en screenshots/
2. IDENTIFICA qué elementos hay en cada pantalla
3. GENERA casos de prueba específicos para lo que ve
4. EJECUTA esos casos en el browser real

### 2. El Reporte es Dinámico

El reporte final **no es un template**. Incluye:
- Solo las pantallas que se probaron
- Solo los tests que se ejecutaron
- Solo los errores que se encontraron

### 3. Correlación UI ↔ Backend

Si un test falla, el sistema:
1. Identifica el timestamp del error
2. Busca en los logs de K8s errores en ese momento
3. Correlaciona el error de UI con el error de backend
4. Incluye la causa raíz en el reporte

## Ejemplo de Ejecución

```
Usuario: "Ejecutar QA completo de SaleADS en staging"

Claude:
1. Lee 10 imágenes en screenshots/
2. Identifica: login, registro, dashboard, búsqueda, checkout...
3. Genera 35 casos de prueba
4. Ejecuta cada uno en Chrome
5. Encuentra 2 tests fallidos
6. Revisa logs de K8s, encuentra error de Stripe
7. Genera reporte con:
   - 33 tests pasados
   - 2 tests fallidos
   - Correlación: "Pago falló por webhook timeout"
   - Recomendación: "Verificar STRIPE_WEBHOOK_SECRET"
```

## Notas Importantes

- **Las imágenes son la fuente de verdad** - Si no hay imagen, no se prueba
- **El sistema es adaptable** - Cambia las imágenes y el plan cambia
- **No requiere código** - Todo se genera dinámicamente
- **Los screenshots se acumulan** - Puedes agregar más pantallas cuando quieras
