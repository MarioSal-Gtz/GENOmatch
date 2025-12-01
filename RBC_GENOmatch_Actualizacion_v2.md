# RBC-GENOmatch - Sistema de Búsqueda Actualizado
## Nuevas Características - Versión 2.0

---

## 🆕 Actualizaciones Principales

### 1. 🗺️ Mapa Interactivo con Leaflet

**Reemplaza:** Canvas básico  
**Nueva implementación:** Leaflet.js con OpenStreetMap

#### Características del Mapa:
- **Mapa real de México** con zoom y navegación
- **Marcadores dinámicos** que escalan según cantidad de muestras
- **Popups informativos** con:
  - Cantidad de muestras por ubicación
  - Compatibilidad promedio
  - Distribución de grupos ABO
  - Estado de calidad (PASS/WARNING/FAIL)
- **Adaptación automática** al viewport (fit bounds)
- **Coordenadas reales:**
  - Guadalajara: 20.6597, -103.3496
  - CDMX: 19.4326, -99.1332
  - Monterrey: 25.6866, -100.3161
  - Puebla: 19.0414, -98.2063
  - Querétaro: 20.5888, -100.3899
  - León: 21.1619, -101.6827

#### Uso:
```javascript
// El mapa se inicializa automáticamente al cambiar a "Vista de Mapa"
// Los marcadores se actualizan dinámicamente con los resultados filtrados
```

---

### 2. 📊 Sistema de Análisis y Reportes

**Nueva sección completa** después de los resultados de búsqueda, separada por línea divisoria.

#### Estadísticas en Tiempo Real (5 KPIs):

1. **Muestras Totales** 🧬
   - Cuenta total de resultados filtrados

2. **Alta Compatibilidad** ✓
   - Muestras con >95% de compatibilidad

3. **Ubicaciones** 📍
   - Número de ubicaciones únicas en resultados

4. **Grupo más Común** 🩸
   - Grupo ABO más frecuente en resultados

5. **Compatibilidad Promedio** 📊
   - Promedio de compatibilidad de todas las muestras

#### Gráficas Interactivas (5 Charts):

##### 1. **Distribución por Ubicación** (Doughnut Chart)
- Tipo: Gráfica de dona
- Muestra: Cantidad de muestras por ciudad
- Colores: Paleta institucional (azul, verde, morado, naranja, rojo)

