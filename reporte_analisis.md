# Reporte de Análisis - Proyecto 4: Análisis de Pedidos de Instacart

## 📊 Resumen de Datasets

### Dimensiones Iniciales
- **Orders**: 478,967 registros x 6 columnas
- **Products**: 49,694 registros x 4 columnas
- **Order Products**: 4,545,007 registros x 4 columnas
- **Aisles**: 134 registros x 2 columnas
- **Departments**: 21 registros x 2 columnas

### Información de Columnas por Dataset

**Orders:**
- order_id: int64, 478,967 non-null
- user_id: int64, 478,967 non-null
- order_number: int64, 478,967 non-null
- order_dow: int64, 478,967 non-null
- order_hour_of_day: int64, 478,967 non-null
- days_since_prior_order: float64, 450,148 non-null

**Products:**
- product_id: int64, 49,694 non-null
- product_name: object, 48,436 non-null
- aisle_id: int64, 49,694 non-null
- department_id: int64, 49,694 non-null

**Order Products:**
- order_id: int64, 4,545,007 non-null
- product_id: int64, 4,545,007 non-null
- add_to_cart_order: float64, 4,544,171 non-null
- reordered: int64, 4,545,007 non-null

**Aisles:**
- aisle_id: int64, 134 non-null
- aisle: object, 134 non-null

**Departments:**
- department_id: int64, 21 non-null
- department: object, 21 non-null

## 🧹 Preprocesamiento de Datos

### Valores Ausentes (Antes de Limpieza)
- **Orders**: days_since_prior_order: 28,819 valores nulos (6.02%)
- **Products**: product_name: 1,258 valores nulos (2.53%)
- **Order Products**: add_to_cart_order: 836 valores nulos (0.02%)
- **Aisles**: 0 valores nulos
- **Departments**: 0 valores nulos

**Nota especial sobre days_since_prior_order:** 
Hay 28,819 valores NaN. Estos representan a usuarios que están realizando su primer pedido en la plataforma (no tienen un pedido anterior para calcular la diferencia de días).

### Duplicados
- **Orders**: 15 duplicados exactos
- **Products**: 0 duplicados exactos
- **Order Products**: 0 duplicados exactos
- **Aisles**: 0 duplicados exactos
- **Departments**: 0 duplicados exactos

### Verificación de IDs Únicos
- **Orders** - order_id: 478,952 de 478,967
- **Products** - product_id: 49,694 de 49,694
- **Aisles** - aisle_id: 134 de 134
- **Departments** - department_id: 21 de 21

### Duplicados Implícitos en Productos
- Productos únicos por nombre: 48,332
- Total de productos: 49,694
- ¿Hay productos con mismo nombre pero diferente ID? **Sí** (Diferencia de 1,362 nombres repetidos con distintos IDs)

### Dataset Final Limpio
(Se eliminaron duplicados exactos)
- **Orders**: 478,952 registros
- **Products**: 49,694 registros
- **Order Products**: 4,545,007 registros
- **Aisles**: 134 registros
- **Departments**: 21 registros

## 📈 Análisis Exploratorio de Datos

### 1. Pedidos por Día de la Semana
| Día | Cantidad de Pedidos |
|-----|---------------------|
| Domingo | 84,090 |
| Lunes | 82,185 |
| Martes | 65,833 |
| Miércoles | 60,897 |
| Jueves | 59,810 |
| Viernes | 63,488 |
| Sábado | 62,649 |

- **Día con más pedidos**: Domingo con 84,090 pedidos
- **Día con menos pedidos**: Jueves con 59,810 pedidos
- **Diferencia entre día pico y valle**: 24,280 pedidos (40.60%)

### 2. Pedidos por Hora del Día
- 0:00 hrs: 3,180
- 1:00 hrs: 1,763
- ...
- 10:00 hrs: 40,578 (Pico)
- ...
- 23:00 hrs: 5,611

- **Hora pico**: 10:00 hrs con 40,578 pedidos
- **Hora más baja**: 4:00 hrs con 765 pedidos
- **Diferencia**: 39,813 pedidos

### 3. Tiempo Entre Pedidos
- **Promedio**: 11.10 días
- **Mediana**: 7.0 días
- **Mínimo**: 0.0 días
- **Máximo**: 30.0 días

**Distribución de frecuencia (top 10):**
1. 30 días: 51,338 usuarios
2. 7 días: 44,579 usuarios
3. 6 días: 33,931 usuarios
4. 4 días: 31,007 usuarios
5. 3 días: 30,225 usuarios
6. 5 días: 30,096 usuarios
7. 2 días: 27,141 usuarios
8. 8 días: 25,361 usuarios
9. 1 días: 20,179 usuarios
10. 9 días: 16,754 usuarios

