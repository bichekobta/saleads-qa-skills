# 🚀 Guía de Setup - SaleADS QA Agent

## Paso 1: Estructura de Archivos

Copia la carpeta `saleads-qa-skills/` a tu máquina. La estructura es:

```
saleads-qa-skills/
├── README.md
├── qa-master/
│   └── SKILL.md              ← Orquestador principal
├── microservices-knowledge/
│   └── SKILL.md              ← Lee tu docs existente
├── flow-analyzer/
│   ├── SKILL.md              ← Analiza screenshots
│   └── screenshots/          ← AQUÍ VAN TUS SCREENSHOTS
├── test-planner/
│   ├── SKILL.md              ← Genera plan de pruebas
│   └── templates/
├── ui-tester/
│   └── SKILL.md              ← Ejecuta tests en Chrome
├── k8s-log-analyzer/
│   ├── SKILL.md              ← Analiza logs de K8s
│   └── error-patterns.json   ← Patrones de error conocidos
├── reporter/
│   ├── SKILL.md              ← Genera reportes
│   └── templates/
└── reports/                  ← Reportes generados aquí
```

---

## Paso 2: Preparar Screenshots del Flujo

### 2.1 Tomar screenshots de cada pantalla
Navega por toda tu aplicación y toma screenshots de:
- Login
- Registro
- Dashboard
- Búsqueda de anuncios
- Detalle de anuncio
- Colecciones
- Crear campaña
- Checkout/Pago
- Perfil
- Configuración
- Conexión de Meta
- Conexión de TikTok
- Cualquier otra pantalla importante

### 2.2 Nombrar los archivos
```
01-login.png
02-registro.png
03-dashboard.png
04-busqueda-anuncios.png
05-resultados-busqueda.png
06-detalle-anuncio.png
07-guardar-coleccion.png
08-mis-colecciones.png
09-crear-campana-paso1.png
10-crear-campana-paso2.png
11-checkout.png
12-confirmacion-pago.png
13-perfil.png
14-configuracion.png
15-conectar-meta.png
16-conectar-tiktok.png
```

### 2.3 Colocar en la carpeta correcta
```
saleads-qa-skills/flow-analyzer/screenshots/
```

---

## Paso 3: Configurar MCP Kubernetes

### 3.1 Opción A: Usando el MCP oficial de containers
```bash
# Descargar el binario
# https://github.com/containers/kubernetes-mcp-server/releases

# Configurar en Claude Desktop
```

### 3.2 Opción B: Usando npx
```json
{
  "mcpServers": {
    "kubernetes": {
      "command": "npx",
      "args": ["mcp-server-kubernetes"],
      "env": {
        "KUBECONFIG": "/ruta/a/tu/.kube/config"
      }
    }
  }
}
```

### 3.3 Verificar acceso
```bash
kubectl get pods -n saleads
```

---

## Paso 4: Actualizar Rutas en Skills

### 4.1 En `microservices-knowledge/SKILL.md`
Cambiar la ruta de documentación:
```
De: ~/otp/sale-ads/sa-docs/services/
A:  /tu/ruta/real/a/docs/services/
```

### 4.2 Namespace de Kubernetes
En `k8s-log-analyzer/SKILL.md`, verificar que el namespace sea correcto:
```yaml
Namespace principal: saleads  # o el que uses
```

---

## Paso 5: Configurar Cowork

### 5.1 Abrir Claude Desktop
- Click en "Cowork" en el sidebar

### 5.2 Dar acceso a carpetas
Agregar estas carpetas:
1. `/ruta/a/saleads-qa-skills` (la carpeta de skills)
2. `/ruta/a/sale-ads/sa-docs` (tu documentación existente)

### 5.3 Habilitar Claude in Chrome
Para las pruebas de UI

### 5.4 Conectar MCP Kubernetes
Verificar que aparece en la lista de MCPs

---

## Paso 6: Ejecutar el QA Agent

### Comando para QA completo:
```
Ejecutar QA completo de SaleADS en staging
```

### Comando para solo generar plan:
```
Analizar las imágenes del flujo y generar plan de pruebas para SaleADS
```

### Comando para solo ejecutar tests:
```
Ejecutar el plan de pruebas existente en staging
```

### Comando para solo revisar logs:
```
Analizar logs de Kubernetes de SaleADS de los últimos 30 minutos
```

---

## 🎯 Flujo Visual

```
┌─────────────────────────────────────────────────────────────────┐
│                    TÚ: Preparas screenshots                    │
│                         ↓                                       │
│              flow-analyzer/screenshots/                         │
│                 01-login.png                                    │
│                 02-dashboard.png                                │
│                 ...                                             │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│            CLAUDE: "Ejecutar QA completo"                      │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│  1. Lee screenshots → Entiende cada pantalla                   │
│  2. Genera plan de pruebas → Casos positivos/negativos         │
│  3. Lee docs de microservicios → Contexto de errores           │
│  4. Ejecuta tests en Chrome → Valida flujos                    │
│  5. Revisa logs K8s → Busca errores                            │
│  6. Genera reporte → reports/qa-report-{fecha}.md             │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│                   RESULTADO: Reporte completo                  │
│                                                                 │
│  ✅ 22/25 tests passed                                         │
│  ❌ 3 tests failed                                             │
│  ⚠️ 5 errores en logs                                          │
│  📋 Recomendaciones priorizadas                                │
└─────────────────────────────────────────────────────────────────┘
```

---

## 📝 Checklist de Setup

- [ ] Carpeta `saleads-qa-skills` copiada
- [ ] Screenshots tomados y nombrados correctamente
- [ ] Screenshots colocados en `flow-analyzer/screenshots/`
- [ ] MCP Kubernetes configurado y funcionando
- [ ] Rutas actualizadas en skills
- [ ] Cowork configurado con acceso a carpetas
- [ ] Claude in Chrome habilitado
- [ ] Credenciales de test disponibles
- [ ] URL de staging confirmada

---

## 🔧 Troubleshooting

### "No encuentra los screenshots"
- Verificar que están en `flow-analyzer/screenshots/`
- Verificar que tienen extensión `.png`
- Verificar nomenclatura con números

### "MCP Kubernetes no conecta"
- Verificar `kubectl get pods` funciona en terminal
- Verificar ruta del kubeconfig
- Verificar permisos del ServiceAccount

### "No puede acceder a la documentación"
- Verificar ruta en `microservices-knowledge/SKILL.md`
- Verificar que Cowork tiene acceso a esa carpeta

### "Tests UI fallan"
- Verificar que Claude in Chrome está habilitado
- Verificar URL del ambiente
- Verificar credenciales de test

---

## 📞 Siguiente Paso

Una vez configurado, el primer comando a ejecutar sería:

```
Analizar las imágenes en flow-analyzer/screenshots/ y generar 
un plan de pruebas completo para SaleADS
```

Esto te dará el plan sin ejecutar nada, para que lo revises primero.
