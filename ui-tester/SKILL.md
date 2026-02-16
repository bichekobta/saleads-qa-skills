---
name: saleads-ui-tester
description: >
  Ejecuta pruebas de UI en Chrome siguiendo el plan dinámico generado.
  Usa Claude in Chrome para interactuar con la app, capturar evidencia y
  validar resultados. TRIGGERS: "ejecutar tests", "probar en browser",
  "correr pruebas UI", "testear en Chrome".
---

# SaleADS UI Tester - Ejecución Dinámica

## Propósito

Ejecutar los casos de prueba generados por test-planner usando Claude in Chrome.
No tiene flujos predefinidos - ejecuta lo que el plan indica.

## Prerrequisitos

1. **Claude in Chrome** habilitado
2. **Plan de pruebas** generado por test-planner
3. **URL del ambiente** (staging/production)

## Ambientes

```yaml
staging:
  url: https://staging.saleads.io
  credenciales:
    email: qa-test@saleads.io
    password: configurar_en_ejecucion

production:
  url: https://app.saleads.io
  nota: "Solo smoke tests, no crear datos"
```

## Proceso de Ejecución

### Paso 1: Recibir Plan

```yaml
entrada:
  plan_pruebas: "Plan generado por test-planner"
  ambiente: "staging"
  url_base: "https://staging.saleads.io"
```

### Paso 2: Preparar Browser

```yaml
preparacion:
  - Obtener contexto de tabs (tabs_context_mcp)
  - Crear nueva tab si necesario (tabs_create_mcp)
  - Navegar a URL base
  - Verificar que carga correctamente
```

### Paso 3: Ejecutar Cada Caso

Para CADA caso de prueba del plan:

```yaml
ejecucion_caso:
  id: TC-01-001
  nombre: "Login exitoso"

  pasos:
    1:
      accion: "Navegar a /login"
      herramienta: navigate
      parametros:
        url: "{url_base}/login"

    2:
      accion: "Esperar que cargue"
      herramienta: read_page
      validar: "Formulario de login visible"

    3:
      accion: "Ingresar email"
      herramienta: find + form_input
      parametros:
        buscar: "campo de email"
        valor: "{email_prueba}"

    4:
      accion: "Ingresar password"
      herramienta: find + form_input
      parametros:
        buscar: "campo de password"
        valor: "{password_prueba}"

    5:
      accion: "Click en Iniciar Sesión"
      herramienta: find + computer (click)
      parametros:
        buscar: "botón Iniciar Sesión"

    6:
      accion: "Verificar resultado"
      herramienta: read_page
      validar: "Dashboard visible o URL contiene /dashboard"

  resultado:
    estado: PASS | FAIL
    screenshot: "TC-01-001-final.png"
    tiempo: "2.3s"
    notas: "Login exitoso, redirigió a dashboard"
```

## Herramientas de Chrome a Usar

### Navegación
```yaml
navigate:
  uso: "Ir a una URL"
  ejemplo: navigate(tabId, url="/login")

read_page:
  uso: "Ver elementos de la página"
  ejemplo: read_page(tabId, filter="interactive")
```

### Interacción
```yaml
find:
  uso: "Buscar elemento por descripción"
  ejemplo: find(tabId, query="botón de login")

form_input:
  uso: "Escribir en un campo"
  ejemplo: form_input(tabId, ref="ref_del_elemento", value="texto")

computer:
  uso: "Click, scroll, teclear"
  ejemplo: computer(tabId, action="click", ref="ref_elemento")
```

### Captura
```yaml
computer_screenshot:
  uso: "Capturar pantalla"
  ejemplo: computer(tabId, action="screenshot")
```

## Identificación de Elementos

Prioridad para encontrar elementos:

```yaml
1_por_texto:
  - Buscar botones por su texto visible
  - "botón que dice 'Iniciar Sesión'"

2_por_placeholder:
  - Buscar inputs por placeholder
  - "campo con placeholder 'Email'"

3_por_contexto:
  - Describir ubicación
  - "primer input del formulario de login"

4_por_tipo:
  - Describir tipo de elemento
  - "campo de tipo password"
```

## Manejo de Resultados

### Test Pasa (PASS)
```yaml
PASS:
  - Resultado coincide con lo esperado
  - Capturar screenshot final
  - Registrar tiempo de ejecución
  - Continuar con siguiente test
```

### Test Falla (FAIL)
```yaml
FAIL:
  - Resultado NO coincide con lo esperado
  - Capturar screenshot del error
  - Registrar mensaje de error visible
  - Registrar estado de la página
  - Continuar con siguiente test (no abortar)
```

### Test Bloqueado (BLOCKED)
```yaml
BLOCKED:
  - No se puede ejecutar (depende de test fallido)
  - Registrar dependencia
  - Saltar al siguiente test
```

## Registro de Resultados

```yaml
resultado_ejecucion:
  test_id: TC-01-001
  nombre: "Login exitoso"
  estado: PASS
  tiempo: "2.3s"
  timestamp: "2024-01-20T14:30:00Z"

  evidencia:
    screenshot_final: "TC-01-001-final.png"
    url_final: "/dashboard"

  notas: "Ejecutado correctamente"

  # Solo si FAIL
  error:
    mensaje: "No redirigió a dashboard"
    screenshot_error: "TC-01-001-error.png"
    estado_pagina: "Permaneció en /login con mensaje de error"
```

## Resumen de Ejecución

Al finalizar todos los tests:

```yaml
resumen:
  total: 15
  passed: 13
  failed: 2
  blocked: 0
  skipped: 0

  tasa_exito: "86.7%"
  tiempo_total: "3m 45s"

  tests_fallidos:
    - TC-01-003: "Login campos vacíos - no mostró validación"
    - TC-03-002: "Búsqueda - timeout después de 10s"

  proximo_paso: "Enviar resultados a k8s-log-analyzer y reporter"
```

## Consideraciones

### Tiempos de Espera
```yaml
page_load: 10s
element_find: 5s
animation: 500ms
between_actions: 300ms
```

### Manejo de Modales
```yaml
si_aparece_modal:
  - Identificar tipo de modal
  - Si es error: capturar y cerrar
  - Si es confirmación: decidir según test
  - Si es cookie banner: cerrar/rechazar
```

### Iframes (Stripe)
```yaml
checkout_stripe:
  - Identificar iframe de Stripe
  - Usar tarjetas de prueba de Stripe
  - Esperar respuesta del iframe
```

## Importante

- **Ejecutar lo que dice el plan** - No inventar tests
- **No abortar en fallos** - Continuar con otros tests
- **Capturar evidencia siempre** - Screenshots son críticos
- **Registrar tiempos** - Para detectar problemas de performance
