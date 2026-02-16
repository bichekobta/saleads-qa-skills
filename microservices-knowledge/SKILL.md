---
name: saleads-microservices-knowledge
description: >
  Lee documentación de microservicios desde carpeta externa configurada.
  Extrae información sobre servicios, endpoints y errores para correlacionar
  con fallos de UI. TRIGGERS: "cargar documentación", "entender servicios",
  "qué servicio maneja", "correlacionar error".
---

# SaleADS Microservices Knowledge - Lectura Dinámica

## Propósito

Leer la documentación de microservicios desde la carpeta del proyecto para:
1. Entender qué hace cada servicio
2. Conocer endpoints disponibles
3. Identificar errores conocidos
4. Correlacionar errores de UI con backend

## Configuración

### Carpeta de Documentación

La documentación debe estar en una carpeta accesible. Configurar la ruta según tu setup:

```yaml
# Ejemplo de rutas comunes:
ruta_docs: "~/otp/sale-ads/sa-docs/services/"
# o
ruta_docs: "/path/to/tu/proyecto/docs/services/"
```

## Proceso de Carga

### Paso 1: Listar Documentación Disponible

```bash
# Listar archivos .md en la carpeta de docs
ls -1 {ruta_docs}/*.md
```

### Paso 2: Leer Documentación Relevante

Leer SOLO los documentos necesarios según el contexto:

```yaml
contexto_login:
  leer:
    - onboarding-service.md
    - subscription-service.md

contexto_pagos:
  leer:
    - subscription-service.md
    - quota-service.md

contexto_campanas:
  leer:
    - campaign-service-v2.md
    - draft-campaign-service.md

contexto_integraciones:
  leer:
    - integration-service.md

contexto_metricas:
  leer:
    - core-metrics-service.md
    - business-intelligence-service.md
```

### Paso 3: Extraer Información Clave

De cada documento, extraer:

```yaml
servicio: nombre-del-servicio
proposito: "Qué hace este servicio"

endpoints_principales:
  - metodo: POST
    path: /api/v1/recurso
    descripcion: "Crea un nuevo recurso"

  - metodo: GET
    path: /api/v1/recurso/{id}
    descripcion: "Obtiene un recurso por ID"

errores_conocidos:
  - codigo: ERROR_CODE_1
    mensaje: "Descripción del error"
    causa_comun: "Por qué ocurre"
    solucion: "Cómo resolver"

dependencias:
  - otro-servicio
  - base-de-datos
  - api-externa
```

## Mapeo Servicio ↔ Deployment K8s

Para correlacionar con logs de Kubernetes:

```yaml
mapeo:
  # documento → deployment en K8s
  business-intelligence-service.md: bi-service
  campaign-service-v2.md: campaign-service
  core-metrics-service.md: metrics-service
  draft-campaign-service.md: draft-campaign
  error-logging-service.md: error-logger
  gen-image-service.md: image-gen
  integration-service.md: integrations
  notification-service.md: notifications
  onboarding-service.md: onboarding
  quota-service.md: quota
  referral-service.md: referral
  strategy-service.md: strategy
  subscription-service.md: subscription
```

## Uso para Correlación de Errores

Cuando un test falla:

```yaml
ejemplo:
  test_fallido: "TC-PAY-001 - Pago exitoso"
  error_ui: "Error al procesar pago"

  proceso:
    1. Identificar que es un flujo de pagos
    2. Cargar subscription-service.md
    3. Buscar errores relacionados con pagos
    4. Identificar: "Stripe webhook timeout"
    5. Proporcionar contexto al k8s-log-analyzer
```

## Output

```yaml
conocimiento_cargado:
  servicios_leidos: 3
  endpoints_identificados: 15
  errores_documentados: 8

  contexto_para_qa:
    servicio: subscription-service
    relacionado_con: "pagos, suscripciones"
    errores_a_buscar:
      - "Stripe webhook"
      - "Payment failed"
      - "Subscription error"
```

## Importante

- **Leer dinámicamente** - No hardcodear contenido de docs
- **Solo cargar lo necesario** - No leer todos los docs siempre
- **Los docs pueden cambiar** - Siempre leer la versión actual
- **Si no existe el doc** - Notificar que falta documentación
