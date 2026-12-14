## 🚕 Análisis de viajes de taxi en Chicago – Zuber

## 📌  Descripción del proyecto

Proyecto de análisis de datos desarrollado como parte de mi formación en Data Science en TripleTen.

Zuber es una empresa de viajes compartidos que planea iniciar operaciones en Chicago. El objetivo del análisis es identificar patrones de movilidad, estudiar el comportamiento de las empresas competidoras y evaluar si las condiciones meteorológicas influyen en la duración de los viajes.

## 🎯 Objetivos

Identificar las empresas de taxis con mayor cantidad de viajes.

Reconocer los barrios con mayor actividad de transporte.

Analizar patrones de movilidad en Chicago.

Evaluar si existe una diferencia estadísticamente significativa en la duración de los viajes según las condiciones meteorológicas.

## 🛠️ Herramientas y tecnologías

Python: desarrollo del análisis.

Pandas: limpieza, transformación y manipulación de datos.

Matplotlib: visualización de datos.

SciPy: pruebas estadísticas.

SQL: consulta y exploración de datos.

Jupyter Notebook: desarrollo y documentación del análisis.

## 🔍 Desarrollo del proyecto

1. Exploración y preparación de datos

Revisión de la estructura de los conjuntos de datos, identificación de inconsistencias, tratamiento de registros duplicados y preparación de la información para el análisis.

2. Análisis exploratorio de datos (EDA)

Análisis de las empresas de taxis, los barrios de destino y los patrones de movilidad para identificar tendencias relevantes.

3. Prueba de hipótesis

Se evaluó si la duración promedio de los viajes realizados los sábados desde Loop hasta el Aeropuerto Internacional O'Hare presenta diferencias según las condiciones meteorológicas.

Se formularon dos hipótesis:

Hipótesis nula (H₀): la duración promedio de los viajes es igual en ambos grupos.

Hipótesis alternativa (H₁): la duración promedio de los viajes es diferente entre ambos grupos.

Se aplicó una prueba t de Student para dos muestras independientes, con un nivel de significancia de 0,05.

## 📊 Resultados principales

Después de la depuración se trabajó con 865 registros:

Condiciones meteorológicas desfavorables (Bad): 148 registros.

Condiciones meteorológicas favorables (Good): 717 registros.

Duración promedio en condiciones desfavorables: 40,15 minutos.

Duración promedio en condiciones favorables: 34,15 minutos.

Diferencia observada: aproximadamente 6 minutos.

Resultado de la prueba estadística:

Estadístico t: 5,3023.

Valor p: 2,8592 × 10⁻⁷.

Nivel de significancia: 0,05.

Como el valor p es inferior al nivel de significancia establecido, se rechazó la hipótesis nula. Los resultados muestran evidencia de una diferencia estadísticamente significativa en la duración promedio de los viajes entre ambos grupos.

## 💡 Conclusión

El análisis permitió identificar patrones de movilidad y competencia en el mercado de taxis de Chicago. Además, la prueba estadística evidenció diferencias en la duración promedio de los viajes según las condiciones meteorológicas.

Este proyecto permitió aplicar técnicas de limpieza de datos, análisis exploratorio, visualización e inferencia estadística para responder preguntas de negocio a partir de datos.

## 📁 Archivo del proyecto

notebook.ipynb: notebook con el desarrollo del análisis, las visualizaciones y la prueba de hipótesis.

## 👩‍💻 Autora

Laura Sánchez

Contadora Pública | Data Analytics en formación.

GitHub: LauraSanchez-cmyk
