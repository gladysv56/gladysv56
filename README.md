# Gladys Vanesa Márquez Guzmán

**Científica de Datos | Calidad y Cumplimiento | Dispositivos Médicos e Industrias Reguladas**

Ingeniera Química con más de 10 años en calidad en las industrias de dispositivos médicos, farmacéutica y cosmética. Completé el bootcamp de Data Science de TripleTen (2026), donde desarrollé proyectos de machine learning de principio a fin en clasificación, regresión y series temporales. Busco aplicar la ciencia de datos a calidad, regulatorio y manufactura en industrias reguladas.

📍 Chile · [LinkedIn](https://www.linkedin.com/in/gladysvanesamg) · gladys.v.marquez.g@gmail.com

---

## Proyectos destacados

Todos los proyectos son individuales: hice yo la limpieza de datos, el análisis, el modelado y la evaluación.

| Proyecto | Problema | Herramientas | Resultado | Evidencia |
|---|---|---|---|---|
| **Predicción de fuga de clientes – Interconnect** | Identificar a los clientes de una telecom con riesgo de cancelar, para dirigir ofertas de retención | Python, pandas, scikit-learn, LightGBM | **AUC-ROC 0.866**, Recall 0.813; contactando al 40% de los clientes se llega al 81% de quienes se van | [Repositorio](https://github.com/gladysv56/telecom-churn-prediction) |
| **Predicción de recuperación de oro** | Predecir la recuperación de oro en las etapas rougher y final de un proceso de flotación y purificación | Python, pandas, scikit-learn (Random Forest) | **sMAPE 7.25** en prueba vs. 7.77 del modelo base | [Repositorio](https://github.com/gladysv56/gold-recovery-prediction) |
| **Pronóstico de demanda de taxis** | Predecir los pedidos de taxi de la próxima hora para planificar conductores | Python, statsmodels, CatBoost | **RECM 42.97** en prueba (objetivo ≤ 48) | [Repositorio](https://github.com/gladysv56/taxi-demand-forecasting) |
| **App de análisis de vehículos usados (EE.UU.)** | Explorar de forma interactiva la relación entre kilometraje y precio de vehículos usados | Python, pandas, Streamlit, Plotly Express, Render | App web desplegada con histograma de odómetro y gráfico odómetro vs. precio | [App en vivo](https://proyecto-sprint-7-j3lq.onrender.com) · [Repositorio](https://github.com/gladysv56/proyecto_sprint_7) |
| **Análisis de ventas de videojuegos** | Encontrar patrones de éxito de videojuegos para planificar campañas de una tienda online | Python, pandas, Matplotlib, Seaborn, SciPy | Recomendación para 2017: priorizar PS4 y Xbox One y los géneros Action, Sports y Shooter (Role-Playing en Japón) | [Repositorio](https://github.com/gladysv56/proyecto_videojuegos) |

### Qué hice en cada proyecto

**Fuga de clientes (Interconnect)**
- Integré cuatro fuentes de datos y definí la variable objetivo a partir de la fecha de baja.
- Excluí variables con fuga de información (TotalCharges).
- Comparé Regresión Logística, Random Forest y LightGBM con pesos de clase y validación cruzada estratificada de 5 folds.

**Recuperación de oro**
-  Verifiqué la fórmula de recuperación y eliminé registros sin medir y valores anómalos con concentración total en cero (paradas, mantenimiento o fallas de sensores), que podían sesgar el entrenamiento.
- Construí variables por etapa del proceso y evalué con sMAPE ponderado.

**Demanda de taxis**
- Remuestreé los datos por hora y analicé tendencia y estacionalidad.
- Creé rezagos y medias móviles sin fuga de datos, con partición cronológica.

**App de vehículos usados**
- Hice el análisis exploratorio en un notebook y lo convertí en una app interactiva con Streamlit y Plotly.
- Desplegué la app en Render para que se pueda usar desde el navegador, sin instalar nada.

**Ventas de videojuegos (Ice Store)**
- Limpié un dataset de 16,715 registros: tipos de datos, valores ausentes, valores "TBD" y duplicados implícitos.
- Analicé el ciclo de vida de las plataformas (~9–11 años), las ventas por género y los perfiles por región (NA, EU, JP).
- Evalué el impacto de las reseñas en las ventas y probé dos hipótesis sobre calificaciones de usuarios con SciPy.

---

## Habilidades

**Programación y datos:** Python, pandas, NumPy, SQL
**Machine learning:** scikit-learn, LightGBM, CatBoost, statsmodels · clasificación, regresión, series temporales, validación cruzada, ajuste de hiperparámetros, desbalance de clases
**Visualización y herramientas:** Matplotlib, Seaborn, Streamlit, Jupyter, Git/GitHub
**Dominio:** QMS, ISO 13485, ISO 9001, FDA 21 CFR 820, CAPA, gestión de riesgos (FMEA), gestión de cambios
