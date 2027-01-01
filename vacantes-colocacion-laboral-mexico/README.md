# Vacantes y colocación laboral en México

**Autor:** Luis Fernando Rubio Avalos · Data Analyst  
**Herramientas:** Python · Pandas · NumPy · Matplotlib · Jupyter Notebook

---

## 🔗 Link al Proyecto

📓 **Notebook:** `analisis_vacantes_colocacion.ipynb`  
📄 **Reporte ejecutivo:** `reporte_vacantes_colocacion.pdf`  
📊 **Datos:** `datos/bolsa_trabajo.csv` (STPS, Portal del Empleo)

---

## ❓ Problema Identificado

Los indicadores de vacantes y colocaciones ayudan a describir la intermediación laboral, pero no representan por sí mismos la rotación de empleados dentro de las empresas. El proyecto analiza cómo cambiaron la atención a buscadores de empleo, los puestos de trabajo registrados y las colocaciones reportadas por el Servicio Nacional de Empleo (SNE), con comparación estatal y temporal.

Preguntas del análisis:

1. ¿Cómo evolucionan las personas atendidas, los puestos de trabajo y las colocaciones reportadas por el SNE?
2. ¿Qué estados concentraron más colocaciones y cómo se compara la colocación con la atención y los puestos registrados?
3. ¿Qué cambió entre 2024 y 2025, los dos últimos cierres anuales completos disponibles?

---

## 🛠️ Solución Desarrollada

Se revisaron **544 registros** con desglose por estado y corte anual. El archivo contiene cierres de diciembre entre 2010 y 2025, además de un acumulado parcial a julio de 2026. Se comparan tendencias, diferencias entre 2024 y 2025, distribución estatal y dos razones descriptivas: colocados/atendidos y colocados/puestos de trabajo.

El análisis censal de INEGI sobre permanencia/rotación en establecimientos se presenta solo como contexto separado: sus cifras corresponden a 2018 y usan otra población y unidad de observación. No se mezclan con los indicadores del SNE.

---

## ⚙️ Herramientas Utilizadas

| Herramienta | Uso |
|---|---|
| **Python** | Preparación y análisis |
| **Pandas** | Limpieza, agregaciones y comparación estatal |
| **NumPy** | Cálculo de variaciones |
| **Matplotlib** | Gráficas de tendencias y estados |
| **Jupyter Notebook** | Análisis documentado y reproducible |

---

## 📊 Resultados principales

En 2025 el conjunto reportó **610,408 personas atendidas**, **167,911 colocaciones** y **841,134 puestos de trabajo**. Frente a 2024, la atención aumentó **6.4%**, mientras las colocaciones disminuyeron **3.2%** y los puestos registrados **4.5%**. La razón colocados/atendidos pasó de **30.2% a 27.5%**.

Guanajuato registró el mayor número de colocaciones en 2025 (**34,248**), seguido por Coahuila (**15,478**) y Ciudad de México (**14,725**). Estos volúmenes no miden por sí solos la probabilidad individual de conseguir empleo: no se dispone de personas únicas ni de seguimiento de cada vacante.

---

## ⚠️ Limitaciones

- El archivo no es mensual: reporta acumulados anuales a diciembre y un corte parcial a julio de 2026. No se compara 2026 directamente con años completos.
- “Puestos de trabajo” y “colocados” describen los servicios del SNE; no equivalen al total de vacantes o contrataciones del mercado laboral mexicano.
- Los cocientes colocados/atendidos y colocados/puestos son indicadores descriptivos, no tasas de éxito de personas únicas ni tasas de cobertura de vacantes.
- El archivo no mide bajas, permanencia, antigüedad ni motivos de salida; por ello no permite calcular rotación de personal empresarial. El dato censal de INEGI se reporta aparte y corresponde a 2018.
- El campo `instancias_empleadoras` tiene datos desde 2025; no se usa para comparar toda la serie.
- La entidad con clave 9 cambia de “Distrito Federal” a “Ciudad de Mexico” en el histórico; se normaliza por clave y se conserva el nombre más reciente.

---

## ▶️ Cómo reproducirlo

1. Instala las dependencias de `requirements.txt`.
2. Abre `analisis_vacantes_colocacion.ipynb` en Jupyter o VS Code.
3. Ejecuta las celdas en orden desde esta carpeta.
4. El notebook lee `datos/bolsa_trabajo.csv` y genera tablas y gráficas en `resultados/` y `graficas/`.

## Fuentes

- STPS, **Bolsa de trabajo**, Servicios de vinculación laboral, datos.gob.mx. Archivo CSV descargado el 30 de diciembre de 2026; datos disponibles hasta julio de 2026. Licencia CC BY 4.0. [Recurso oficial](https://www.datos.gob.mx/dataset/servicios_vinculacion_laboral/resource/08c951f2-556a-4afc-8b61-9374c530ebb7).
- INEGI, **Características del personal ocupado. Censos Económicos 2019**. [Publicación](https://www.inegi.org.mx/contenidos/productos/prod_serv/contenidos/espanol/bvinegi/productos/nueva_estruc/889463900085.pdf).
