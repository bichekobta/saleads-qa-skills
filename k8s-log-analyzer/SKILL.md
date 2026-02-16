---
name: saleads-k8s-log-analyzer
description: >
  Analiza logs de Kubernetes usando MCP para detectar errores y correlacionarlos
  con tests fallidos. Busca patrones de error en los servicios de SaleADS.
  TRIGGERS: "revisar logs", "analizar kubernetes", "buscar errores backend",
  "qué pasó en los servicios".
---

# SaleADS K8s Log Analyzer

## Propósito

Usar MCP de Kubernetes para:
1. Verificar estado de pods
2. Obtener logs de servicios
3. Buscar errores y warnings
4. Correlacionar con tests fallidos

## Configuración

```yaml
namespace_staging: saleads-staging
namespace_production: saleads
```

## Servicios a Monitorear

```yaml
servicios:
  - bi-service
  - campaign-service
  - metrics-service
  - draft-campaign
  - error-logger
  - image-gen
  - integrations
  - notifications
  - onboarding
  - quota
  - referral
  - strategy
  - subscription
```

## Proceso de Análisis

### Paso 1: Verificar Estado de Pods

```bash
kubectl get pods -n {namespace}
```

Buscar:
- Pods no Running
- Pods con restarts recientes
- Pods en CrashLoopBackOff

### Paso 2: Obtener Logs

```bash
# Logs de los últimos 30 minutos
kubectl logs -n {namespace} deployment/{servicio} --since=30m --tail=500
```

### Paso 3: Buscar Patrones de Error

```yaml
patrones_criticos:
  - "ERROR"
  - "FATAL"
  - "EXCEPTION"
  - "PANIC"
  - "connection refused"
  - "timeout"
  - "OOMKilled"

patrones_especificos_saleads:
  - "Stripe webhook"
  - "Meta API"
  - "TikTok API"
  - "Database connection"
  - "Keycloak"
```

### Paso 4: Correlacionar con Tests

```yaml
entrada:
  test_fallido: TC-PAY-001
  timestamp: "14:30:15"
  error_ui: "Error al procesar pago"

proceso:
  1. Identificar servicio relacionado (subscription)
  2. Obtener logs del período del test
  3. Buscar errores en ese rango de tiempo
  4. Encontrar: "Stripe webhook signature invalid"

correlacion:
  test: TC-PAY-001
  error_backend: "Stripe webhook signature invalid"
  servicio: subscription-service
  causa_probable: "Secret de webhook incorrecto"
```

## Patrones de Error Conocidos

```yaml
STRIPE_WEBHOOK:
  patron: "Stripe webhook signature"
  servicio: subscription
  severidad: CRITICA
  solucion: "Verificar STRIPE_WEBHOOK_SECRET"

DATABASE_TIMEOUT:
  patron: "Database.*timeout|query.*timeout"
  servicio: "*"
  severidad: ALTA
  solucion: "Optimizar queries o aumentar pool"

META_RATE_LIMIT:
  patron: "Meta API rate limit"
  servicio: integrations
  severidad: MEDIA
  solucion: "Implementar backoff o esperar"

OOM_KILLED:
  patron: "OOMKilled|Out of memory"
  servicio: "*"
  severidad: CRITICA
  solucion: "Aumentar límites de memoria"

KEYCLOAK_AUTH:
  patron: "Keycloak.*failed|token.*invalid"
  servicio: onboarding
  severidad: CRITICA
  solucion: "Verificar conexión a Keycloak"
```

## Output del Análisis

```yaml
analisis_logs:
  timestamp: "{fecha}"
  namespace: saleads-staging
  periodo: "últimos 30 minutos"

  estado_pods:
    total: 13
    running: 13
    con_restarts: 1
    problematicos: 0

  errores_encontrados:
    - servicio: subscription-service
      nivel: ERROR
      mensaje: "Stripe webhook signature invalid"
      ocurrencias: 3
      primer_error: "14:32:15"
      ultimo_error: "14:35:22"

  warnings:
    - servicio: metrics-service
      mensaje: "Slow query (>1s)"
      ocurrencias: 12

  correlaciones:
    - test: TC-PAY-001
      error: "Stripe webhook signature invalid"
      relacion: "Directo - error ocurrió durante el test"

  recomendaciones:
    - severidad: CRITICA
      accion: "Revisar STRIPE_WEBHOOK_SECRET"
    - severidad: ALTA
      accion: "Optimizar queries lentas"
```

## Alertas Automáticas

Marcar como crítico si se detecta:

```yaml
alertas_criticas:
  - Cualquier pod en CrashLoopBackOff
  - Más de 3 restarts en última hora
  - Errores de base de datos
  - Errores de pagos/Stripe
  - OOMKilled
```

## Importante

- **Solo lectura** - No modificar pods ni logs
- **Filtrar secrets** - No incluir tokens en reportes
- **Correlacionar tiempos** - Los logs del momento del test son los importantes
- **Usar MCP** - No ejecutar kubectl directo si hay MCP disponible
