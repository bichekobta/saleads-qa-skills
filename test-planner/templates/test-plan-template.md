# 📋 Plan de Pruebas SaleADS

**Fecha de generación:** {{fecha}}
**Versión del plan:** {{version}}
**Ambiente target:** {{ambiente}}
**Generado por:** QA Agent (Claude)

---

## 📊 Resumen del Plan

| Métrica | Valor |
|---------|-------|
| Total de casos | {{total_casos}} |
| Casos críticos | {{criticos}} |
| Casos altos | {{altos}} |
| Casos medios | {{medios}} |
| Casos bajos | {{bajos}} |
| Tiempo estimado | {{tiempo_estimado}} |

---

## 🎯 Alcance

### Flujos Incluidos
{{#flujos_incluidos}}
- ✅ {{nombre}}
{{/flujos_incluidos}}

### Flujos Excluidos
{{#flujos_excluidos}}
- ❌ {{nombre}} - {{razon}}
{{/flujos_excluidos}}

---

## 📸 Pantallas Analizadas

| # | Screenshot | Pantalla | Elementos Identificados |
|---|------------|----------|------------------------|
{{#pantallas}}
| {{numero}} | {{archivo}} | {{nombre}} | {{elementos}} |
{{/pantallas}}

---

## 🧪 Casos de Prueba

{{#modulos}}
### Módulo: {{nombre}}

{{#tests}}
#### {{id}}: {{nombre}}

| Campo | Valor |
|-------|-------|
| **Prioridad** | {{prioridad}} |
| **Tipo** | {{tipo}} |
| **Screenshot ref** | {{screenshot}} |

**Precondiciones:**
{{#precondiciones}}
- {{.}}
{{/precondiciones}}

**Pasos:**
{{#pasos}}
{{numero}}. {{descripcion}}
{{/pasos}}

**Datos de prueba:**
```yaml
{{datos_prueba}}
```

**Resultado esperado:**
{{resultado_esperado}}

**Criterios de aceptación:**
{{#criterios}}
- [ ] {{.}}
{{/criterios}}

---

{{/tests}}
{{/modulos}}

## 🔑 Datos de Prueba Globales

### Credenciales
```yaml
usuario_test:
  email: {{test_email}}
  password: {{test_password}}

usuario_nuevo:
  email: "qa-{{timestamp}}@test.com"
  password: "QaTest2024!"
```

### Tarjetas de Prueba (Stripe)
```yaml
tarjeta_valida: "4242424242424242"
tarjeta_rechazada: "4000000000000002"
exp: "12/30"
cvc: "123"
```

### Cupones
```yaml
cupon_valido: "{{cupon_valido}}"
cupon_expirado: "{{cupon_expirado}}"
```

---

## ⚙️ Configuración de Ambiente

| Parámetro | Valor |
|-----------|-------|
| URL Base | {{url_base}} |
| API URL | {{api_url}} |
| Browser | Chrome (latest) |
| Resolución | 1920x1080 |
| Timeout por test | 30s |
| Timeout de página | 10s |

---

## ✅ Criterios de Éxito Global

- [ ] >= 95% de tests pasando
- [ ] Todos los flujos críticos funcionando
- [ ] Tiempo de carga < 3s por página
- [ ] Sin errores JavaScript en consola
- [ ] Sin errores 5xx en network

---

## 📝 Notas

{{notas}}

---

*Plan generado automáticamente basado en análisis de {{num_screenshots}} screenshots*
