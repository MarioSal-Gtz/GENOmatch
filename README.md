# RBC-GENOmatch v2.0

Sistema completo de gestión de banco de sangre molecular con inventario basado en genotipos, serotipos y antígenos de secuenciación genética.

## 🧬 Descripción

GENOmatch es una plataforma web para la gestión y búsqueda inteligente de muestras de sangre basada en análisis genómico. Permite búsquedas por IA usando lenguaje natural, visualización geográfica de donantes, y análisis detallado de compatibilidad sanguínea a nivel molecular.

## ✨ Características Principales

### 🤖 Búsqueda Inteligente por IA
- Usa lenguaje natural: "Donantes O+ con Kell negativo en CDMX"
- Interpretación automática de consultas complejas
- Búsqueda tradicional por ID, alelo, gen o sistema

### 🗺️ Visualización Geográfica Interactiva
- Mapa con Leaflet.js + OpenStreetMap
- Marcadores escalables por cantidad de muestras
- Popups con estadísticas por ubicación
- Cobertura en 6 ciudades de México

### 📊 Dashboard y Análisis
- 8 KPIs en tiempo real
- 5 gráficas interactivas (Chart.js)
- Exportación de reportes en JSON
- Historial de búsquedas frecuentes

### 🧬 Solicitud de Secuenciación
- Modal completo con formulario validado
- Generación automática de ID de seguimiento
- Niveles de prioridad (Normal/Alta/Urgente)
- Sistema de observaciones y notas

## 📦 Contenido del Repositorio

```
GENOmatch/
├── RBC_GENOmatch_Dashboard.html       # Dashboard principal
├── RBC_GENOmatch_Search (1).html     # Búsqueda avanzada v2.0
├── RBC_GENOmatch_Tasks.html          # Gestión de tareas
├── RBC_GENOmatch_Completo.html       # Vista consolidada
├── Expediente_GENOmatch.html         # Expediente del proyecto
├── expediente_con_tareas_y_listas.html
├── RBC_GENOmatch_Documentacion (1).md # Documentación técnica
├── RBC_GENOmatch_Actualizacion_v2.md  # Changelog v2.0
├── RESUMEN_COMPLETO.md                # Resumen implementación
├── README (1).md                      # README anterior
├── 1.png                              # Assets
└── README.md                          # Este archivo
```

## 🚀 Inicio Rápido

### Opción 1: Abrir Directamente
```bash
# Clonar el repositorio
git clone https://github.com/MarioSal-Gtz/GENOmatch.git
cd GENOmatch

# Abrir en navegador
open RBC_GENOmatch_Dashboard.html
```

### Opción 2: Servidor Local
```bash
# Con Python 3
python -m http.server 8000

# Visitar en navegador
http://localhost:8000/RBC_GENOmatch_Dashboard.html
```

### Opción 3: Live Server (VSCode)
```bash
# Instalar extensión "Live Server"
# Click derecho en archivo HTML > "Open with Live Server"
```

## 🔍 Sistemas Genéticos Soportados

El sistema maneja **18 sistemas ISBT** completos:

| Sistema | ISBT | Gen Principal | Ejemplos de Antígenos |
|---------|------|---------------|----------------------|
| RH | 004 | RHD, RHCE | D, C, c, E, e, V, VS |
| MNS | 002 | GYPA, GYPB | M, N, S, s, U |
| KEL | 006 | KEL | K, k, Kpa, Kpb, Jsa, Jsb |
| FY (Duffy) | 008 | ACKR1 | Fya, Fyb, FY3 |
| JK (Kidd) | 009 | SLC14A1 | Jka, Jkb, Jk3 |
| DI (Diego) | 010 | SLC4A1 | Dia, Dib, Wra, Wrb |
| DO (Dombrock) | 014 | ART4 | Doa, Dob, Hy, Joa |
| CO (Colton) | 015 | AQP1 | Coa, Cob, Co3 |
| LU (Lutheran) | 005 | BCAM | Lua, Lub |
| +9 sistemas más... | | | |

## 💡 Ejemplos de Uso

### Búsqueda por IA
```
Usuario escribe: "Donantes O+ con Kell negativo en Guadalajara"

Sistema interpreta:
- Grupo ABO: O+
- Fenotipo KEL: K-
- Ubicación: Guadalajara

Resultados: 12 muestras compatibles
```

### Búsqueda Tradicional
```
Buscar por ID: SM-2024-12847
Buscar por Alelo: RHD*01W.1
Buscar por Gen: KEL
Buscar por Sistema: RH
```

### Filtros Avanzados
```
Filtros Básicos:
✓ Sistema ISBT: RH
✓ Gen: RHD
✓ Ubicación: CDMX
✓ Grupo ABO: O+

Filtros Avanzados:
✓ Fenotipos RH: D+, C+
✓ Calidad: PASS
✓ Fecha: 2024-01-01 a 2024-12-31
```

## 📊 Características del Dashboard

