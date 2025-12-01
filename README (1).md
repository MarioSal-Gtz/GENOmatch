# RBC-GENOmatch - Sistema de Banco de Sangre Molecular

## 🧬 Descripción

Sistema completo de gestión de banco de sangre molecular con inventario basado en genotipos, serotipos y antígenos de secuenciación genética.

**Versión 2.0** - Ahora con Leaflet, gráficas interactivas y sistema de solicitud de secuenciación.

## 📁 Archivos Incluidos

1. **RBC_GENOmatch_Dashboard.html** - Dashboard principal con KPIs
2. **RBC_GENOmatch_Search.html** - Sistema de búsqueda avanzada v2.0 ⭐ ACTUALIZADO
3. **RBC_GENOmatch_Documentacion.md** - Documentación técnica completa
4. **RBC_GENOmatch_Actualizacion_v2.md** - Changelog y nuevas características ⭐ NUEVO

## 🆕 Novedades Versión 2.0

### 🗺️ Mapa Interactivo con Leaflet
- Reemplaza canvas básico con **Leaflet.js + OpenStreetMap**
- Marcadores dinámicos que escalan por cantidad
- Popups informativos con estadísticas
- Zoom y navegación completa
- Coordenadas reales de ciudades mexicanas

### 📊 Sistema de Análisis y Reportes
- **5 KPIs en tiempo real:** Total, Compatibilidad, Ubicaciones, Grupo ABO, Promedio
- **5 Gráficas interactivas (Chart.js):**
  - Distribución por Ubicación (Doughnut)
  - Distribución por Grupo ABO (Bar)
  - Compatibilidad (Pie)
  - Fenotipos RH (Horizontal Bar)
  - Cobertura ISBT (Bar - Full Width)
- **Exportación de reportes** en formato JSON
- Actualización automática con filtros

### 🧬 Solicitud de Nueva Secuenciación
- **Botón prominente:** "¿No encuentras lo que buscas?"
- **Modal completo** con formulario validado
- **Campos:**
  - ID Paciente
  - Sistemas ISBT requeridos
  - Alelos específicos
  - Fenotipos deseados
  - Nivel de prioridad (Normal/Alta/Urgente)
  - Observaciones
  - Solicitante
- **Generación automática** de ID de seguimiento
- **Confirmación visual** al enviar

## 🚀 Inicio Rápido

### Opción 1: Uso Local
1. Descargar los archivos HTML
2. Abrir `RBC_GENOmatch_Dashboard.html` en el navegador
3. Navegar a través del menú lateral

### Opción 2: Servidor Local
```bash
# Python 3
python -m http.server 8000

# Luego visitar:
http://localhost:8000/RBC_GENOmatch_Dashboard.html
```

## 🔍 Características Principales

### Dashboard
- 8 KPIs en tiempo real
- Historial de búsquedas frecuentes
- Rendimiento del personal
- Mapa de distribución de donantes
- Actividad reciente
- Gráficos de distribución de antígenos

### Búsqueda Avanzada

#### 🤖 Búsqueda por IA (LLM)
Usa lenguaje natural para buscar:
- "Donantes O+ con Kell negativo"
- "RHD*01W.1 heterocigotos en CDMX"
- "Compatibles con receptor FY*02N.01"

#### 🔍 Búsqueda Tradicional
Busca por:
- ID de muestra: `SM-2024-12847`
- Alelo específico: `RHD*01W.1`
- Gen: `KEL`
- Sistema: `RH`

#### 🎛️ Filtros Disponibles

**Básicos:**
- 18 Sistemas ISBT (RH, MNS, KEL, FY, JK, etc.)
- 18 Genes específicos
- Alelos personalizados
- 6 Ubicaciones (Guadalajara, CDMX, Monterrey, etc.)
- Grupos ABO (O, A, B, AB)
- Compatibilidad (Alta/Media/Baja)

**Avanzados:**
- Fenotipos RH (D+, C+, c+, E+, e+)
- Fenotipos Kell (K+, k+, Kpa+, Kpb+)
- Fenotipos Duffy (Fya+, Fyb+, FY-null)
- Fenotipos Kidd (Jka+, Jkb+, JK-null)
- Calidad QC (PASS/WARNING/FAIL)
- Fecha de secuenciación

### 📊 Vistas de Resultados

- **Vista de Lista:** Cards detallados con genotipos y fenotipos
- **Vista de Mapa:** Distribución geográfica interactiva

## 🧬 Sistemas Genéticos Soportados

| Sistema | Código ISBT | Gen | Antígenos |
|---------|-------------|-----|-----------|
| RH | 004 | RHD, RHCE | D, C, c, E, e, V, VS |
| MNS | 002 | GYPA, GYPB | M, N, S, s, U |
| KEL | 006 | KEL | K, k, Kpa, Kpb, Jsa, Jsb |
| FY (Duffy) | 008 | ACKR1 | Fya, Fyb, FY3 |
| JK (Kidd) | 009 | SLC14A1 | Jka, Jkb, Jk3 |
| DI (Diego) | 010 | SLC4A1 | Dia, Dib, Wra, Wrb |
| DO (Dombrock) | 014 | ART4 | Doa, Dob, Hy, Joa |
| CO (Colton) | 015 | AQP1 | Coa, Cob, Co3 |
| LW | 016 | ICAM4 | LWa, LWb |
| GE (Gerbich) | 020 | GYPC | Ge2, Ge3, Ge4 |
| CROM (Cromer) | 021 | CD55 | Cra, Tca, UMC |
| KN (Knops) | 022 | CR1 | Kna, Knb, Yka |
| IN (Indian) | 023 | CD44 | Ina, Inb |
| OK | 024 | BSG | Oka |
| LU (Lutheran) | 005 | BCAM | Lub, Lua |
| SC (Scianna) | 013 | ERMAP | Sc1, Sc2 |
| YT (Cartwright) | 011 | ACHE | Yta, Ytb |
| Ch/Rg | 017 | C4A, C4B | CH1-CH6, RG1, RG2 |

