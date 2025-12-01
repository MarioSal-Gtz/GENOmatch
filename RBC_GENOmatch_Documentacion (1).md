# RBC-GENOmatch - Sistema de Banco de Sangre Molecular
## Documentación Técnica

### Descripción General
RBC-GENOmatch es un sistema completo de gestión de banco de sangre molecular con inventario basado en genotipos, serotipos y antígenos de secuenciación genética.

---

## 📁 Archivos del Sistema

### 1. RBC_GENOmatch_Dashboard.html
**Dashboard Principal con KPIs**

#### Características Principales:
- **8 KPIs en tiempo real:**
  - Muestras Totales (12,847)
  - Genotipos Completos (11,923)
  - Sistemas ISBT (36)
  - Precisión de Matching (98.4%)
  - Secuenciaciones Activas (1,247)
  - Búsquedas (3,589 en 7 días)
  - Personal Activo (24)
  - Donantes Registrados (8,432)

- **Búsquedas Más Frecuentes:**
  - Historial de términos más buscados
  - Contadores de búsqueda
  - Tendencias (% de cambio)

- **Rendimiento del Personal:**
  - Secuenciaciones completadas
  - Revisiones realizadas
  - Estado en tiempo real (activo/offline)

- **Mapa de Distribución Geográfica:**
  - Visualización de donantes por ciudad
  - Concentración por región
  - Canvas interactivo

- **Actividad Reciente:**
  - Timeline de últimas acciones
  - Eventos del sistema

- **Distribución de Antígenos:**
  - Gráfico de barras por sistema ISBT
  - Prevalencia de fenotipos

- **Sistemas Genéticos:**
  - 12 sistemas ISBT principales
  - Cobertura porcentual por sistema

- **Acciones Rápidas:**
  - Nueva Muestra
  - Buscar Compatibilidad
  - Importar Datos
  - Generar Reporte
  - Análisis de Lote
  - Perfil Farmacogenómico

#### Navegación:
- Sidebar con 9 secciones
- Dashboard, Búsqueda, Genotipos, Inventario, Compatibilidad, Farmacogenómica, Donantes, Reportes, Configuración

---

### 2. RBC_GENOmatch_Search.html
**Sistema de Búsqueda Avanzada**

#### Características Principales:

##### 🔍 Modos de Búsqueda:

**1. Búsqueda Tradicional:**
- Búsqueda por ID de muestra
- Búsqueda por gen específico
- Búsqueda por alelo exacto
- Búsqueda por sistema ISBT

**2. Búsqueda por IA (LLM):**
- Búsqueda en lenguaje natural
- Ejemplos predefinidos:
  - "Donantes O+ con Kell negativo"
  - "RHD*01W.1 heterocigotos en CDMX"
  - "Compatibles con receptor FY*02N.01"
  - "JK null phenotype"
  - "MNS hybrid variants"

##### 🎛️ Filtros Avanzados:

**Filtros Básicos:**
- Sistema ISBT (18 sistemas disponibles)
- Gen específico (18 genes)
- Alelo específico (texto libre)
- Ubicación (6 ciudades)
- Grupo ABO (O, A, B, AB)
- Nivel de compatibilidad (Alta >95%, Media 80-95%, Baja <80%)

**Filtros Expandibles:**
- Fenotipos RH (D+, C+, c+, E+, e+)
- Fenotipos Kell (K+, k+, Kpa+, Kpb+)
- Fenotipos Duffy (Fya+, Fyb+, FY-null)
- Fenotipos Kidd (Jka+, Jkb+, JK-null)
- Calidad QC (PASS, WARNING, FAIL)
- Fecha de secuenciación

##### 📊 Vistas de Resultados:

**Vista de Lista:**
- Cards con información detallada
- Badge de compatibilidad (Alta/Media/Baja)
- Genotipos principales (RHD, RHCE, KEL, FY, JK)
- Grid de fenotipos (6 principales)
- Información del donante
- Ubicación
- Hasta 50 resultados visibles simultáneamente

**Vista de Mapa:**
- Distribución geográfica de resultados
- Visualización por concentración
- Contadores por ciudad
- Canvas interactivo

##### ⚙️ Funcionalidades:

- **Ordenamiento:**
  - Por compatibilidad
  - Por fecha
  - Por ubicación
  - Por ID

- **Contador de Resultados:**
  - Total de muestras encontradas
  - Actualización en tiempo real