### KPIs en Tiempo Real
- Total de muestras disponibles
- Muestras con compatibilidad alta (>95%)
- Ubicaciones activas
- Grupo ABO más común
- Promedio de compatibilidad

### Gráficas Interactivas
1. **Distribución por Ubicación** (Doughnut)
2. **Distribución por Grupo ABO** (Bar)
3. **Nivel de Compatibilidad** (Pie)
4. **Fenotipos RH** (Horizontal Bar)
5. **Cobertura ISBT** (Bar)

### Exportación de Datos
- Formato JSON estructurado
- Incluye todos los resultados filtrados
- Timestamp automático
- Nombre de archivo descriptivo

## 🧬 Datos de Muestra

El sistema incluye **248 muestras sintéticas** con:

- IDs únicos: `SM-2024-XXXXX`
- Genotipos completos: RHD, RHCE, KEL, FY, JK
- Fenotipos expresados
- Score de compatibilidad (0-100%)
- Control de calidad (PASS/WARNING/FAIL)
- Ubicaciones: 6 ciudades principales de México

## 🛠️ Tecnologías Utilizadas

### Frontend
- **HTML5** + **CSS3** (Grid, Flexbox)
- **JavaScript** (Vanilla, ES6+)
- **Leaflet.js 1.9.4** (Mapas interactivos)
- **Chart.js 4.4.0** (Gráficas)
- **OpenStreetMap** (Tiles de mapa)

### Diseño
- Responsive Design (Mobile, Tablet, Desktop)
- Tema moderno con azules y verdes
- Sidebar navegable
- Modals y overlays
- Animaciones CSS

## 🎯 Casos de Uso

### 1. Búsqueda de Donante Compatible
```
Escenario: Paciente con múltiples anticuerpos anti-K, anti-Fya
Acción: Buscar "donantes Kell negativo Duffy a negativo"
Resultado: Lista de donantes compatibles con scores >95%
```

### 2. Análisis de Inventario
```
Escenario: Revisar distribución geográfica de grupo AB-
Acción: Filtrar por AB-, ver en mapa
Resultado: Visualización de ciudades con mayor disponibilidad
```

### 3. Solicitar Nueva Secuenciación
```
Escenario: No hay donantes compatibles disponibles
Acción: Click en "Solicitar Nueva Secuenciación"
Resultado: Formulario con ID SEQ-2024-XXXXX para seguimiento
```

## 📱 Compatibilidad

| Navegador | Versión Mínima | Estado |
|-----------|----------------|--------|
| Chrome | 90+ | ✅ Completo |
| Firefox | 88+ | ✅ Completo |
| Safari | 14+ | ✅ Completo |
| Edge | 90+ | ✅ Completo |
| Opera | 76+ | ✅ Completo |

## 🔄 Roadmap

### Versión 2.0 (Actual) ✅
- [x] Mapa interactivo Leaflet
- [x] Gráficas Chart.js
- [x] Sistema de solicitud de secuenciación
- [x] Exportación de reportes

### Versión 3.0 (Planeada)
- [ ] Backend con FastAPI/Flask
- [ ] Base de datos PostgreSQL
- [ ] Integración LLM real (Claude/GPT-4)
- [ ] Autenticación y roles de usuario
- [ ] API REST completa
- [ ] Logs de auditoría

### Versión 4.0 (Futuro)
- [ ] Módulo farmacogenómico (CYP450, HLA)
- [ ] Exportación formato FHIR
- [ ] Notificaciones por email/SMS
- [ ] Dashboard de seguimiento de solicitudes
- [ ] App móvil (React Native)

## 📚 Documentación Adicional

- **[RBC_GENOmatch_Documentacion (1).md](RBC_GENOmatch_Documentacion%20(1).md)**: Documentación técnica completa
- **[RBC_GENOmatch_Actualizacion_v2.md](RBC_GENOmatch_Actualizacion_v2.md)**: Changelog versión 2.0
- **[RESUMEN_COMPLETO.md](RESUMEN_COMPLETO.md)**: Resumen de implementación
- **[README (1).md](README%20(1).md)**: README anterior (referencia)

## 🤝 Contribuir

Las contribuciones son bienvenidas. Por favor:

1. Fork el proyecto
2. Crea una rama (`git checkout -b feature/NuevaCaracteristica`)
3. Commit tus cambios (`git commit -m 'Agregar nueva característica'`)
4. Push a la rama (`git push origin feature/NuevaCaracteristica`)
5. Abre un Pull Request

## 📄 Licencia

Este proyecto es parte del sistema de Banco de Sangre Molecular.

Uso restringido para fines del proyecto.

## 📞 Contacto y Soporte

Para consultas técnicas o reportar problemas, abrir un issue en GitHub.

## 🏥 Créditos

**Desarrollado para:** Sistema de Banco de Sangre Molecular - Gobierno de México
**Versión:** 2.0.0
**Última actualización:** Noviembre 2024

---

🧬 **GENOmatch** - Compatibilidad sanguínea a nivel molecular
