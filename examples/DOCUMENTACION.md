<div style="background-color: #dbf5ffff;">

# <center> BASE DE DATOS TIENDA AURELION </center>

![Tienda Aurelion](https://www.leafio.ai/storage/common/attaches/00dae7ceacebaeca483ca84256ecb9d259cb5418.webp)

<div style="text-align: justify;">
La base de datos Aurelion está diseñada para gestionar la información de clientes, productos, ventas y detalles de ventas de manera eficiente. Especificamente esta base de datos gestiona un sistema comercial con 95 clientes de 6 ciudades, 100 productos en categorías de Alimentos y Limpieza, 120 transacciones de ventas registradas en 2024, y 343 líneas de detalle que capturan cantidades, precios e importes. Su estructura relacional permite análisis de clientes, productos, ventas temporales y métodos de pago para insights comerciales y machine learning.

A continuación, se presenta una descripción detallada de su estructura y características.
</div>

## 🏗️ ESTRUCTURA DE LA BASE DE DATOS

La base de datos Aurelion se compone de las siguientes tablas:

1. **Clientes**: Almacena información sobre los clientes, incluyendo datos demográficos y de contacto.
2. **Productos**: Contiene el catálogo de productos disponibles para la venta, con detalles como precios y descripciones.
3. **Ventas**: Registra las transacciones de venta, incluyendo información sobre el cliente, productos comprados y fecha de la venta.
4. **Detalles_Ventas**: Proporciona un desglose detallado de cada transacción de venta, incluyendo los productos específicos comprados y sus cantidades.

### Arquitectura General

```
AurelionDB
├── Clientes (100 registros)
├── Productos (100 registros)
├── Ventas (120 registros)
└── Detalles_Ventas (343 registros)
```

### Relaciones entre Tablas

```
Clientes (1) ←---→ (N) Ventas (1) ←---→ (N) Detalles_Ventas (N) ←---→ (1) Productos
```

## 📊 DETALLE ESTRUCTURAL POR TABLA

### 🏪 1. TABLA CLIENTES

- **Escala**: 95 clientes registrados (nombres únicos)
- **Cobertura temporal**: Enero 2023 - Abril 2023
- **Distribución geográfica**: 6 ciudades o municipios de Córdoba, Argentina

### 🏪 2. TABLA PRODUCTOS

- **Escala**: 100 productos registrados
- **Categorización**: 2 categorías principales (50 productos cada una)
- **Rango de precios**: Amplia variabilidad (valor mínimo = 272 y máximo = 4982)
- **Nota Importante**: Categorización inconsistente.Algunos productos como "Fernet", "Vino", "Cerveza" están categorizados como "Limpieza", lo cual parece incorrecto.

### 🏪 3. TABLA VENTAS

- **Escala**: 120 transacciones de venta
- **Período**: 6 meses (Enero 2024 - Junio 2024)
- **Medios de pago**: 4 tipos diferentes

### 🏪 4. TABLA DETALLES_VENTAS

- **Escala**: 343 líneas de detalle
- **Relacional**: Múltiples productos por venta (promedio: 2.86 productos/venta)
- **Integridad**: Campo importe calculado automáticamente

## 📈 ESCALA Y VOLUMEN DE DATOS

### Métricas Cuantitativas

| Métrica | Valor | Descripción |
|---|---|---|
| Total registros | 663 | Suma de todas las tablas |
| Clientes | 95 | Base de clientes completa |
| Productos | 100 | Catálogo completo |
| Transacciones | 120 | Ventas realizadas |
| Líneas de detalle | 343 | Items vendidos en total |
| Promedio productos/venta | 2.86 | Densidad de compra |

### Distribución Temporal

- **Clientes**: Registrados en 2023 (período de 4 meses)
- **Ventas**: Realizadas en 2024 (período de 6 meses)
- **Actualidad**: Datos hasta junio 2024

## 🔢 TIPOS DE DATOS Y DOMINIOS

### Dominios de Valores Identificados

- **Ciudades o municipios (6 valores distintos)**:

| Ciudad / Municipio | Ubicación (Departamento) | Notas de Ubicación |
| :--- | :--- | :--- |
| **Córdoba (Capital)** | Capital | Es la capital de la provincia y la ciudad más grande. Se ubica en el centro-norte de la provincia. |
| **Villa Carlos Paz** | Punilla | Famosa ciudad turística en el Valle de Punilla, a orillas del Lago San Roque, al oeste de la capital. |
| **Río Cuarto** | Río Cuarto | Es la segunda ciudad más grande de la provincia. Se ubica en el sur de Córdoba. |
| **Villa María** | General San Martín | Importante ciudad ubicada en el centro-este de la provincia. |
| **Alta Gracia** | Santa María | Ciudad con gran valor histórico y turístico, ubicada al suroeste de la capital, en el Valle de Paravachasca. |
| **Mendiolaza** | Colón | Forma parte del Gran Córdoba, ubicada al norte de la ciudad capital. |

- **Categorías de Productos (2 valores)**:
  - Alimentos
  - Limpieza

- **Medios de Pago (4 valores)**:
  - Tarjeta
  - Efectivo
  - Transferencia
  - QR

## 🎯 CARACTERÍSTICAS TÉCNICAS

### Complejidad Relacional

- Grado de relaciones: 3 relaciones directas
- Cardinalidades: Uno-a-Muchos en todas las relaciones
- Integridad referencial: No normalizada. Para ver normalización, revisar [Normalizacion Base de Datos Aurelion](https://drive.google.com/file/d/1QqqiQixGuYnMFjbb4t_1Dz8XzlW1vqKt/view?usp=sharing)

### Volumen de Datos

- Tamaño estimado: ≈ 50-100 KB (base pequeña-mediana)
- Registros/día: ≈ 0.67 ventas/día (promedio)
- Crecimiento: Datos históricos completos

### Patrones de Datos

- Consistencia: IDs con formato decimal (1.0, 2.0, etc.)
- Formato fechas: DATETIME con hora 00:00:00
- Nomenclatura: Nombres en español, emails válidos

### Diagrama Entidad-Relación (Normalizada)

![Diagrama ER](https://i.postimg.cc/9fkxzZwv/Proyecto-Aurelion.png)

## 📊 POTENCIAL ANALÍTICO

### Nivel de Detalle Disponible

- Granularidad temporal: Hasta nivel de día
- Segmentación: Por cliente, producto, ciudad, categoría
- Métricas: Ventas, cantidades, ingresos, frecuencia

### Capacidades de Análisis

- Análisis RFM de clientes
- Análisis de canasta de compra
- Análisis de estacionalidad
- Segmentación geográfica
- Análisis de rentabilidad por producto

## 📋 PREGUNTAS CLAVE

### Estratégicas

- ¿Qué productos generan el 80% de los ingresos?
- ¿Qué ciudades son más rentables?
- ¿Qué medio de pago prefieren los clientes de alto valor?

### Operativas

- ¿Qué días de la semana tienen más ventas?
- ¿Cuál es el ticket promedio por ciudad?
- ¿Qué productos se venden mejor juntos?

### Comerciales

- ¿Quiénes son mis clientes más valiosos?
- ¿Qué clientes están en riesgo de fuga?
- ¿Qué segmentos de clientes son más rentables?

---

## 📊 RESUMEN EJECUTIVO - ANÁLISIS ESTADÍSTICO AURELION

### 📈 METODOLOGÍA APLICADA

- **métodos de análisis**: Estadística descriptiva, Correlaciones, Distribuciones y Outliers



## 📊 ESTADÍSTICAS DESCRIPTIVAS - HALLAZGOS PRINCIPALES

### **Clientes (100 registros)**
- Distribución geográfica balanceada: 6 ciudades analizadas
- Rio Cuarto: 23% de clientes (mayor concentración)
- Período de altas: 2023-01-01 a 2023-04-10 (100 días)
- Sin valores nulos en ninguna columna

### **Productos (100 registros)**
- Categorías balanceadas: 50% Alimentos, 50% Limpieza
- Rango de precios: $469 - $4,973
- Precio promedio: $2,651
- Desviación estándar: $1,416 (alta variabilidad)

### **Ventas (120 registros)**
- Período analizado: Enero-Junio 2024
- Medios de pago distribuidos: 
  - Efectivo: 30%
  - QR: 27% 
  - Tarjeta: 21%
  - Transferencia: 22%
- 67 clientes únicos realizaron compras

### **Detalle Ventas (343 registros)**
- Total ingresos: $2,651,417
- Unidades vendidas: 857
- Importe promedio por item: $7,731
- Cantidad promedio por venta: 2.5 unidades

---

## 🔗 ANÁLISIS DE CORRELACIONES - RELACIONES CLAVE

### **Correlaciones Fuertes (|r| > 0.7)**
🎯 **RELACIÓN PRINCIPAL IDENTIFICADA:**
- `cantidad ↔ importe`: r = 0.999 (🔥 FUERTE POSITIVA)
  - Las ventas de mayor cantidad generan importes proporcionales
  - Relación casi perfectamente lineal

### **Correlaciones Moderadas (0.5 < |r| ≤ 0.7)**
📈 **RELACIONES SIGNIFICATIVAS:**
- `precio_unitario ↔ importe`: r = 0.683 (📈 MODERADA POSITIVA)
- `cantidad ↔ precio_unitario`: r = -0.579 (📈 MODERADA NEGATIVA)

### **Patrones por Tabla de Origen**
🔍 **CRUCE ENTRE TABLAS:**
- **PRODUCTOS ↔ DETALLE_VENTAS**: 
  - `precio_unitario ↔ importe` (r = 0.683)
- **DETALLE_VENTAS ↔ DETALLE_VENTAS**:
  - `cantidad ↔ importe` (r = 0.999)

### **Insights Estratégicos de Correlaciones**
🚀 **RECOMENDACIONES:**
1. 📦 Enfocar en ventas por volumen (cantidad-importe correlacionadas)
2. 💰 Estrategias de precios por categoría (precio_unitario-categoria relacionadas)
3. 📅 Optimizar por patrones temporales (mes_num muestra correlaciones)

---

## ⚠️ ANÁLISIS DE DISTRIBUCIONES Y OUTLIERS

### **Características de Distribuciones**
📊 **FORMA DE LAS DISTRIBUCIONES:**

**PRECIO_UNITARIO:** 
- Sesgada a la derecha (asimetría: 0.621)
- Distribución leptocúrtica (más picuda que la normal)

**CANTIDAD:**
- Altamente sesgada a la derecha (asimetría: 1.842)  
- Distribución platicúrtica (más plana que la normal)

**IMPORTE:**
- Altamente sesgada a la derecha (asimetría: 2.117)
- Distribución leptocúrtica

### **Detección de Outliers**
⚠️ **SITUACIÓN DE VALORES EXTREMOS:**

**Método IQR:**
- Precio Unitario: 5 outliers (5.0%)
- Cantidad: 17 outliers (5.0%) 
- Importe: 17 outliers (5.0%)

**Método Z-Score (umbral=3):**
- Precio Unitario: 0 outliers (0.0%)
- Cantidad: 2 outliers (0.6%)
- Importe: 2 outliers (0.6%)

### **Valores Extremos Identificados**
🎯 **TOP VALORES MÁS ALTOS:**

**IMPORTE:** 
- Máximo: $93,800 (Desodorante Aerosol)
- Top 5: [$93,800, $89,544, $85,720, $81,396, $77,560]

**CANTIDAD:**
- Máximo: 20 unidades
- Transacciones de alto volumen identificadas

**PRECIO_UNITARIO:**
- Máximo: $4,973
- Productos premium identificados

---

## 📋 RECOMENDACIONES ESTRATÉGICAS GENERALES

### **1. Gestión de Productos**
✅ **ACCIONES PRIORITARIAS:**
- Enfocar en productos de alto margen (Pareto: 50 productos generan 80% de ingresos)
- Revisar estrategia de precios para productos premium
- Desarrollar bundles para aumentar cantidad promedio por venta

### **2. Optimización Comercial**
🎯 **ESTRATEGIAS:**
- Capitalizar relación cantidad-importe con descuentos por volumen
- Segmentar clientes por patrones de compra identificados
- Optimizar inventario según estacionalidad detectada

### **3. Calidad de Datos**
🔧 **MEJORAS:**
- Los outliers detectados representan transacciones reales (no errores)
- Mantener monitoreo de valores extremos en cantidades
- Considerar transformaciones para análisis de datos sesgados

---

## 📈 MÉTRICAS DE CALIDAD DEL ANÁLISIS

✅ **COMPLETITUD:**
- 100% de registros analizados
- 0% de valores nulos críticos
- 12 variables originales evaluadas
- 3 métodos estadísticos aplicados

📊 **CONFIANZA:**
- Correlaciones validadas con múltiples métodos
- Outliers confirmados con diferentes técnicas
- Distribuciones analizadas con pruebas de normalidad

---

## 🔍 CONCLUSIONES FINALES

Los datos presentan alta calidad con relaciones comerciales claramente identificables. La fuerte correlación cantidad-importe sugiere oportunidades de crecimiento mediante estrategias de volumen, mientras que la distribución sesgada indica la necesidad de análisis segmentado para diferentes tipos de productos y clientes.

**📅 Fecha de Análisis:** Septiembre 2025  
**🔄 Próxima Revisión:** Recomendado realizar este análisis trimestralmente

---

## 📊 RESUMEN TÉCNICO ADICIONAL

### **Variables Analizadas por Tabla**
- **CLIENTES**: id_cliente, ciudad, fecha_alta
- **PRODUCTOS**: id_producto, categoria, precio_unitario
- **VENTAS**: id_venta, fecha, medio_pago
- **DETALLE_VENTAS**: cantidad, importe

### **Métodos Estadísticos Aplicados**
1. **Estadística Descriptiva**: Medidas de tendencia central y dispersión
2. **Análisis de Correlaciones**: Pearson, matrices de correlación
3. **Detección de Outliers**: IQR, Z-score, percentiles
4. **Análisis de Distribuciones**: Asimetría, curtosis, pruebas de normalidad

### **Hallazgos Clave por Variable**

| Variable | Distribución | Outliers | Observaciones |
|----------|--------------|----------|---------------|
| Precio Unitario | Sesgada derecha | 5% | Alta variabilidad entre productos |
| Cantidad | Muy sesgada derecha | 5% | Pocas transacciones de alto volumen |
| Importe | Muy sesgada derecha | 5% | Pocas ventas de alto valor |

**📋 Nota:** Este resumen ejecutivo contiene los hallazgos más relevantes para la toma de decisiones estratégicas. Para análisis técnicos detallados, consultar los notebooks completos.

</div>