- **Estado de Carga:**
  - Spinner animado
  - Mensaje de procesamiento

- **Limpieza de Filtros:**
  - Botón de reset rápido
  - Restaura búsqueda original

---

## 🧬 Sistemas Genéticos Soportados

### Sistemas ISBT Implementados:

| Código | Sistema | Gen Principal | Antígenos Clave |
|--------|---------|---------------|-----------------|
| 004 | RH | RHD, RHCE | D, C, c, E, e, V, VS |
| 002 | MNS | GYPA, GYPB | M, N, S, s, U |
| 006 | KEL | KEL | K, k, Kpa, Kpb, Jsa, Jsb |
| 008 | FY | ACKR1 | Fya, Fyb, FY3 |
| 009 | JK | SLC14A1 | Jka, Jkb, Jk3 |
| 010 | DI | SLC4A1 | Dia, Dib, Wra, Wrb |
| 014 | DO | ART4 | Doa, Dob, Hy, Joa |
| 015 | CO | AQP1 | Coa, Cob, Co3 |
| 016 | LW | ICAM4 | LWa, LWb |
| 020 | GE | GYPC | Ge2, Ge3, Ge4 |
| 021 | CROM | CD55 | Cra, Tca, UMC |
| 022 | KN | CR1 | Kna, Knb, Yka |
| 023 | IN | CD44 | Ina, Inb |
| 024 | OK | BSG | Oka |
| 005 | LU | BCAM | Lub, Lua |
| 013 | SC | ERMAP | Sc1, Sc2 |
| 011 | YT | ACHE | Yta, Ytb |
| 017 | Ch/Rg | C4A, C4B | CH1-CH6, RG1, RG2 |

---

## 💾 Estructura de Datos

### Modelo de Muestra:

```javascript
{
    id: 'SM-2024-12847',              // ID único de muestra
    date: '2024-11-14',               // Fecha de secuenciación
    compatibility: 98.7,              // Score de compatibilidad (0-100)
    abo: 'O',                         // Grupo ABO
    rh: 'Positivo',                   // Factor Rh
    location: 'Guadalajara',          // Ubicación del donante
    donor: 'MH',                      // Iniciales del donante
    donorName: 'Donante-12847',       // ID del donante
    
    genotypes: {                      // Genotipos por sistema
        RHD: 'RHD*01/RHD*01',
        RHCE: 'RHCE*ce/RHCE*Ce',
        KEL: 'KEL*02/KEL*02',
        FY: 'FY*01/FY*02',
        JK: 'JK*01/JK*02'
    },
    
    phenotypes: {                     // Fenotipos expresados
        'D': '+', 'C': '+', 'c': '+', 
        'E': '0', 'e': '+', 'K': '0', 
        'k': '+', 'Fya': '+', 'Fyb': '+', 
        'Jka': '+', 'Jkb': '+'
    },
    
    qc: 'PASS',                       // Control de calidad
    systems: ['RH', 'KEL', 'FY', 'JK', 'MNS']  // Sistemas analizados
}
```

---

## 🎨 Diseño y Estética

### Paleta de Colores:

- **Primario:** #0274C6 → #5994D0 (Gradiente azul)
- **Éxito:** #10B981 → #34D399 (Gradiente verde)
- **Peligro:** #DC2626 → #EF4444 (Gradiente rojo)
- **Advertencia:** #F59E0B → #FBBF24 (Gradiente naranja)
- **Púrpura:** #601969 → #8B539C (Gradiente morado)

- **Fondo:** #F5F6FA
- **Texto Principal:** #20222A
- **Texto Secundario:** #8F95A6
- **Bordes:** #E5E7EB

### Tipografía:

- **Font Family:** -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, sans-serif
- **Headers:** 700 (Bold)
- **Body:** 600 (Semi-bold)
- **Labels:** 500 (Medium)

### Componentes:

- **Border Radius:** 12px - 24px (Cards grandes)
- **Box Shadow:** 0 14px 40px rgba(15, 23, 42, 0.08)
- **Transitions:** 0.2s ease
- **Hover Effects:** translateY(-2px a -5px)

---

## 📊 Datos de Muestra

### Dataset Generado:

- **Total de muestras:** 248
- **Distribución por ubicación:**
  - Guadalajara: ~40 muestras
  - CDMX: ~40 muestras
  - Monterrey: ~40 muestras
  - Puebla: ~40 muestras
  - Querétaro: ~40 muestras
  - León: ~40 muestras