##### 2. **Distribución por Grupo ABO** (Bar Chart)
- Tipo: Gráfica de barras
- Muestra: Grupos ABO con factor Rh (O+, O-, A+, etc.)
- Color: Azul institucional (#0274C6)

##### 3. **Distribución de Compatibilidad** (Pie Chart)
- Tipo: Gráfica circular
- Categorías:
  - Alta (>95%) - Verde
  - Media (80-95%) - Naranja
  - Baja (<80%) - Rojo

##### 4. **Fenotipos RH Positivos** (Horizontal Bar Chart)
- Tipo: Barras horizontales
- Muestra: D+, C+, c+, E+, e+
- Color: Morado institucional (#601969)

##### 5. **Cobertura por Sistema ISBT** (Bar Chart - Full Width)
- Tipo: Gráfica de barras (ancho completo)
- Muestra: Cantidad de muestras por sistema genético
- Sistemas: RH, KEL, FY, JK, MNS, DI, DO, CO, etc.

#### Funcionalidad de Exportación:

**Botón: "📥 Exportar Reporte"**

Genera archivo JSON con:
```json
{
  "timestamp": "2024-11-15T...",
  "totalSamples": 248,
  "filters": {
    "system": "RH",
    "gene": "RHD",
    "location": "Guadalajara",
    "abo": "O"
  },
  "statistics": {
    "highCompatibility": 89,
    "mediumCompatibility": 142,
    "lowCompatibility": 17,
    "averageCompatibility": "92.45",
    "locationDistribution": {
      "Guadalajara": 45,
      "CDMX": 38,
      ...
    },
    "aboDistribution": {
      "O": 62,
      "A": 58,
      ...
    }
  },
  "samples": [...]  // Primeras 100 muestras
}
```

Nombre de archivo: `RBC_GENOmatch_Report_YYYY-MM-DD.json`

---

### 3. 🧬 Solicitud de Nueva Secuenciación

**Nuevo botón prominente** al final de la página de búsqueda.

#### Diseño:
```
┌─────────────────────────────────────────────┐
│          🔬 [Icono 64px]                    │
│                                             │
│    ¿No encuentras lo que buscas?            │
│                                             │
│  Si no has encontrado una muestra          │
│  compatible con tus requisitos, puedes     │
│  solicitar una nueva secuenciación.        │
│                                             │
│  [🧬 Solicitar Nueva Secuenciación]         │
└─────────────────────────────────────────────┘
```

#### Modal de Solicitud:

**Campos del formulario:**

1. **ID del Paciente / Receptor*** (Obligatorio)
   - Formato: P-2024-XXXXX
   - Campo de texto

2. **Sistemas ISBT Requeridos*** (Obligatorio)
   - Ejemplo: RH, KEL, FY, JK
   - Campo de texto

3. **Alelos Específicos Buscados** (Opcional)
   - Ejemplo: RHD*01W.1, KEL*02
   - Campo de texto

4. **Fenotipos Deseados** (Opcional)
   - Ejemplo: D+, K-, Fya+
   - Campo de texto

5. **Prioridad** (Obligatorio)
   - Opciones:
     - Normal
     - Alta
     - Urgente
   - Selector

6. **Observaciones Adicionales** (Opcional)
   - Área de texto multilínea
   - Para detalles adicionales

7. **Solicitante*** (Obligatorio)
   - Nombre completo del médico/genetista
   - Campo de texto

**Botones:**
- **Cancelar** - Cierra el modal sin enviar
- **Enviar Solicitud** - Valida y envía la solicitud

#### Proceso de Envío:

1. Validación de campos obligatorios
2. Generación de ID de seguimiento: `SEQ-2024-XXXXX`
3. Mensaje de éxito:
   ```
   ✓ Solicitud enviada exitosamente. 
     ID de seguimiento: SEQ-2024-12345
   ```
4. Auto-cierre del modal después de 3 segundos
5. Datos enviados a consola (para integración backend):

```javascript
{
  patientId: "P-2024-12847",
  requiredSystems: "RH, KEL, FY, JK",
  specificAlleles: "RHD*01W.1, KEL*02",
  desiredPhenotypes: "D+, K-, Fya+",
  priority: "urgent",
  observations: "Paciente con anticuerpos irregulares...",
  requester: "Dr. José González",
  timestamp: "2024-11-15T22:30:00.000Z"
}
```

---

## 🔄 Flujo de Trabajo Actualizado

### Búsqueda Completa:

1. **Búsqueda Inicial**
   - LLM o Tradicional
   - Aplicar filtros básicos/avanzados

2. **Visualización de Resultados**
   - Vista de Lista (cards detallados)
   - Vista de Mapa (Leaflet interactivo)
   - Ordenamiento dinámico

3. **Análisis de Resultados**
   - Estadísticas en tiempo real (5 KPIs)
   - 5 gráficas interactivas
   - Botón de exportación

4. **Acción Alternativa**
   - Si no encuentra resultados satisfactorios
   - Botón "Solicitar Nueva Secuenciación"
   - Formulario completo con validación

---

## 📦 Dependencias Externas

### Leaflet.js v1.9.4
```html
<!-- CSS -->
<link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css" />

<!-- JavaScript -->
<script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>
```

**Características usadas:**
- Mapa base (L.map)
- Tile Layer (OpenStreetMap)
- Marcadores personalizados (L.divIcon)
- Popups informativos
- Layer Groups
- Fit Bounds automático

### Chart.js v4.4.0
```html
<script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.0/dist/chart.umd.js"></script>
```

**Tipos de gráficas:**
- Doughnut (Dona)
- Bar (Barras verticales)
- Horizontal Bar (Barras horizontales)
- Pie (Circular)

---

## 🎨 Nuevos Estilos CSS

### Sección de Reportes:
- `.reports-divider` - Línea divisoria con texto
- `.reports-section` - Container principal
- `.stats-overview` - Grid de estadísticas
- `.stat-box` - Card individual de KPI
- `.charts-grid` - Grid de gráficas (2 columnas, responsive)
- `.chart-card` - Card de gráfica
- `.full-width-chart` - Gráfica de ancho completo

### Modal de Secuenciación:
- `.modal` - Overlay con backdrop blur
- `.modal-content` - Container del modal
- `.form-group` - Grupo de campo de formulario
- `.form-input` / `.form-textarea` - Campos de entrada
- `.alert-success` - Mensaje de éxito

### Botón de Solicitud:
- `.no-results-section` - Container
- `.request-sequencing-btn` - Botón principal (gradiente rojo)

---

## 🚀 Mejoras de Rendimiento

1. **Destrucción de gráficas:**
   - Las instancias de Chart.js se destruyen antes de recrearse
   - Evita memory leaks

2. **Lazy loading del mapa:**
   - Leaflet se inicializa solo al cambiar a vista de mapa
   - `map.invalidateSize()` para correcto renderizado

3. **Actualización selectiva:**
   - Las gráficas solo se actualizan cuando cambian los datos filtrados
   - No se recalculan en cada interacción

4. **Exportación limitada:**
   - Solo se exportan las primeras 100 muestras
   - Previene archivos JSON excesivamente grandes

---

## 📱 Responsive Design Actualizado

### Desktop (>1400px):
- 2 columnas en charts-grid
- Gráficas a 450px mínimo

### Tablet (768px - 1400px):
- 1 columna en charts-grid
- Gráficas a ancho completo

### Mobile (<768px):
- Todas las secciones en columna única
- Modal ocupa 90% del ancho
- Botones de ancho completo

---

## 🔌 Integración Backend (Recomendado)

### Endpoints Sugeridos:

#### POST /api/sequencing-request
```json
{
  "patientId": "P-2024-12847",
  "requiredSystems": ["RH", "KEL", "FY", "JK"],
  "specificAlleles": ["RHD*01W.1", "KEL*02"],
  "desiredPhenotypes": ["D+", "K-", "Fya+"],
  "priority": "urgent",
  "observations": "Texto libre...",
  "requester": "Dr. José González"
}
```

**Response:**
```json
{
  "success": true,
  "requestId": "SEQ-2024-12345",
  "estimatedTime": "72 hours",
  "status": "pending"
}
```

#### GET /api/reports/export
```
Query params:
- filters: JSON encoded
- format: json|csv|pdf
```

**Response:** Archivo descargable

---

## ✅ Checklist de Funcionalidades

- [x] Mapa Leaflet interactivo
- [x] 5 KPIs en tiempo real
- [x] 5 gráficas con Chart.js
- [x] Exportación de reportes JSON
- [x] Modal de solicitud de secuenciación
- [x] Validación de formulario
- [x] Generación de ID de seguimiento
- [x] Actualización dinámica de estadísticas
- [x] Responsive design completo
- [x] Cierre de modal con overlay click
- [x] Animaciones y transiciones suaves

---

## 🐛 Notas de Depuración

### Console.log útiles:
```javascript
// Ver datos de solicitud
console.log('Solicitud de secuenciación:', data);

// Ver datos de reporte
console.log('Reporte exportado:', report);
```

### Problemas Comunes:

1. **Mapa no se muestra:**
   - Verificar que Leaflet CSS esté cargado
   - Llamar `map.invalidateSize()` después del cambio de vista

2. **Gráficas superpuestas:**
   - Destruir instancia anterior: `charts.location.destroy()`
   - Verificar que el canvas existe

3. **Modal no se cierra:**
   - Verificar event listener en overlay
   - Función `closeSequencingModal()` debe remover clase 'active'

---

## 📖 Ejemplos de Uso

### Caso 1: Búsqueda y Análisis
```
1. Buscar: "Donantes O+ con Kell negativo"
2. Filtrar por ubicación: Guadalajara
3. Ver estadísticas: 45 muestras, 89% compatibilidad promedio
4. Analizar gráficas de distribución
5. Exportar reporte para documentación
```

### Caso 2: Solicitud de Secuenciación
```
1. Buscar paciente específico sin resultados
2. Click en "Solicitar Nueva Secuenciación"
3. Llenar formulario:
   - Paciente: P-2024-12847
   - Sistemas: RH, KEL, FY, JK
   - Alelos: RHD*01W.1
   - Prioridad: Urgente
4. Enviar solicitud
5. Obtener ID: SEQ-2024-12345
```

---

## 🔮 Futuras Mejoras Sugeridas

1. **Backend Real:**
   - API REST para solicitudes
   - Base de datos para tracking
   - Notificaciones por email

2. **Gráficas Adicionales:**
   - Timeline de secuenciaciones
   - Heatmap de compatibilidad
   - Tendencias temporales

3. **Exportación Avanzada:**
   - Formato PDF con gráficas
   - CSV para Excel
   - FHIR para interoperabilidad

4. **Dashboard de Seguimiento:**
   - Estado de solicitudes
   - Progreso de secuenciación
   - Notificaciones en tiempo real

---

**Versión:** 2.0.0  
**Fecha de Actualización:** Noviembre 2024  
**Cambios Principales:** Leaflet, Chart.js, Sistema de Reportes, Solicitud de Secuenciación