### 4. Top 20 Productos Más Populares
1. Banana: 66,050 pedidos
2. Bag of Organic Bananas: 53,297 pedidos
3. Organic Strawberries: 37,039 pedidos
4. Organic Baby Spinach: 33,971 pedidos
5. Organic Hass Avocado: 29,773 pedidos
6. Organic Avocado: 24,689 pedidos
7. Large Lemon: 21,495 pedidos
8. Strawberries: 20,018 pedidos
9. Limes: 19,690 pedidos
10. Organic Whole Milk: 19,600 pedidos
11. Organic Raspberries: 19,197 pedidos
12. Organic Yellow Onion: 15,898 pedidos
13. Organic Garlic: 15,292 pedidos
14. Organic Zucchini: 14,584 pedidos
15. Organic Blueberries: 13,879 pedidos
16. Cucumber Kirby: 13,675 pedidos
17. Organic Fuji Apple: 12,544 pedidos
18. Organic Lemon: 12,232 pedidos
19. Apple Honeycrisp Organic: 11,993 pedidos
20. Organic Grape Tomatoes: 11,781 pedidos

### 5. Artículos por Pedido
- **Promedio**: 10.10 artículos
- **Mediana**: 8.0 artículos
- **Mínimo**: 1 artículos
- **Máximo**: 127 artículos

**Distribución (top 10 cantidades más comunes):**
1. 5 artículos: 31,923 pedidos
2. 6 artículos: 31,698 pedidos
3. 4 artículos: 31,054 pedidos
4. 7 artículos: 30,822 pedidos
5. 3 artículos: 29,046 pedidos
6. 8 artículos: 28,539 pedidos
7. 2 artículos: 26,292 pedidos
8. 9 artículos: 25,742 pedidos
9. 10 artículos: 23,248 pedidos
10. 1 artículos: 21,847 pedidos

### 6. Top 20 Productos Más Reordenados
1. Banana: 55,763 reórdenes
2. Bag of Organic Bananas: 44,450 reórdenes
3. Organic Strawberries: 28,639 reórdenes
... (lista completa similar a populares)

**Comparación con productos más populares:**
- Productos que aparecen en ambos top 20: **19 productos** (Casi todos los productos populares son también los más reordenados).

### 7. Departamentos Más Populares (Top 10)
1. produce: 1,328,302 productos (29.23%)
2. dairy eggs: 759,842 productos (16.72%)
3. snacks: 404,850 productos (8.91%)
4. beverages: 375,257 productos (8.26%)
5. frozen: 314,062 productos (6.91%)
6. pantry: 262,678 productos (5.78%)
7. bakery: 164,741 productos (3.62%)
8. canned goods: 149,472 productos (3.29%)
9. deli: 147,603 productos (3.25%)
10. dry goods pasta: 121,812 productos (2.68%)

- **Total de departamentos**: 21
- **Departamento líder**: produce con 29.23%

## 📊 Métricas Adicionales

### Estadísticas Generales
- **Total de pedidos únicos**: 478,952
- **Total de usuarios únicos**: 157,437
- **Total de productos únicos**: 49,694
- **Promedio de pedidos por usuario**: 3.04

### Análisis de Reorden
- **Total de productos en pedidos**: 4,545,007
- **Tasa de reorden global**: 59.05%
- **Productos nunca reordenados**: 9,345

### Distribución de Productos
- **Productos pedidos solo 1 vez**: 5,047
- **Productos pedidos más de 100 veces**: 6,479
- **Producto más pedido**: Banana con 66,050 pedidos
- **Promedio de veces que se pide cada producto**: 99.73

## 💡 Insights Destacados

1. **Patrón Semanal Claro**: Existe una marcada preferencia por comprar los domingos y lunes (probablemente preparando la semana), con una caída significativa a mitad de semana (jueves). La diferencia del 40% entre el día pico y el valle sugiere una rutina muy establecida en los usuarios.
2. **Dominio de Productos Frescos**: Tanto en popularidad como en reorden, la categoría "produce" (frutas y verduras frescas) es dominante, con Bananas y Aguacates a la cabeza. 19 de los 20 productos más populares son también los más reordenados, indicando que la base del negocio son los perecederos de consumo diario.
3. **Compras Pequeñas y Frecuentes**: La mediana de artículos por pedido es 8, y las cestas más comunes tienen entre 4 y 7 artículos. Esto indica un uso de Instacart más para "reposición semanal/puntual" que para una compra mensual masiva.
4. **Poderío de 'Produce' y 'Dairy Eggs'**: Casi la mitad de todos los productos vendidos (46%) provienen solo de dos departamentos: Frutas/Verduras y Lácteos/Huevos. Cualquier estrategia de marketing debe priorizar la calidad y disponibilidad en estas áreas.
5. **Polarización en Frecuencia**: Los usuarios se dividen principalmente en dos grupos: los que piden semanalmente (pico a los 7 días) y los que piden mensualmente o menos (pico fuerte a los 30 días). Retener y convertir a los usuarios mensuales en semanales podría ser una gran oportunidad de crecimiento.