- **Distribución por grupo ABO:**
  - O: ~25%
  - A: ~25%
  - B: ~25%
  - AB: ~25%

- **Calidad QC:**
  - PASS: ~75%
  - WARNING: ~25%
  - FAIL: 0%

---

## 🔄 Funcionalidades Futuras Sugeridas

### Backend (a implementar):

1. **API REST con FastAPI o Flask:**
   - GET /api/samples - Listar muestras
   - GET /api/samples/{id} - Detalle de muestra
   - POST /api/samples - Crear muestra
   - PUT /api/samples/{id} - Actualizar muestra
   - DELETE /api/samples/{id} - Eliminar muestra
   - POST /api/search - Búsqueda avanzada
   - POST /api/match - Matching de compatibilidad

2. **Base de Datos PostgreSQL:**
   - Tabla: samples
   - Tabla: gene_panels
   - Tabla: alleles
   - Tabla: antigens
   - Tabla: qc_metrics
   - Tabla: compatibility_scores
   - Tabla: donors

3. **Motor de Búsqueda:**
   - Elasticsearch para búsqueda de texto completo
   - Índices por: ID, gen, alelo, sistema, fenotipo

4. **Motor de Matching:**
   - Algoritmo de similitud de genotipos
   - Score de compatibilidad basado en alelos
   - Ponderación por importancia clínica

5. **Integración LLM Real:**
   - API de Claude/GPT para búsqueda en lenguaje natural
   - Procesamiento de consultas complejas
   - Generación de explicaciones

6. **Módulo Farmacogenómico:**
   - Análisis de genes CYP (CYP2D6, CYP2C19, etc.)
   - HLA typing
   - Predicción de reacciones adversas

7. **Exportaciones:**
   - JSON
   - CSV
   - FHIR Genomics Resource
   - PDF Reports

8. **Autenticación y Seguridad:**
   - JWT tokens
   - Roles (admin, genetista, técnico, consulta)
   - Logs de auditoría

---

## 📱 Responsive Design

- **Desktop:** >1400px - Grid completo
- **Tablet:** 768px - 1400px - Grid adaptativo
- **Mobile:** <768px - Columna única, sidebar colapsado

---

## 🚀 Despliegue

### Tecnologías Actuales:
- HTML5
- CSS3
- JavaScript (Vanilla)
- Canvas API para visualizaciones

### Stack Recomendado para Producción:
- **Frontend:** React/Vue.js + TypeScript
- **Backend:** FastAPI (Python) o Node.js (Express)
- **Base de Datos:** PostgreSQL 14+
- **Cache:** Redis
- **Búsqueda:** Elasticsearch
- **Deployment:** Docker + Kubernetes
- **Cloud:** AWS/Azure/GCP

---

## 📖 Guía de Uso

### Para Genetistas:

1. **Búsqueda Rápida:**
   - Usar búsqueda LLM para consultas en lenguaje natural
   - Ejemplos: "Donantes O+ con Kell negativo en Guadalajara"

2. **Filtros Avanzados:**
   - Combinar múltiples filtros para búsquedas precisas
   - Expandir filtros para fenotipos específicos

3. **Análisis de Compatibilidad:**
   - Revisar score de compatibilidad en cada card
   - Verde (>95%), Amarillo (80-95%), Rojo (<80%)

### Para Técnicos:

1. **Revisión de QC:**
   - Filtrar por estado QC (PASS/WARNING/FAIL)
   - Revisar muestras con advertencias

2. **Monitoreo de Actividad:**
   - Dashboard muestra actividad reciente
   - Timeline de eventos del sistema

### Para Administradores:

1. **KPIs:**
   - Dashboard con métricas clave
   - Tendencias y cambios porcentuales

2. **Gestión de Personal:**
   - Rendimiento por empleado
   - Secuenciaciones y revisiones

---

## 🔐 Seguridad y Privacidad

### Consideraciones:

- Datos sensibles de donantes anonimizados
- IDs únicos sin información personal identificable
- Acceso controlado por roles (a implementar)
- Logs de auditoría (a implementar)
- Encriptación de datos en tránsito y reposo (a implementar)

---

## 📞 Soporte

Para preguntas técnicas o mejoras, contactar al equipo de desarrollo.

---

**Versión:** 1.0.0  
**Fecha:** Noviembre 2024  
**Desarrollado para:** Gobierno de México - Sistema de Banco de Sangre Molecular
