---
name: saleads-test-planner
description: >
  Genera planes de prueba DINÁMICOS basados en el análisis visual de screenshots.
  No usa templates fijos - crea casos de prueba específicos para cada elemento
  identificado en las imágenes. TRIGGERS: "generar plan", "crear casos de prueba",
  "planificar tests", "qué probar".
---

# SaleADS Test Planner - Generación Dinámica

## Concepto Central

Este skill NO tiene casos de prueba predefinidos.
El plan se genera basándose en lo que flow-analyzer identificó en las imágenes.

```
ANÁLISIS VISUAL → CASOS DE PRUEBA ESPECÍFICOS
```

## Proceso de Generación

### Entrada Requerida

Recibe del flow-analyzer:
- Lista de pantallas identificadas
- Elementos de cada pantalla
- Mapa de navegación
- Flujos detectados

### Generación de Casos

Para CADA pantalla analizada, generar casos de prueba:

```yaml
# Ejemplo: Si flow-analyzer encontró una pantalla de login con:
# - Input de email
# - Input de password
# - Botón "Iniciar Sesión"
# - Link "Crear cuenta"

pantalla: "01-login.png"
casos_generados:

  # Happy Path (siempre generar uno)
  - id: TC-01-001
    nombre: "Login exitoso con credenciales válidas"
    tipo: HAPPY_PATH
    prioridad: CRITICA
    pasos:
      - Navegar a la pantalla de login
      - Ingresar email válido en el campo de email
      - Ingresar password válido en el campo de password
      - Click en "Iniciar Sesión"
    resultado_esperado: "Usuario accede al sistema"

  # Negativos (uno por cada input encontrado)
  - id: TC-01-002
    nombre: "Login con email inválido"
    tipo: NEGATIVO
    prioridad: ALTA
    pasos:
      - Navegar a la pantalla de login
      - Ingresar "emailsinformato" en campo de email
      - Ingresar password válido
      - Click en "Iniciar Sesión"
    resultado_esperado: "Muestra error de validación"

  - id: TC-01-003
    nombre: "Login con password incorrecto"
    tipo: NEGATIVO
    prioridad: ALTA
    pasos:
      - Navegar a la pantalla de login
      - Ingresar email válido
      - Ingresar "passwordincorrecto"
      - Click en "Iniciar Sesión"
    resultado_esperado: "Muestra error de credenciales"

  - id: TC-01-004
    nombre: "Login con campos vacíos"
    tipo: NEGATIVO
    prioridad: MEDIA
    pasos:
      - Navegar a la pantalla de login
      - Click en "Iniciar Sesión" sin llenar campos
    resultado_esperado: "Muestra errores de campos requeridos"

  # Navegación (por cada link encontrado)
  - id: TC-01-005
    nombre: "Navegar a registro desde login"
    tipo: NAVEGACION
    prioridad: MEDIA
    pasos:
      - Navegar a la pantalla de login
      - Click en "Crear cuenta"
    resultado_esperado: "Navega a pantalla de registro"
```

## Reglas de Generación

### Por Tipo de Elemento

**Input de texto:**
```yaml
generar:
  - Test con valor válido
  - Test con valor vacío
  - Test con valor inválido (si aplica formato)
  - Test con caracteres especiales
```

**Input de password:**
```yaml
generar:
  - Test con password válido
  - Test con password vacío
  - Test con password incorrecto
```

**Botón de submit:**
```yaml
generar:
  - Test de submit exitoso
  - Test de submit con datos inválidos
  - Test de doble click (evitar duplicados)
```

**Dropdown/Select:**
```yaml
generar:
  - Test seleccionando cada opción visible
  - Test con opción por defecto
```

**Links de navegación:**
```yaml
generar:
  - Test de navegación por cada link
```

### Por Tipo de Pantalla

**Pantalla de Login:**
- Happy path de login
- Login con credenciales inválidas
- Campos vacíos
- Formato de email
- Navegación a registro/recuperar

**Pantalla de Registro:**
- Happy path de registro
- Email ya existente
- Passwords no coinciden
- Validaciones de campos
- Términos y condiciones

**Pantalla de Búsqueda:**
- Búsqueda con resultados
- Búsqueda sin resultados
- Búsqueda con caracteres especiales
- Aplicar/quitar filtros
- Paginación

**Pantalla de Checkout:**
- Pago exitoso (con tarjeta de prueba)
- Tarjeta rechazada
- Cupón válido/inválido
- Verificar totales

## Formato del Plan de Pruebas

```yaml
plan_pruebas:
  generado: "{timestamp}"
  basado_en: "{n} pantallas analizadas"

  resumen:
    total_casos: {n}
    criticos: {n}
    altos: {n}
    medios: {n}
    bajos: {n}

  casos_por_pantalla:
    "01-login.png":
      - TC-01-001: Login exitoso
      - TC-01-002: Email inválido
      - TC-01-003: Password incorrecto
      ...

    "02-registro.png":
      - TC-02-001: Registro exitoso
      - TC-02-002: Email duplicado
      ...

  orden_ejecucion:
    # Ordenados por dependencia y prioridad
    1: TC-01-001  # Login primero (necesario para otros)
    2: TC-01-002
    3: TC-01-003
    ...

  datos_prueba:
    # Generados según lo que se necesita probar
    email_valido: "qa-test@saleads.io"
    email_invalido: "emailsinformato"
    password_valido: "Test123!"
    password_invalido: "wrong"
```

## Priorización

```yaml
CRITICA:
  - Login/autenticación
  - Pagos
  - Datos de usuario

ALTA:
  - Funcionalidades principales detectadas
  - Formularios de creación

MEDIA:
  - Navegación
  - Filtros y búsqueda

BAJA:
  - Edge cases
  - UI/UX
```

## Importante

- **NO copiar templates** - Generar casos específicos para lo encontrado
- **El ID refleja la pantalla** - TC-{número_pantalla}-{secuencia}
- **Solo probar lo visible** - No asumir funcionalidades
- **Priorizar por criticidad del negocio**
