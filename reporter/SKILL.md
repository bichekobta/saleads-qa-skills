---
name: saleads-qa-reporter
description: >
  Genera reportes dinámicos de QA compilando SOLO los resultados reales de las
  pruebas ejecutadas. No usa templates fijos - el reporte refleja exactamente
  lo que se probó. TRIGGERS: "generar reporte", "crear informe", "compilar resultados",
  "resumen de QA".
---

# SaleADS QA Reporter - Reportes Dinámicos

## Concepto Central

El reporte se genera basándose en:
1. Las pantallas que se analizaron (flow-analyzer)
2. Los casos que se generaron (test-planner)
3. Los resultados reales (ui-tester)
4. Los errores encontrados (k8s-log-analyzer)

**NO es un template fijo** - El contenido depende de lo que se probó.

## Entradas Requeridas

```yaml
desde_flow_analyzer:
  - Lista de pantallas analizadas
  - Mapa de navegación

desde_test_planner:
  - Plan de pruebas generado
  - Total de casos por módulo

desde_ui_tester:
  - Resultados de cada test (PASS/FAIL)
  - Screenshots capturados
  - Tiempos de ejecución

desde_k8s_log_analyzer:
  - Estado de pods
  - Errores encontrados
  - Correlaciones con tests
```

## Estructura del Reporte

```markdown
# Reporte QA - SaleADS
Fecha: {fecha_ejecucion}
Ambiente: {staging/production}

## Resumen Ejecutivo

### Estado: {APROBADO | ATENCIÓN | CRÍTICO}

| Métrica | Valor |
|---------|-------|
| Pantallas analizadas | {n} |
| Tests generados | {n} |
| Tests ejecutados | {n} |
| Tests pasados | {n} ({%}) |
| Tests fallidos | {n} |
| Errores en logs | {n} |

### Veredicto
{Resumen de 2-3 oraciones basado en los resultados reales}

---

## Pantallas Probadas

{Lista de pantallas que SE ANALIZARON - no un template fijo}

| # | Pantalla | Tests | Pasados | Fallidos |
|---|----------|-------|---------|----------|
| 1 | {nombre de imagen} | {n} | {n} | {n} |
| 2 | {nombre de imagen} | {n} | {n} | {n} |
...

---

## Resultados por Pantalla

### {nombre-de-la-pantalla-1}

| Test ID | Nombre | Resultado | Tiempo |
|---------|--------|-----------|--------|
| {id} | {nombre} | {PASS/FAIL} | {tiempo} |
...

### {nombre-de-la-pantalla-2}
...

---

## Tests Fallidos - Detalle

{SOLO si hay tests fallidos - sino omitir esta sección}

### {test_id}: {nombre_test}
- **Resultado esperado:** {lo que se esperaba}
- **Resultado actual:** {lo que pasó}
- **Screenshot:** {nombre_archivo}
- **Error relacionado en logs:** {si existe correlación}

---

## Análisis de Logs

### Estado de Pods
{Tabla con el estado REAL de los pods}

### Errores Encontrados
{Lista de errores REALES encontrados - si no hay, indicar "Sin errores"}

### Correlaciones
{Mapeo entre tests fallidos y errores de backend}

---

## Recomendaciones

{Generadas basándose en los problemas REALES encontrados}

### Crítico
{Solo si hay problemas críticos}

### Alto
{Solo si hay problemas altos}

### Medio
{Solo si hay problemas medios}

---

## Conclusión

{Basada en los resultados reales, no un template}

**¿Listo para deploy?** {SÍ / NO / CON RESERVAS}

Razón: {Explicación basada en los datos}
```

## Reglas de Generación

### Estado General

```python
def calcular_estado(resultados, errores_logs):
    tasa_exito = resultados.passed / resultados.total
    errores_criticos = contar_criticos(errores_logs)

    if errores_criticos > 0 or tasa_exito < 0.80:
        return "CRÍTICO"
    elif tasa_exito < 0.95 or errores_logs > 5:
        return "ATENCIÓN"
    else:
        return "APROBADO"
```

### Secciones Condicionales

```yaml
incluir_seccion_fallidos:
  condicion: tests_fallidos > 0
  sino: omitir

incluir_seccion_errores_logs:
  condicion: errores_encontrados > 0
  sino: "Sin errores en logs"

incluir_recomendaciones:
  condicion: hay_problemas
  sino: "Sistema funcionando correctamente"
```

### Veredicto Dinámico

```yaml
si_todo_ok:
  veredicto: |
    Todas las pruebas pasaron exitosamente.
    No se encontraron errores en los logs.
    El sistema está listo para producción.

si_fallos_menores:
  veredicto: |
    La mayoría de tests pasaron ({n}/{total}).
    Se encontraron {n} issues menores que requieren atención.
    Se recomienda revisar antes de deploy.

si_problemas_criticos:
  veredicto: |
    Se encontraron problemas críticos que bloquean el deploy.
    {n} tests fallaron en flujos críticos.
    Requiere corrección inmediata.
```

## Ubicación del Reporte

```
reports/qa-report-{YYYY-MM-DD-HH-mm}.md
```

## Formato Alternativo: JSON

Para integración con otros sistemas:

```json
{
  "fecha": "2024-01-20T14:45:00Z",
  "estado": "ATENCION",
  "metricas": {
    "pantallas_analizadas": 8,
    "tests_total": 24,
    "tests_passed": 21,
    "tests_failed": 3,
    "tasa_exito": 87.5
  },
  "tests_fallidos": [...],
  "errores_logs": [...],
  "recomendaciones": [...]
}
```

## Importante

- **Reportar SOLO lo probado** - No incluir módulos no testeados
- **Sin secciones vacías** - Si no hay datos, omitir sección
- **Veredicto basado en datos** - No opiniones subjetivas
- **Evidencia incluida** - Referencias a screenshots
- **Accionable** - Recomendaciones claras y específicas
