---
name: saleads-flow-analyzer
description: >
  Analiza visualmente screenshots del flujo de SaleADS para entender el sistema.
  Lee imágenes en orden numérico, identifica elementos UI, acciones y genera
  mapa de navegación. TRIGGERS: "analizar flujo", "ver imágenes", "entender pantallas",
  "mapear sistema", "analizar screenshots".
---

# SaleADS Flow Analyzer - Análisis Visual Dinámico

## Propósito

Leer y analizar visualmente las imágenes del flujo de la aplicación para:
1. Entender qué pantallas existen
2. Identificar elementos interactivos en cada una
3. Determinar el flujo de navegación
4. Alimentar al test-planner con información real

## Ubicación de Screenshots

```
saleads-qa-skills/flow-analyzer/screenshots/
```

### Nomenclatura Requerida

```
{número}-{descripción}.png

Ejemplos:
01-login.png
02-registro.png
03-dashboard.png
04-busqueda.png
...
```

El número determina el ORDEN del flujo.

## Proceso de Análisis

### Paso 1: Listar Imágenes

```bash
# Obtener todas las imágenes ordenadas
ls -1 screenshots/*.png | sort -V
```

### Paso 2: Analizar Cada Imagen

Para CADA imagen, usar la herramienta Read para verla y extraer:

```yaml
imagen: "01-login.png"
analisis:
  tipo_pantalla: "Formulario de autenticación"
  url_probable: "/login"

  elementos_entrada:
    - tipo: input
      proposito: email
      placeholder_visible: "Email o usuario"
      requerido: true
    - tipo: input
      proposito: password
      placeholder_visible: "Contraseña"
      requerido: true

  elementos_accion:
    - tipo: boton
      texto: "Iniciar Sesión"
      accion_probable: submit_login
      es_primario: true
    - tipo: link
      texto: "¿Olvidaste tu contraseña?"
      destino_probable: "/forgot-password"
    - tipo: link
      texto: "Crear cuenta"
      destino_probable: "/register"

  elementos_visuales:
    - logo
    - checkbox "Recordarme"

  validaciones_visibles:
    - "Formato de email"
    - "Contraseña requerida"

  navegacion:
    viene_de: null  # Es la primera pantalla
    puede_ir_a:
      - "/dashboard" (login exitoso)
      - "/register" (crear cuenta)
      - "/forgot-password" (recuperar)
```

### Paso 3: Construir Mapa de Flujo

Después de analizar todas las imágenes, construir el mapa:

```
01-login ──────────────────┐
    │                      │
    ▼                      ▼
02-registro            03-dashboard
    │                      │
    ▼                      ├──► 04-busqueda
03-dashboard               │         │
                           │         ▼
                           │    05-resultados
                           │         │
                           ▼         ▼
                      06-perfil  07-detalle-anuncio
```

### Paso 4: Identificar Flujos Críticos

Basado en las pantallas encontradas, identificar flujos:

```yaml
flujos_detectados:
  - nombre: "Autenticación"
    pantallas: [01, 02]
    prioridad: CRITICA

  - nombre: "Búsqueda de Anuncios"
    pantallas: [04, 05, 07]
    prioridad: ALTA

  # Los flujos se DETECTAN de las imágenes, no se asumen
```

## Output del Análisis

El análisis genera un documento estructurado que será usado por test-planner:

```yaml
analisis_flujo:
  fecha: "{timestamp}"
  total_pantallas: {n}

  pantallas:
    - orden: 1
      imagen: "01-login.png"
      tipo: "login"
      elementos: [...]
      navegacion: [...]

    - orden: 2
      imagen: "02-registro.png"
      tipo: "registro"
      elementos: [...]
      navegacion: [...]

  mapa_navegacion:
    # Diagrama de cómo se conectan las pantallas

  flujos_identificados:
    # Lista de flujos detectados

  puntos_criticos:
    # Elementos que requieren testing especial
```

## Elementos a Identificar

### Por Tipo de Pantalla

**Login/Auth:**
- Campos de credenciales
- Botón de submit
- Links de registro/recuperación
- Opciones de OAuth (Google, etc.)

**Formularios:**
- Todos los inputs
- Validaciones visibles
- Botones de acción
- Mensajes de error visibles

**Listados/Búsqueda:**
- Campo de búsqueda
- Filtros
- Paginación
- Cards/items de resultado

**Detalles:**
- Información mostrada
- Acciones disponibles (editar, eliminar, guardar)
- Navegación de regreso

**Checkout/Pagos:**
- Resumen de compra
- Campos de pago
- Cupones
- Botón de confirmar

## Importante

- Analizar SOLO lo que se VE en las imágenes
- No asumir pantallas que no están en screenshots
- El orden numérico define el flujo principal
- Si una pantalla no tiene número, no está en el flujo principal
