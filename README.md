# 🛒 Análisis de Pedidos de Instacart: Patrones de Compra de Comestibles

![Python](https://img.shields.io/badge/Python-3.9+-blue.svg)
![Pandas](https://img.shields.io/badge/Pandas-2.0+-green.svg)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange.svg)
![Status](https://img.shields.io/badge/Status-Completed-success.svg)

## 🎯 Problema de Negocio

Instacart, plataforma líder de entrega de comestibles, requiere entender los patrones de comportamiento de compra de sus usuarios para optimizar inventario, mejorar recomendaciones y personalizar estrategias de marketing. El análisis procesa 4.5M+ transacciones de productos para identificar productos clave, tendencias temporales y oportunidades de crecimiento.

## 📊 Datasets

El proyecto analiza **5 datasets relacionados** con un total de **5.6M+ registros**:

### Dimensiones de los Datos

| Dataset | Registros | Columnas | Descripción |
|---------|-----------|----------|-------------|
| **Orders** | 478,952 | 6 | Información de pedidos y usuarios |
| **Products** | 49,694 | 4 | Catálogo de productos |
| **Order Products** | 4,545,007 | 4 | Productos por pedido (tabla de hechos) |
| **Aisles** | 134 | 2 | Catálogo de pasillos |
| **Departments** | 21 | 2 | Catálogo de departamentos |

### Estructura de Datos

**instacart_orders.csv**
- `order_id`: ID único del pedido
- `user_id`: ID único del cliente
- `order_number`: Número de pedido del cliente
- `order_dow`: Día de la semana (0 = domingo)
- `order_hour_of_day`: Hora del pedido (0-23)
- `days_since_prior_order`: Días desde pedido anterior

**products.csv**
- `product_id`: ID único del producto
- `product_name`: Nombre del producto
- `aisle_id`: ID del pasillo
- `department_id`: ID del departamento

**order_products.csv**
- `order_id`: ID del pedido
- `product_id`: ID del producto
- `add_to_cart_order`: Orden de adición al carrito
- `reordered`: 0 = primera compra, 1 = reorden

**aisles.csv** y **departments.csv**
- IDs y nombres de categorización de productos

## 🛠️ Stack Tecnológico

- **Python 3.9+**: Lenguaje de programación
- **Pandas 2.0+**: Manipulación de datos y merge de datasets
- **Análisis estadístico**: Agregaciones, distribuciones, conteos
- **Data Wrangling**: Limpieza de 5.6M+ registros
- **Jupyter Notebook**: Documentación interactiva

## 📈 Pasos Clave del Proyecto

1. **Carga de 5 Datasets**: Importación con delimitador correcto (`;`)
2. **Exploración Inicial**: Análisis de dimensiones, tipos de datos y valores ausentes
3. **Preprocesamiento**: Eliminación de 15 duplicados en orders, validación de integridad
4. **Análisis Temporal**: Patrones por día de semana y hora del día
5. **Análisis de Productos**: Top 20 más populares y más reordenados
6. **Análisis de Comportamiento**: Artículos por pedido, frecuencia de compra
7. **Análisis de Categorías**: Departamentos y pasillos más populares

## ✅ Características del Análisis

✅ **Procesamiento de 4.5M+ transacciones** de productos  
✅ **Merge de 5 tablas relacionales** para análisis completo  
✅ **Identificación de 1,362 duplicados implícitos** en nombres de productos  
✅ **Validación de integridad referencial** entre datasets  
✅ **Análisis de tasa de reorden**: 59.05% global  
✅ **Segmentación temporal**: Por día (7 días) y hora (24 horas)  
✅ **Categorización multi-nivel**: Departamentos → Pasillos → Productos  

## 📊 Resultados del Análisis

### 🧹 Preprocesamiento Aplicado

**Valores Ausentes Corregidos:**
- `days_since_prior_order`: 28,819 NaN (6.02%) - **Válidos** (representan primer pedido)
- `product_name`: 1,258 NaN (2.53%) - Productos sin nombre
- `add_to_cart_order`: 836 NaN (0.02%) - Orden no registrado

**Duplicados Eliminados:**
- Orders: 15 duplicados exactos → **478,952 registros finales**
- Products, Order Products, Aisles, Departments: 0 duplicados

**Duplicados Implícitos Identificados:**
- **1,362 productos** con mismo nombre pero diferente ID
- Ejemplo: Múltiples IDs para "Organic Bananas"

### 📅 Análisis Temporal

#### Pedidos por Día de la Semana

| Día | Pedidos | % del Total |
|-----|---------|-------------|
| **Domingo** | 84,090 | 17.56% |
| **Lunes** | 82,185 | 17.16% |
| Martes | 65,833 | 13.75% |
| Miércoles | 60,897 | 12.72% |
| **Jueves** | 59,810 | 12.49% |
| Viernes | 63,488 | 13.26% |
| Sábado | 62,649 | 13.08% |

**Hallazgos clave:**
- 🏆 **Domingo = día pico** (84,090 pedidos)
- 📉 **Jueves = día valle** (59,810 pedidos)
- 📊 **Diferencia**: 24,280 pedidos (40.6% más en domingo)
- 🎯 **Patrón de fin de semana**: Domingo y lunes concentran 34.7% de pedidos

#### Pedidos por Hora del Día

- ⏰ **Hora pico**: 10:00 AM (40,578 pedidos)
- 😴 **Hora valle**: 4:00 AM (765 pedidos)
- 📈 **Diferencia**: 39,813 pedidos (5,305% más en hora pico)
- 🕐 **Horario activo**: 8:00 AM - 6:00 PM (75% de pedidos)

#### Frecuencia de Pedidos

- **Promedio entre pedidos**: 11.1 días
- **Mediana**: 7 días (patrón semanal dominante)
- **Rango**: 0 a 30 días

**Top 3 frecuencias:**
1. **30 días**: 51,338 usuarios (patrón mensual)
2. **7 días**: 44,579 usuarios (patrón semanal)
3. **6 días**: 33,931 usuarios

**Insight**: Polarización clara entre usuarios **semanales** (7 días) y **mensuales** (30 días)

### 🥑 Top 20 Productos Más Populares

| # | Producto | Pedidos | Categoría |
|---|----------|---------|-----------|
| 1 | **Banana** | 66,050 | Produce |
| 2 | **Bag of Organic Bananas** | 53,297 | Produce |
| 3 | **Organic Strawberries** | 37,039 | Produce |
| 4 | **Organic Baby Spinach** | 33,971 | Produce |
| 5 | **Organic Hass Avocado** | 29,773 | Produce |
| 6 | Organic Avocado | 24,689 | Produce |
| 7 | Large Lemon | 21,495 | Produce |
| 8 | Strawberries | 20,018 | Produce |
| 9 | Limes | 19,690 | Produce |
| 10 | Organic Whole Milk | 19,600 | Dairy Eggs |
| 11 | Organic Raspberries | 19,197 | Produce |
| 12 | Organic Yellow Onion | 15,898 | Produce |
| 13 | Organic Garlic | 15,292 | Produce |
| 14 | Organic Zucchini | 14,584 | Produce |
| 15 | Organic Blueberries | 13,879 | Produce |
| 16 | Cucumber Kirby | 13,675 | Produce |
| 17 | Organic Fuji Apple | 12,544 | Produce |
| 18 | Organic Lemon | 12,232 | Produce |
| 19 | Apple Honeycrisp Organic | 11,993 | Produce |
| 20 | Organic Grape Tomatoes | 11,781 | Produce |

**Hallazgos:**
- 🥕 **19 de 20 productos** son de categoría "Produce" (frutas/verduras)
- 🍌 **Bananas dominan**: Versión regular + orgánica = 119,347 pedidos combinados
- 🥬 **Productos orgánicos**: 18 de 20 productos top tienen versión orgánica
- 🥛 **Único lácteo en top 10**: Organic Whole Milk (#10)

### 🔄 Productos Más Reordenados

**Top 3 productos más reordenados:**
1. Banana: 55,763 reórdenes (84.4% de sus pedidos)
2. Bag of Organic Bananas: 44,450 reórdenes (83.4%)
3. Organic Strawberries: 28,639 reórdenes (77.3%)

**Análisis de solapamiento:**
- **19 de 20 productos** aparecen en AMBAS listas (populares y reordenados)
- **Tasa de reorden global**: 59.05%
- **Productos nunca reordenados**: 9,345 (18.8% del catálogo)

**Insight**: Los productos populares = productos de consumo recurrente (staples)

### 🛒 Comportamiento de Compra

**Artículos por Pedido:**
- **Promedio**: 10.1 artículos
- **Mediana**: 8 artículos
- **Rango**: 1 a 127 artículos

**Distribución más común:**
| Artículos | Pedidos | % |
|-----------|---------|---|
| 5 | 31,923 | 6.7% |
| 6 | 31,698 | 6.6% |
| 4 | 31,054 | 6.5% |
| 7 | 30,822 | 6.4% |

**Insight**: **Cestas pequeñas y frecuentes** (4-8 artículos = 40% de pedidos)

### 🏪 Departamentos Más Populares

| # | Departamento | Productos | % del Total |
|---|--------------|-----------|-------------|
| 1 | **produce** | 1,328,302 | 29.23% |
| 2 | **dairy eggs** | 759,842 | 16.72% |
| 3 | snacks | 404,850 | 8.91% |
| 4 | beverages | 375,257 | 8.26% |
| 5 | frozen | 314,062 | 6.91% |
| 6 | pantry | 262,678 | 5.78% |
| 7 | bakery | 164,741 | 3.62% |
| 8 | canned goods | 149,472 | 3.29% |
| 9 | deli | 147,603 | 3.25% |
| 10 | dry goods pasta | 121,812 | 2.68% |

**Hallazgos clave:**
- 🥗 **Produce domina**: Casi 1/3 de todos los productos vendidos (29.23%)
- 🥚 **Top 2 departamentos**: Produce + Dairy Eggs = **45.95%** del total
- 📊 **Concentración alta**: Top 5 departamentos = 69% de las ventas
- 📈 **Total de departamentos**: 21

### 📊 Métricas Globales

**Usuarios y Pedidos:**
- Total de usuarios únicos: **157,437**
- Total de pedidos únicos: **478,952**
- **Promedio**: 3.04 pedidos por usuario
- Rango de pedidos por usuario: 1 a múltiples

**Productos:**
- Total de productos únicos: **49,694**
- Producto más pedido: Banana (66,050 veces)
- Productos pedidos solo 1 vez: 5,047 (10.2%)
- Productos pedidos >100 veces: 6,479 (13%)
- **Promedio**: 99.73 pedidos por producto

**Análisis de Reorden:**
- Total de productos en pedidos: 4,545,007
- Productos reordenados: 2,684,024
- **Tasa de reorden global**: **59.05%**

## 💡 Insights de Negocio y Recomendaciones

### 1. 📅 Patrón Semanal Muy Marcado

**Hallazgo:** Domingo y lunes concentran 34.7% de pedidos, mientras jueves es el día más bajo (40% menos que domingo).

**Recomendación:**
- **Logística**: Reforzar personal de picking y entrega para fin de semana
- **Marketing**: Promociones "Prepara tu semana" los domingos
- **Inventario**: Stock máximo de productos top antes del fin de semana
- **Oportunidad**: Incentivos especiales para pedidos de miércoles-jueves (días valle)

### 2. 🥕 Dominio Absoluto de Productos Frescos

**Hallazgo:** 19 de 20 productos top son de categoría "Produce". Departamentos Produce + Dairy Eggs = 46% de ventas totales.

**Recomendación:**
- **Calidad crítica**: Invertir en cadena de frío y freshness garantizada
- **Diferenciación**: Posicionar Instacart como "el mejor lugar para frescos"
- **Partnerships**: Alianzas con granjas locales y proveedores orgánicos
- **Pricing**: Estas categorías son clave para percepción de valor

### 3. 🛒 Compras Pequeñas y Frecuentes

**Hallazgo:** Mediana de 8 artículos por pedido. Usuarios polarizan en frecuencia semanal (7 días) vs mensual (30 días).

**Recomendación:**
- **Modelo de negocio**: Optimizar para entregas frecuentes de bajo ticket
- **Conversión**: Programa de fidelidad para convertir usuarios mensuales en semanales
- **Pricing**: Fee de entrega ajustado para incentivar pedidos pequeños frecuentes
- **UX**: Quick reorder de productos habituales (one-click)

### 4. 🔄 Altísima Tasa de Reorden (59%)

**Hallazgo:** 19 de 20 productos populares son también los más reordenados. Bananas tienen 84.4% de tasa de reorden.

**Recomendación:**
- **Recomendaciones**: Sistema de "Comprar de nuevo" prominente en app
- **Subscripciones**: Modelo de suscripción para staples (leche, bananas, huevos)
- **Personalización**: Lista de compra pre-filled basada en historial
- **Inventario**: Garantizar 100% disponibilidad de top 20 productos

### 5. ⏰ Ventana de Compra Concentrada (8 AM - 6 PM)

**Hallazgo:** 75% de pedidos ocurren entre 8 AM y 6 PM, con pico a las 10 AM.

**Recomendación:**
- **Capacidad de entrega**: Dimensionar flota para ventana 8 AM - 6 PM
- **Slots premium**: Ofrecer slots de entrega rápida en horas pico (10 AM - 2 PM)
- **Incentivos**: Descuentos para pedidos nocturnos/madrugada (balancear demanda)
- **Planificación**: Programar mantenimiento de sistema fuera de horario pico

### 6. 🎯 Oportunidad en Duplicados Implícitos

**Hallazgo:** 1,362 productos con mismo nombre pero diferente ID (2.7% del catálogo).

**Recomendación:**
- **Data Quality**: Proyecto de consolidación de duplicados
- **UX**: Evitar confusión de usuarios con productos "duplicados"
- **Analytics**: Métricas más precisas al eliminar fragmentación
- **Inventory**: Simplificar gestión de SKUs

## 🚀 Cómo Replicar el Proyecto

### Requisitos
```bash
Python 3.9+
pandas>=2.0.0
jupyter notebook
```

### Instalación
```bash
# Clonar repositorio
git clone https://github.com/Baltazardv/analisis-instacart-pedidos.git
cd analisis-instacart-pedidos

# Instalar dependencias
pip install pandas jupyter

# Abrir notebook
jupyter notebook proyecto_4_instacart_limpio.ipynb
```

### Estructura de Archivos
```
analisis-instacart-pedidos/
├── README.md
├── proyecto_4_instacart_limpio.ipynb
└── datasets/
    ├── instacart_orders.csv
    ├── products.csv
    ├── order_products.csv
    ├── aisles.csv
    └── departments.csv
```

### Ejecución
1. Asegúrate de tener los 5 CSV en la carpeta `datasets/`
2. Ejecuta todas las celdas secuencialmente
3. Los resultados se generan automáticamente

## 🎯 Próximos Pasos

Este análisis establece fundamentos para:

1. **Sistema de Recomendaciones**: Modelo colaborativo basado en reórdenes
2. **Predicción de Demanda**: Forecasting de productos por día/hora
3. **Segmentación de Usuarios**: Clustering por comportamiento de compra
4. **Análisis de Cesta de Mercado**: Market basket analysis con algoritmos de asociación
5. **Optimización de Inventario**: Stock prediction por departamento
6. **Churn Prediction**: Identificar usuarios en riesgo de abandono
7. **Dashboard Ejecutivo**: Visualización en tiempo real de KPIs

## 💻 Habilidades Demostradas

- **Data Wrangling**: Limpieza de 5.6M+ registros con múltiples datasets
- **Pandas avanzado**: Merge de 5 tablas, agregaciones complejas, group by
- **Análisis relacional**: Manejo de claves foráneas e integridad referencial
- **Estadística descriptiva**: Distribuciones, promedios, medianas, percentiles
- **Análisis temporal**: Patrones por día y hora
- **Pensamiento de negocio**: Traducción de hallazgos en recomendaciones accionables
- **Data Quality**: Identificación de duplicados exactos e implícitos
- **Documentación**: Jupyter Notebook con estructura profesional y conclusiones

---

**📚 Proyecto desarrollado como parte del Bootcamp de Data Analytics en TripleTen**

**👨‍💻 Autor**: Baltazar Dimayuga  
**📧 Contacto**: [baltazardv13@gmail.com](mailto:baltazardv13@gmail.com)  
**💼 LinkedIn**: [linkedin.com/in/baltazar-dimayuga](https://linkedin.com/in/baltazar-dimayuga)  
**🐙 GitHub**: [github.com/Baltazardv](https://github.com/Baltazardv)
