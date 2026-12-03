<h1 align="center">Gladys Vanesa Márquez Guzmán</h1>

<p align="center">
  <b>Científica de Datos</b> · Machine Learning · Python · SQL<br>
  Más de 10 años en Calidad, Riesgos y Cumplimiento Regulatorio · Dispositivos Médicos y Farma
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/gladysvanesamg"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:gladys.v.marquez.g@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
  <img src="https://img.shields.io/badge/Chile-Remoto%20%7C%20H%C3%ADbrido-555555?style=for-the-badge" alt="Chile - Remoto o híbrido">
</p>

<p align="center">🇬🇧 <a href="https://github.com/gladysv56/gladysv56/blob/main/README.md">English version</a></p>

---

## 👩‍🔬 Sobre mí

Ingeniera Química con **más de 10 años en calidad** en las industrias de dispositivos médicos, farmacéutica y cosmética (ISO 13485, FDA 21 CFR 820, BPM). Completé el **Bootcamp de Data Science de TripleTen (2026)**, donde desarrollé proyectos de machine learning de principio a fin en clasificación, regresión y series temporales.

Busco aplicar la ciencia de datos a **calidad, regulatorio y manufactura en industrias reguladas**, uniendo el modelado con un conocimiento profundo de procesos y cumplimiento.

---

## 🛠️ Herramientas

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![LightGBM](https://img.shields.io/badge/LightGBM-2C7A3F?style=flat-square)
![CatBoost](https://img.shields.io/badge/CatBoost-FFCC00?style=flat-square&logoColor=black)
![statsmodels](https://img.shields.io/badge/statsmodels-4051B5?style=flat-square)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=flat-square)
![Seaborn](https://img.shields.io/badge/Seaborn-4C72B0?style=flat-square)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-3F4F75?style=flat-square&logo=plotly&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

**Dominio:** QMS · ISO 13485 · ISO 9001 · FDA 21 CFR 820 · BPM (GMP) · CAPA · Gestión de riesgos (FMEA) · Gestión de cambios

---

## 📂 Proyectos destacados

*Todos los proyectos son individuales: hice yo la limpieza de datos, el análisis, el modelado y la evaluación.*

### 📉 Predicción de fuga de clientes – Interconnect (Telecom)
Identificar a los clientes con riesgo de cancelar para dirigir ofertas de retención.
- Integré cuatro fuentes de datos y definí la variable objetivo a partir de la fecha de baja; excluí variables con fuga de información (TotalCharges).
- Comparé Regresión Logística, Random Forest y LightGBM con pesos de clase y validación cruzada estratificada de 5 folds.
- **Resultado: AUC-ROC 0.866 · Recall 0.813** — contactando al 40% de los clientes se llega al 81% de quienes se van.

`Python` `pandas` `scikit-learn` `LightGBM` · 🔗 [Repositorio](https://github.com/gladysv56/telecom-churn-prediction)

### ⛏️ Predicción de recuperación de oro – Flotación y purificación
Predecir la recuperación de oro en las etapas rougher y final de un proceso industrial.
- Verifiqué la fórmula de recuperación; eliminé registros sin medir y valores anómalos con concentración total en cero (paradas, mantenimiento o fallas de sensores) que podían sesgar el entrenamiento.
- Construí variables por etapa del proceso y evalué con sMAPE ponderado.
- **Resultado: sMAPE 7.25 en prueba** vs. 7.77 del modelo base (Random Forest).

`Python` `pandas` `scikit-learn` `Random Forest` · 🔗 [Repositorio](https://github.com/gladysv56/gold-recovery-prediction)

### 🚕 Pronóstico de demanda de taxis – Series temporales
Predecir los pedidos de taxi de la próxima hora para planificar conductores.
- Remuestreé los datos por hora y analicé tendencia y estacionalidad.
- Creé rezagos y medias móviles sin fuga de datos, con partición cronológica.
- **Resultado: RECM 42.97 en prueba** (objetivo ≤ 48) con CatBoost.

`Python` `statsmodels` `CatBoost` · 🔗 [Repositorio](https://github.com/gladysv56/taxi-demand-forecasting)

### 🚗 App de análisis de vehículos usados (EE.UU.)
Aplicación web interactiva para explorar la relación entre kilometraje y precio de vehículos usados.
- Hice el análisis exploratorio en un notebook y lo convertí en una app con Streamlit y Plotly.
- **Desplegada en Render**: se usa desde el navegador, sin instalar nada.

`Python` `Streamlit` `Plotly` · 🌐 [App en vivo](https://proyecto-sprint-7-j3lq.onrender.com) · 🔗 [Repositorio](https://github.com/gladysv56/proyecto_sprint_7)

### 🎮 Análisis de ventas de videojuegos – Ice Store
Encontrar patrones de éxito de videojuegos para planificar las campañas 2017 de una tienda online.
- Limpié 16.715 registros: tipos de datos, valores ausentes, valores "TBD" y duplicados implícitos.
- Analicé el ciclo de vida de las plataformas (~9–11 años), los géneros y los perfiles por región (NA, EU, JP); probé dos hipótesis con SciPy.
- **Resultado:** recomendé priorizar PS4 y Xbox One y los géneros Action, Sports y Shooter (Role-Playing en Japón).

`Python` `pandas` `Seaborn` `SciPy` · 🔗 [Repositorio](https://github.com/gladysv56/proyecto_videojuegos)

---

<p align="center"><i>Abierta a roles de Científica de Datos y Analista de Datos en Chile y en equipos internacionales remotos o híbridos.</i></p>
