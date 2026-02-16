---
name: saleads-qa-master
description: >
  Orquestador principal de QA para SaleADS. Coordina análisis visual de flujos,
  generación dinámica de planes de prueba, ejecución de tests UI y análisis de logs.
  TRIGGERS: "ejecutar QA", "probar SaleADS", "QA completo", "correr pruebas",
  "testear la aplicación", "verificar el sistema".
---

# SaleADS QA Master - Orquestador Dinámico

## Concepto Central

Este agente de QA es **completamente dinámico**. No tiene casos de prueba predefinidos.
El plan de pruebas se genera analizando las imágenes en `flow-analyzer/screenshots/`.

```
IMÁGENES → ANÁLISIS VISUAL → PLAN DINÁMICO → EJECUCIÓN → LOGS → REPORTE
```

## Flujo de Ejecución

### Comando: "Ejecutar QA completo de SaleADS"

```yaml
fase_1_analisis:
  skill: flow-analyzer
  accion: |
    1. Leer TODAS las imágenes en flow-analyzer/screenshots/
    2. Ordenarlas por número de prefijo (01-, 02-, 03-...)
    3. Analizar visualmente cada imagen
    4. Identificar: pantalla, elementos, acciones posibles
    5. Construir mapa de navegación del sistema
  output: Mapa visual completo del sistema

fase_2_plan:
  skill: test-planner
  accion: |
    1. Recibir el mapa visual de fase_1
    2. Para CADA pantalla identificada, generar casos de prueba
    3. Incluir: happy path, negativos, edge cases
    4. El plan se genera basado en lo que SE VE, no en templates
  output: Plan de pruebas dinámico

fase_3_contexto:
  skill: microservices-knowledge
  accion: |
    1. Leer documentación de la carpeta configurada
    2. Extraer: servicios, endpoints, errores conocidos
    3. Proveer contexto para correlación de errores
  output: Conocimiento de backend

fase_4_ejecucion:
  skill: ui-tester
  accion: |
    1. Recibir el plan dinámico de fase_2
    2. Ejecutar CADA caso de prueba en Chrome
    3. Capturar screenshots de evidencia
    4. Registrar resultados: PASS/FAIL
  output: Resultados de ejecución

fase_5_logs:
  skill: k8s-log-analyzer
  accion: |
    1. Obtener logs del período de pruebas
    2. Buscar errores y warnings
    3. Correlacionar con tests fallidos
  output: Análisis de logs

fase_6_reporte:
  skill: reporter
  accion: |
    1. Compilar SOLO lo que se probó
    2. Incluir SOLO los resultados reales
    3. Generar reporte dinámico
  output: Reporte final
```

## Comandos Disponibles

| Comando | Fases | Descripción |
|---------|-------|-------------|
| "QA completo" | 1-6 | Ejecuta todo el ciclo |
| "Analizar flujo" | 1 | Solo analiza imágenes |
| "Generar plan" | 1-2 | Analiza y crea plan |
| "Ejecutar tests" | 4 | Ejecuta plan existente |
| "Revisar logs" | 5 | Solo análisis de K8s |
| "Probar [flujo]" | 1-6 parcial | Solo un flujo específico |

## Configuración de Ambiente

```yaml
staging:
  url: https://staging.saleads.io
  usar_para: Pruebas completas

production:
  url: https://app.saleads.io
  usar_para: Solo smoke tests
```

## Criterios de Éxito

Los criterios se evalúan dinámicamente basados en lo que se probó:

```python
# Se calcula después de ejecutar
tasa_exito = tests_pasados / tests_ejecutados
estado = "APROBADO" if tasa_exito >= 0.95 and errores_criticos == 0 else "ATENCIÓN"
```

## Importante

- **NO hay plan predefinido** - Se genera de las imágenes
- **NO hay módulos fijos** - Se detectan de las pantallas
- **El reporte refleja SOLO lo probado** - No es un template
- Las imágenes DETERMINAN qué se prueba
