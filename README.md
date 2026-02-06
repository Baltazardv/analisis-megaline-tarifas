# 📱 Análisis Estadístico de Tarifas Megaline: Optimización de Ingresos

![Python](https://img.shields.io/badge/Python-3.9+-blue.svg)
![Pandas](https://img.shields.io/badge/Pandas-2.0+-green.svg)
![SciPy](https://img.shields.io/badge/SciPy-Stats-orange.svg)
![Status](https://img.shields.io/badge/Status-Completed-success.svg)

## 🎯 Problema de Negocio

Megaline, operador de telecomunicaciones, ofrece dos tarifas de prepago: **Surf** y **Ultimate**. El departamento comercial requiere determinar **cuál tarifa genera más ingresos** para optimizar la asignación del presupuesto publicitario de 2019.

El análisis procesa datos de **500 clientes** durante 2018, evaluando **318,611 registros** de uso (137,735 llamadas + 76,051 mensajes + 104,825 sesiones de internet) y comparando ingresos mediante **pruebas estadísticas de hipótesis** con 95% de confianza.

## 📊 Datasets

El proyecto analiza **5 datasets relacionados** con datos de telecomunicaciones:

### Estructura de Datos

| Dataset | Registros | Columnas | Descripción |
|---------|-----------|----------|-------------|
| **Users** | 500 | 8 | Información de clientes y tarifas |
| **Calls** | 137,735 | 4 | Registro detallado de llamadas |
| **Messages** | 76,051 | 3 | Historial de mensajes SMS |
| **Internet** | 104,825 | 4 | Consumo de datos móviles |
| **Plans** | 2 | 8 | Especificaciones de tarifas |

**Total de registros procesados**: **318,611**

### Diccionario de Datos

**megaline_users.csv**
- `user_id`: ID único del usuario
- `first_name`, `last_name`: Nombre del cliente
- `age`: Edad del cliente (18-75 años)
- `city`: Ciudad de residencia
- `reg_date`: Fecha de registro en la plataforma
- `churn_date`: Fecha de cancelación (NULL si activo)
- `plan`: Tarifa contratada (Surf/Ultimate)

**megaline_calls.csv**
- `id`: ID único de la llamada
- `user_id`: ID del usuario
- `call_date`: Fecha y hora de la llamada
- `duration`: Duración en minutos (redondeada hacia arriba)

**megaline_messages.csv**
- `id`: ID único del mensaje
- `user_id`: ID del usuario
- `message_date`: Fecha del mensaje

**megaline_internet.csv**
- `id`: ID único de la sesión
- `user_id`: ID del usuario
- `session_date`: Fecha de la sesión
- `mb_used`: Megabytes consumidos (convertidos a GB)

**megaline_plans.csv**
- `plan_name`: Nombre del plan (Surf/Ultimate)
- `usd_monthly_fee`: Tarifa mensual base ($20 Surf, $70 Ultimate)
- `minutes_included`: Minutos incluidos (500 Surf, 3000 Ultimate)
- `messages_included`: Mensajes incluidos (50 Surf, 1000 Ultimate)
- `mb_per_month_included`: MB incluidos (15,360 Surf, 30,720 Ultimate)
- `usd_per_minute`: Costo por minuto excedente ($0.03)
- `usd_per_message`: Costo por mensaje excedente ($0.03)
- `usd_per_gb`: Costo por GB excedente ($10)

## 🛠️ Stack Tecnológico

- **Python 3.9+**: Lenguaje de programación
- **Pandas**: Manipulación y agregación de datos temporales
- **NumPy**: Operaciones matemáticas y redondeos
- **Matplotlib**: Visualización de distribuciones
- **Seaborn**: Gráficos estadísticos (boxplots, histogramas)
- **SciPy**: Pruebas de hipótesis (t-test de Student bilateral)
- **Math**: Funciones de redondeo (ceil)
- **Jupyter Notebook**: Documentación interactiva

## 📈 Pasos Clave del Proyecto

1. **Carga de 5 Datasets Relacionados**: Importación y validación de 318,611 registros
2. **Preprocesamiento Completo**: Conversión de fechas, manejo de nulos, redondeo de consumos
3. **Agregación Mensual por Usuario**: Cálculo de uso total (minutos, SMS, MB) por mes
4. **Cálculo de Ingresos**: Tarifa base + cargos por excedentes según límites del plan
5. **Análisis Exploratorio**: Distribuciones de uso, perfiles demográficos, patrones de consumo
6. **Pruebas de Hipótesis**: Validación estadística con t-test bilateral (α = 0.05)
7. **Visualizaciones**: Boxplots, histogramas y gráficos de distribución

## ✅ Características del Análisis

✅ **Procesamiento de 318,611 registros** de uso telefónico  
✅ **Cálculo preciso de ingresos** considerando excedentes por minuto, mensaje y MB  
✅ **Redondeo hacia arriba** (ceiling) de llamadas parciales y consumo de datos  
✅ **Validación estadística** con pruebas t de Student (p < 0.0001)  
✅ **Análisis multidimensional**: Uso, ingresos, demografía y geografía  
✅ **Comparación de 2 tarifas**: Surf (básica, $20/mes) vs Ultimate (premium, $70/mes)  
✅ **Segmentación regional**: NY-NJ vs resto de regiones (diferencia significativa detectada)  

## 📊 Resultados del Análisis

### 🧹 Preprocesamiento Aplicado

**Dimensiones Procesadas:**
- 137,735 llamadas telefónicas
- 76,051 mensajes de texto
- 104,825 sesiones de internet
- 500 usuarios únicos
- 12 meses de datos (2018)

**Conversiones de Tipo:**
- Fechas convertidas a `datetime` para análisis temporal
- Duración de llamadas: Redondeo hacia arriba (ceil) a enteros
- Consumo de internet: Conversión a GB con redondeo hacia arriba

**Valores Ausentes:**
- `churn_date`: Valores NULL mantenidos (indican usuarios activos)
- Sin valores ausentes críticos en otros datasets

**Duplicados:**
- 0 duplicados exactos encontrados en los 5 datasets

### 📱 Distribución de Usuarios por Tarifa

| Tarifa | Usuarios | % del Total |
|--------|----------|-------------|
| **Surf** | 339 | 67.8% |
| **Ultimate** | 161 | 32.2% |

**Hallazgo clave**: La tarifa Surf concentra **2/3 de la base de clientes**, lo que la convierte en el plan mayoritario a pesar de ser la opción básica de $20/mes.

### 👥 Perfil Demográfico

**Por Tarifa:**
- **Surf**: Edad promedio **44 años**
- **Ultimate**: Edad promedio **46 años**
- **Rango global**: 18 a 75 años

**Insight**: Ambas tarifas atraen perfiles demográficos similares en edad, sin segmentación generacional clara.

### 📞 Patrones de Uso Promedio Mensual

#### Tarifa Surf

| Métrica | Promedio | Límite Incluido | Estado |
|---------|----------|-----------------|--------|
| **Minutos** | 436.5 | 500 | ✅ Dentro |
| **Mensajes** | 32.4 | 50 | ✅ Dentro |
| **MB** | 16,717 | 15,360 (15 GB) | ⚠️ **Excede +1,357 MB** |

#### Tarifa Ultimate

| Métrica | Promedio | Límite Incluido | Estado |
|---------|----------|-----------------|--------|
| **Minutos** | 435.2 | 3,000 | ✅ Dentro |
| **Mensajes** | 38.6 | 1,000 | ✅ Dentro |
| **MB** | 17,395 | 30,720 (30 GB) | ✅ Dentro |

**Hallazgo crítico**: El consumo promedio es **sorprendentemente similar** entre tarifas (~437 minutos, ~35 mensajes, ~17 GB), pero los usuarios de Surf **frecuentemente exceden** el límite de datos móviles, generando cargos adicionales significativos.

### 💰 Análisis de Ingresos

#### Ingresos Mensuales Promedio

| Tarifa | Ingreso Promedio | Mediana | Desviación Estándar |
|--------|------------------|---------|---------------------|
| **Surf** | **$60.71** | $40.00 | $55.38 |
| **Ultimate** | **$72.31** | $70.00 | $11.40 |

**Diferencia**: Ultimate genera **$11.60 más** por usuario (+19.1%)

**Hallazgos clave:**
- 💵 **Ultimate tiene ingresos 19.1% mayores** por usuario
- 📊 **Surf tiene altísima variabilidad** (desv. est. $55.38) debido a excedentes impredecibles
- 🎯 **Ultimate es predecible** (desv. est. $11.40) con ingresos estables cerca de la tarifa base de $70
- 📈 **Mediana de Surf es $40** (tarifa base $20 + ~$20 en excedentes típicos)

#### Análisis de Excedentes

| Tarifa | % con Excedentes | Ingreso Extra Promedio | Composición |
|--------|------------------|------------------------|-------------|
| **Surf** | **72%** | **$40.55** | Base $20 (33%) + Excedentes $40.55 (67%) |
| **Ultimate** | **6%** | **$2.30** | Base $70 (97%) + Excedentes $2.30 (3%) |

**Hallazgo crítico**: 
- 🔥 **72% de usuarios Surf generan cargos por excedentes** (principalmente datos móviles al exceder 15 GB)
- 💰 Los excedentes representan **$40.55 adicionales** en Surf (67% del ingreso total promedio)
- ✅ Solo **6% de usuarios Ultimate exceden** los límites generosos de 30 GB
- 📊 **Surf es modelo de ingresos híbrido**: Base fija + Variable impredecible
- 🎯 **Ultimate es modelo predecible**: 97% ingresos de tarifa base

### 🔬 Pruebas de Hipótesis Estadísticas

#### Hipótesis 1: Surf vs Ultimate (Ingresos)

**Planteamiento:**
- **H₀**: No hay diferencia significativa en ingresos promedio entre tarifas
- **H₁**: Existe diferencia significativa en ingresos promedio

**Parámetros:**
- Nivel de significancia (α): **0.05**
- Prueba: **t-test de Student bilateral**

**Resultados:**
- **Estadístico t**: -7.9521
- **Valor p**: 0.0000 (p < 0.0001)
- **Decisión**: ✅ **SE RECHAZA H₀**

**Conclusión**: Existe **evidencia estadísticamente muy significativa** (p < 0.0001) de que Ultimate genera **ingresos promedio superiores** a Surf. La diferencia de $11.60 por usuario NO es producto del azar, sino una diferencia real y consistente.

**Interpretación de negocio**: Con 99.99% de confianza, Ultimate es más rentable por usuario. Esta diferencia justifica **inversión publicitaria adicional** en promocionar Ultimate.

#### Hipótesis 2: NY-NJ vs Otras Regiones (Ingresos)

**Planteamiento:**
- **H₀**: No hay diferencia significativa en ingresos entre usuarios de NY-NJ y otras regiones
- **H₁**: Existe diferencia significativa por región

**Parámetros:**
- Nivel de significancia (α): **0.05**
- Prueba: **t-test de Student bilateral**

**Resultados:**
- **Estadístico t**: -2.1309
- **Valor p**: 0.0335 (p < 0.05)
- **Decisión**: ✅ **SE RECHAZA H₀**

**Conclusión**: Existe **evidencia estadísticamente significativa** (p = 0.0335) de que los usuarios de NY-NJ generan **ingresos diferentes** al resto de regiones.

**Interpretación de negocio**: La ubicación geográfica (NY-NJ específicamente) **SÍ es un factor diferenciador** en la generación de ingresos. Esto sugiere que campañas publicitarias **regionalizadas** para NY-NJ podrían ser beneficiosas. Posibles causas: mayor costo de vida, mayor uso de datos móviles en áreas urbanas densas, o diferentes patrones de consumo.

### 📊 Métricas Globales

- **Total usuarios analizados**: 500
- **Total llamadas procesadas**: 137,735
- **Total mensajes analizados**: 76,051
- **Total sesiones de internet**: 104,825
- **Registros totales**: 318,611
- **Período de análisis**: Enero - Diciembre 2018 (12 meses)
- **Tarifas evaluadas**: 2 (Surf, Ultimate)
- **Regiones analizadas**: NY-NJ vs Resto de USA
- **Métodos estadísticos**: Pruebas t de Student bilaterales (α = 0.05)

## 💡 Insights de Negocio y Recomendaciones

### 1. 💎 Ultimate es Significativamente Más Rentable

**Hallazgo:** Ultimate genera $72.31 vs $60.71 de Surf (+19.1%), diferencia estadísticamente significativa (p < 0.0001)

**Recomendación:**
- **Incrementar presupuesto publicitario en Ultimate en 30-50%**
- **Target prioritario**: Usuarios de alto consumo de datos (>15 GB mensuales)
- **Mensajes clave**: 
  - "30 GB sin límites ni sorpresas"
  - "Predecibilidad total: $70/mes fijos"
  - "Ahorra hasta $40 en cargos por excedentes"
- **Impacto estimado**: Si 15% de usuarios Surf (51) migran a Ultimate → +$11.60 x 51 = **+$7,038/año por cliente migrado**

### 2. 🎯 Surf Depende Críticamente de Excedentes (67% del Ingreso)

**Hallazgo:** 72% de usuarios Surf generan $40.55 extra (67% del ingreso total), principalmente por datos móviles

**Recomendación:**
- **NO eliminar Surf**: Es un "profit center" disfrazado de plan económico
- **Mantener como plan ancla** para capturar segmento sensible a precio ($20 base atractivo)
- **Comunicación transparente**: Advertir proactivamente sobre límite de 15 GB para reducir churn por facturas inesperadas
- **A/B Test**: 
  - Variante A: Mantener actual ($20 base + excedentes)
  - Variante B: $25/mes con 20 GB incluidos (reducir excedentes pero aumentar base)
  - Métrica: CLV (Customer Lifetime Value) y churn rate
- **Sistema de alertas**: SMS/email al alcanzar 80% del límite de datos

### 3. 🔄 Oportunidad Masiva de Upsell: Surf → Ultimate

**Hallazgo:** Uso similar (~437 min, ~35 SMS, ~17 GB), pero Surf excede límites frecuentemente

**Recomendación:**
- **Segmento objetivo**: 244 usuarios (72% de 339 Surf) con excedentes recurrentes
- **Propuesta de valor cuantificada**: 
  - "Pagas $60.71 promedio con Surf (factura impredecible)"
  - "Por solo $11.60 más al mes, Ultimate te da certeza: siempre $70, sin sorpresas"
  - "30 GB vs 15 GB = tranquilidad total"
- **Campaña automática**: Email/SMS/in-app tras 2do mes consecutivo con excedentes >$30
- **Conversión conservadora 20%**: 49 usuarios → **+$11.60 x 49 x 12 = +$6,821/año**
- **Incentivo temporal**: "Prueba Ultimate 1 mes gratis si migras ahora"

### 4. 📍 Segmentación Regional Requerida: NY-NJ es Diferente

**Hallazgo:** NY-NJ genera ingresos significativamente diferentes (p = 0.0335)

**Recomendación:**
- **Investigación adicional**: ¿NY-NJ genera MÁS o MENOS ingresos? (el estadístico t negativo sugiere menos)
- **Hipótesis a validar**:
  - Mayor competencia en NY-NJ → clientes más sensibles a precio → más Surf que Ultimate
  - Patrones urbanos diferentes → más uso de WiFi público → menos consumo de datos móviles
- **Acción inmediata**: Analizar distribución Surf/Ultimate en NY-NJ vs otras regiones
- **Si NY-NJ genera menos**: Campaña agresiva de promoción Ultimate en esa región
- **Si NY-NJ genera más**: Replicar estrategias de NY-NJ en otras ciudades densas (LA, Chicago, SF)

### 5. 🎲 Gestión del Riesgo de Variabilidad

**Hallazgo:** Surf tiene desviación estándar de $55.38 vs $11.40 de Ultimate (4.8x más volátil)

**Recomendación:**
- **Para CFO/Finanzas**: 
  - Ultimate proporciona **ingresos predecibles** para forecasting preciso
  - Surf introduce **volatilidad** pero con upside potencial
- **Para gestión de riesgo**: 
  - Mix óptimo: 50% Surf / 50% Ultimate balancea estabilidad y upside
  - Actualmente: 68% Surf / 32% Ultimate → **demasiado volátil**
  - Meta: Migrar gradualmente hacia 50/50
- **Para pricing**: 
  - Surf como "freemium" con upgrade natural a Ultimate
  - Gamificación: "Ya superaste 15 GB 3 meses seguidos, ¿quieres la tranquilidad de 30 GB?"

### 6. 💳 Optimización de Límites y Nuevo Plan Intermedio

**Hallazgo:** Consumo promedio muy similar (~437 min, ~35 SMS, ~17 GB) entre ambas tarifas

**Recomendación:**
- **Surf ajustado**: Aumentar límite de datos a 20 GB manteniendo $20/mes
  - Costo marginal bajo para Megaline (infraestructura ya existe)
  - Reduce frustración del cliente
  - Disminuye churn por facturas inesperadas
  - Mantiene modelo de excedentes pero con menos frecuencia
- **Ultimate**: Límites actuales (3,000 min, 1,000 SMS, 30 GB) son óptimos
- **NUEVO PLAN "Plus"**: Capturar segmento medio
  - $45/mes
  - 1,000 minutos, 200 SMS, 25 GB
  - Target: Usuarios Surf con excedentes ocasionales (no recurrentes)
  - Posicionamiento: "Más que Surf, menos que Ultimate, justo lo que necesitas"

### 7. 📈 Estrategia de Pricing Dinámica

**Hallazgo:** El 72% de usuarios Surf subestiman su consumo de datos

**Recomendación:**
- **Calculadora de plan óptimo**: 
  - En app/web: "Ingresa tu uso promedio mensual"
  - Muestra: "Con tu consumo, pagarías $X en Surf vs $Y en Ultimate"
  - Guía decisión informada
- **Alertas proactivas de ahorro**:
  - Al usuario que pagó >$65 en Surf 2 meses seguidos: "¿Sabías que Ultimate te costaría solo $5 más?"
- **Plan "a medida"**: Permitir personalización
  - Usuario elige: X minutos, Y SMS, Z GB
  - Precio calculado dinámicamente
  - Aumenta satisfacción y reduce churn

## 🚀 Cómo Replicar el Proyecto

### Requisitos
```bash
Python 3.9+
pandas>=2.0.0
numpy>=1.24.0
matplotlib>=3.7.0
seaborn>=0.12.0
scipy>=1.10.0
```

### Instalación
```bash
# Clonar repositorio
git clone https://github.com/Baltazardv/analisis-megaline-tarifas.git
cd analisis-megaline-tarifas

# Instalar dependencias
pip install pandas numpy matplotlib seaborn scipy

# Abrir notebook
jupyter notebook proyecto_5_megaline_limpio.ipynb
```

### Estructura de Archivos
```
analisis-megaline-tarifas/
├── README.md
├── proyecto_5_megaline_limpio.ipynb
└── datasets/
    ├── megaline_users.csv
    ├── megaline_calls.csv
    ├── megaline_messages.csv
    ├── megaline_internet.csv
    └── megaline_plans.csv
```

### Ejecución
1. Asegúrate de tener los 5 CSV en la carpeta `datasets/`
2. Ejecuta todas las celdas secuencialmente
3. Los resultados incluyen:
   - Estadísticas descriptivas por tarifa
   - Gráficos de distribución de uso e ingresos
   - Resultados de pruebas de hipótesis con valores p < 0.0001

## 🎯 Próximos Pasos

Este análisis establece fundamentos para:

1. **Análisis de NY-NJ**: Profundizar en por qué genera ingresos diferentes (más/menos usuarios Premium, consumo diferente, etc.)
2. **Modelado Predictivo de Churn**: Predecir qué usuarios Surf cancelarán por facturación inesperada
3. **Sistema de Recomendación de Planes**: ML para sugerir tarifa óptima basado en historial de uso individual
4. **Análisis de Cohortes**: Lifetime Value (LTV) por tarifa y fecha de registro
5. **Optimización Dinámica de Precios**: Ajustar límites y tarifas según elasticidad precio-demanda
6. **Segmentación Avanzada**: Clustering de usuarios por patrones de uso (heavy users, light users, etc.)
7. **Dashboard Ejecutivo**: Monitoreo en tiempo real de KPIs por tarifa, región y segmento
8. **A/B Testing**: Evaluar nuevas estructuras de pricing (ej: Surf $25 con 20 GB vs actual)

## 💻 Habilidades Demostradas

- **Análisis Estadístico Avanzado**: Pruebas de hipótesis, interpretación de valores p (p < 0.0001), estadísticos t
- **Pandas Avanzado**: Agregaciones temporales, merge de 5 datasets (318,611 registros), cálculos condicionales complejos
- **Cálculo de Ingresos**: Lógica de negocio compleja con tarifas base + excedentes variables
- **Visualización**: Boxplots, histogramas con seaborn y matplotlib para comunicar distribuciones
- **Pensamiento Analítico**: Traducción de hallazgos estadísticos en 7 recomendaciones accionables cuantificadas
- **Comunicación de Resultados**: Documentación profesional con impacto de negocio medible
- **SciPy**: Implementación correcta de t-tests bilaterales y validación de supuestos estadísticos
- **Manipulación de Datos Temporales**: Agregaciones mensuales, conversión de fechas, rolling calculations
- **Business Acumen**: Comprensión profunda de modelos de negocio SaaS/telco (base + variable)

---

**📚 Proyecto desarrollado como parte del Bootcamp de Data Analytics en TripleTen**

**👨‍💻 Autor**: Baltazar Dimayuga  
**📧 Contacto**: [baltazardv13@gmail.com](mailto:baltazardv13@gmail.com)  
**💼 LinkedIn**: [linkedin.com/in/baltazar-dimayuga](https://linkedin.com/in/baltazar-dimayuga)  
**🐙 GitHub**: [github.com/Baltazardv](https://github.com/Baltazardv)