## 💡 Ejemplos de Uso

### Búsqueda Básica
```
1. Ir a "Búsqueda de Muestras"
2. Seleccionar modo "Búsqueda por IA"
3. Escribir: "Donantes O+ con Kell negativo en Guadalajara"
4. Clic en "Buscar"
```

### Filtrado Avanzado
```
1. Seleccionar Sistema ISBT: "RH"
2. Seleccionar Gen: "RHD"
3. Ubicación: "CDMX"
4. Expandir filtros avanzados
5. Marcar: "D+" y "C+"
6. Los resultados se actualizan automáticamente
```

### Vista de Mapa
```
1. Realizar búsqueda
2. Clic en "Vista de Mapa"
3. Ver distribución geográfica
4. Círculos más grandes = mayor cantidad de muestras
```

## 📊 Datos de Muestra

El sistema incluye 248 muestras de ejemplo distribuidas en:
- Guadalajara
- Ciudad de México
- Monterrey
- Puebla
- Querétaro
- León

Cada muestra incluye:
- ID único
- Genotipos completos (RHD, RHCE, KEL, FY, JK)
- Fenotipos expresados
- Score de compatibilidad
- Control de calidad
- Ubicación del donante

## 🎨 Compatibilidad de Navegadores

✅ Chrome/Edge (Recomendado)
✅ Firefox
✅ Safari
✅ Opera

## 📱 Responsive Design

- **Desktop:** Experiencia completa
- **Tablet:** Grid adaptativo
- **Mobile:** Navegación optimizada

## 🎯 Cómo Usar las Nuevas Características

### Mapa Interactivo
```
1. Realizar búsqueda o aplicar filtros
2. Cambiar a "Vista de Mapa"
3. Hacer zoom con scroll o botones +/-
4. Click en marcadores para ver detalles
5. Los marcadores se actualizan con cada filtro
```

### Análisis de Resultados
```
1. Realizar búsqueda
2. Scroll hacia abajo después de resultados
3. Ver estadísticas en tiempo real (5 KPIs)
4. Analizar 5 gráficas interactivas
5. Click en "Exportar Reporte" para descargar JSON
```

### Solicitar Secuenciación
```
1. Si no encuentras lo que buscas
2. Scroll hasta el final de la página
3. Click en "🧬 Solicitar Nueva Secuenciación"
4. Llenar formulario completo:
   - ID del paciente (requerido)
   - Sistemas ISBT necesarios (requerido)
   - Alelos específicos (opcional)
   - Fenotipos deseados (opcional)
   - Nivel de prioridad
   - Observaciones adicionales
   - Nombre del solicitante (requerido)
5. Click en "Enviar Solicitud"
6. Guardar ID de seguimiento (SEQ-2024-XXXXX)
```

## 📊 Ejemplos de Gráficas

Las gráficas se generan automáticamente basadas en los resultados filtrados:

- **Ubicación:** Muestra distribución geográfica de muestras
- **ABO:** Grupos sanguíneos con factor Rh
- **Compatibilidad:** Alta (>95%), Media (80-95%), Baja (<80%)
- **Fenotipos RH:** D+, C+, c+, E+, e+
- **Sistemas:** Cobertura de todos los sistemas ISBT

## 🔄 Próximas Funcionalidades

- [x] ~~Mapa interactivo con Leaflet~~ ✅ **IMPLEMENTADO v2.0**
- [x] ~~Gráficas con Chart.js~~ ✅ **IMPLEMENTADO v2.0**
- [x] ~~Sistema de solicitud de secuenciación~~ ✅ **IMPLEMENTADO v2.0**
- [x] ~~Exportación de reportes JSON~~ ✅ **IMPLEMENTADO v2.0**
- [ ] Backend con API REST (FastAPI/Flask)
- [ ] Base de datos PostgreSQL
- [ ] Integración LLM real (Claude/GPT)
- [ ] Módulo farmacogenómico (CYP, HLA)
- [ ] Exportación FHIR
- [ ] Autenticación y roles
- [ ] Logs de auditoría
- [ ] Notificaciones por email
- [ ] Dashboard de seguimiento de solicitudes

## 📦 Dependencias Externas

### Leaflet.js v1.9.4
```html
<link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css" />
<script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>
```

### Chart.js v4.4.0
```html
<script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.0/dist/chart.umd.js"></script>
```

## 📞 Contacto

Para soporte técnico o consultas, contactar al equipo de desarrollo.

---

**Versión:** 2.0.0  
**Última actualización:** Noviembre 2024  
**Cambios principales v2.0:**
- ✅ Mapa Leaflet interactivo con OpenStreetMap
- ✅ 5 gráficas interactivas con Chart.js
- ✅ Sistema completo de análisis y reportes
- ✅ Modal de solicitud de secuenciación
- ✅ Exportación de reportes JSON

**Desarrollado para:** Sistema de Banco de Sangre Molecular - Gobierno de México
