# Pronóstico de demanda e inventario para retail

**Autor:** Luis Fernando Rubio Avalos · Data Analyst  
**Herramientas:** Python · Pandas · NumPy · Matplotlib · Jupyter Notebook

---

## 🔗 Link al Proyecto

📓 **Notebook:** `analisis_pronostico_inventario.ipynb`  
📊 **Resultados:** carpeta `resultados/`  
🖼️ **Gráficas:** carpeta `graficas/`  
📦 **Datos:** se reutiliza `analisis-ventas-retail/online_retail_2023.csv` del portafolio

---

## ❓ Problema Identificado

Un negocio necesita anticipar la demanda para reducir faltantes y exceso de inventario. El análisis retail anterior mostró estacionalidad y productos de mayor venta, pero no estimó la demanda de las siguientes semanas ni un nivel de inventario de referencia.

Este proyecto responde:

1. ¿Qué método sencillo estima mejor la demanda semanal por producto?
2. ¿Qué demanda se puede esperar durante las próximas cuatro semanas?
3. ¿Qué nivel de inventario convendría revisar como punto de reorden?

---

## 🛠️ Solución Desarrollada

Se agruparon **58,029 transacciones de 25 productos** en semanas y se compararon dos métodos: usar la demanda de la semana anterior y el promedio móvil de cuatro semanas. La validación utiliza las últimas ocho semanas disponibles y actualiza cada pronóstico semana a semana.

El método con menor error se usa para proyectar cuatro semanas. También se calcula un punto de reorden de referencia con un tiempo de entrega supuesto de una semana y un nivel de servicio de 95%.

---

## ⚙️ Herramientas Utilizadas

| Herramienta | Uso |
|---|---|
| **Python** | Preparación de datos y pronóstico |
| **Pandas** | Limpieza, agregación semanal y exportación de resultados |
| **NumPy** | Cálculo de métricas y stock de seguridad |
| **Matplotlib** | Visualización de la demanda semanal |
| **Jupyter Notebook** | Análisis documentado y reproducible |

---

## 📊 Resultados

### Validación de pronósticos

| Método | Error absoluto medio | WAPE |
|---|---:|---:|
| Semana anterior | 270 unidades | 29.0% |
| Promedio móvil de 4 semanas | 231 unidades | 24.8% |

El promedio móvil de cuatro semanas redujo el WAPE cerca de 14% frente a usar únicamente la semana anterior.

### Uso para inventario

El notebook entrega pronósticos semanales por producto y un punto de reorden de referencia. El archivo de ventas no incluye existencias actuales ni tiempos de entrega reales por proveedor, así que no permite calcular cantidades de compra reales. Esos datos se necesitan para convertir los umbrales en órdenes de reabastecimiento.

---

## ⚠️ Limitaciones

- El historial contiene un solo año, por lo que no permite validar patrones estacionales entre años.
- La validación se hace sobre ocho semanas con pronósticos de un paso que se actualizan cada semana.
- El punto de reorden supone una semana de entrega y un nivel de servicio de 95%; ambos deben reemplazarse con datos operativos reales.
- No se calcula cantidad a pedir porque no hay inventario disponible ni pedidos en tránsito.

---

## ▶️ Cómo reproducirlo

1. Instala las dependencias de `requirements.txt`.
2. Abre `analisis_pronostico_inventario.ipynb` en Jupyter o VS Code.
3. Ejecuta las celdas en orden desde esta carpeta.
4. El notebook guarda las tablas en `resultados/` y las gráficas en `graficas/`.
