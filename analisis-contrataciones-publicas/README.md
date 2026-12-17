# Contrataciones Públicas Federales de México, 2023-2025

**Autor:** Luis Fernando Rubio Avalos · Data Analyst  
**Fecha:** Diciembre 2026  
**Herramientas:** Python · Pandas · Matplotlib · Jupyter Notebook

---

## 🔗 Link al Proyecto

📓 **Notebook:** `analisis_contrataciones_publicas.ipynb`  
📄 **Reporte ejecutivo:** `reporte_contrataciones_publicas.pdf` (editable en `reporte_contrataciones_publicas.docx`)  
📊 **Tablas de resultados:** carpeta `resultados/`  
🖼️ **Gráficas:** carpeta `graficos/`  
📦 **Datos:** contratos 2023, 2024 y 2025 de [Compras MX](https://comprasmx.buengobierno.gob.mx/datos-abiertos) (445,677 registros; no se incluyen en el repositorio por su tamaño, ver sección "Cómo reproducirlo")

---

## ❓ Problema Identificado

La ley federal establece que la regla general de compra del gobierno es la licitación pública, y que la adjudicación directa debe ser una excepción justificada. Con cientos de miles de contratos al año, es difícil saber en la práctica:

1. **Qué parte de las compras se asigna sin competencia** y cuánto dinero representa
2. **Qué instituciones concentran el gasto** y cuáles dependen más de la adjudicación directa
3. **Qué tan concentrados están los proveedores** y qué lugar tienen las micro y pequeñas empresas

---

## 🛠️ Solución Desarrollada

Análisis exploratorio de **412,720 contratos** de la Administración Pública Federal por **1.6 billones de pesos**, a partir de los datos abiertos de CompraNet (2023 y 2024) y Compras MX (2025).

**Limpieza aplicada:**
- Solo orden de gobierno federal (APF) y contratos en pesos
- Se eliminan importes menores o iguales a cero y códigos de contrato duplicados
- Fecha de análisis: inicio del contrato (la fecha de firma falta en más de la mitad de los registros)
- Tipos de procedimiento agrupados en cuatro categorías

**Preguntas respondidas:**
- ¿Licitación o adjudicación directa? → por número de contratos y por importe
- ¿Con qué causa se adjudica directamente? → causas de excepción
- ¿Qué instituciones gastan más? → ranking y dependencia de la adjudicación directa
- ¿Qué tan concentrados están los proveedores? → Top 10, Top 1%, índice HHI
- ¿Cómo cambia el año? → evolución mensual
- ¿Qué peso tienen las MIPYME? → tamaño de empresa

---

## ⚙️ Herramientas Utilizadas

| Herramienta | Uso |
|---|---|
| **Python 3** | Lenguaje principal |
| **Pandas** | Carga desde ZIP, limpieza, agrupación y tablas resumen |
| **Matplotlib** | Visualizaciones |
| **Jupyter Notebook** | Análisis documentado y reproducible |
| **GitHub** | Control de versiones y portafolio |

---

## 📊 Resultados

### Métricas generales

| Métrica | Valor |
|---|---|
| Contratos analizados | 412,720 |
| Importe total | 1,599 mil millones de pesos |
| Instituciones | 273 |
| Proveedores (RFC distintos) | 59,050 |
| Importe mediano por contrato | 162,595 pesos |

![Procedimientos](graficos/01_procedimientos.png)

### Hallazgos clave

1. **Casi 8 de cada 10 contratos se adjudican directamente (79.3%), pero por importe la licitación pesa más** (51.3% frente a 40.3%). El importe mediano de una adjudicación directa es de unos 130 mil pesos; el de una licitación, unos 736 mil.
2. **La adjudicación directa baja en número de contratos, no en dinero.** Pasa de 83.9% (2023) a 70.8% (2025) en contratos, pero por importe se mantiene entre 38.6% y 42.1%. Los datos de 2025 vienen de un sistema nuevo (Compras MX), por lo que parte del cambio puede deberse al registro.
3. **Por número domina una causa de bajo valor.** "Montos máximos por excepción" es el 28.4% de las adjudicaciones directas pero solo el 4.4% de su importe. En dinero pesan más patentes y oferente único (27.8%) y caso fortuito o fuerza mayor (21.4%).
4. **El sector salud concentra la mitad del gasto.** IMSS (32.4%), IMSS-Bienestar (10.3%) e ISSSTE (6.7%) suman cerca del 49% del importe.
5. **Mercado de proveedores muy desigual.** Ningún proveedor supera el 2% del importe, pero el 1% de proveedores (unos 590) recibe el 68.7% del dinero.
6. **Micro y pequeñas empresas:** firman el 50.0% de los contratos y reciben el 23.7% del importe.
7. **El importe de 2025 más que se duplica** (de unos 355-371 a 874 mil millones). Cerca de dos terceras partes del aumento viene de instituciones de salud y otra quinta parte de la Agencia de Trenes.

![Proveedores](graficos/05_proveedores.png)

---

## ⚠️ Limitaciones

- El importe es el monto registrado del contrato; puede abarcar varios años y no equivale al gasto de un solo año.
- Un porcentaje alto de adjudicación directa no prueba irregularidades por sí solo: la ley prevé causas como urgencia o proveedor único.
- Se excluyen contratos de orden estatal o municipal y los de otras monedas (menos del 1%).
- Los contratos de 2020 a 2022 disponibles en la plataforma actual son muy pocos, por eso la serie empieza en 2023.
- Un mismo proveedor puede aparecer con varios RFC, lo que puede subestimar su concentración.

---

## ▶️ Cómo reproducirlo

1. Descarga los archivos anuales de contratos (2023, 2024 y 2025) en [Compras MX, Datos Abiertos](https://comprasmx.buengobierno.gob.mx/datos-abiertos).
2. Comprime cada CSV en ZIP y deja los tres archivos `CONTRATOS_*.zip` en esta carpeta.
3. Abre `analisis_contrataciones_publicas.ipynb` y ejecuta todas las celdas. Pandas lee los ZIP directamente.

---

*Proyecto desarrollado como parte del portafolio de análisis de datos del sector público.*
