## zuber-taxi-analysis
Análisis de viajes de taxi en Chicago – Zuber 🚕

## Proyecto aprobado | TripleTen – Bootcamp de Data Science

## 📌  Descripción del proyecto

Zuber es una empresa de viajes compartidos que planea iniciar operaciones en Chicago. El objetivo de este proyecto fue analizar el mercado de taxis de la ciudad, identificar patrones de competencia y movilidad, y evaluar las diferencias en la duración de los viajes según las condiciones meteorológicas.

## 🎯 Objetivos

Identificar las empresas de taxis con mayor cantidad de viajes.

Determinar los barrios con mayor promedio de viajes finalizados.

Analizar las condiciones meteorológicas.

Comparar la duración de los viajes entre Loop y el Aeropuerto Internacional O'Hare.

Formular y comprobar una hipótesis estadística sobre la duración de los viajes.

## 🛠️ Herramientas y tecnologías

Python

Pandas

Matplotlib

SciPy

Jupyter Notebook

## 📊 Desarrollo del análisis

1. Análisis de empresas de taxis
Se analizaron 64 empresas de taxis correspondientes al 15 y 16 de noviembre de 2017, identificando a Flash Cab como la empresa con mayor actividad, con 19.558 viajes.

2. Análisis de barrios

Se analizaron 94 barrios de Chicago para identificar los principales destinos de los pasajeros. Los diez barrios principales concentran el 76,69 % del promedio total de viajes finalizados.

3. Análisis de condiciones meteorológicas

Se estudiaron los viajes realizados los sábados de noviembre de 2017 entre Loop y el Aeropuerto Internacional O'Hare.

Se realizó limpieza de datos, eliminando 197 registros duplicados y excluyendo 6 viajes con duración igual a cero. La muestra final quedó conformada por 865 registros:

Condiciones desfavorables (Bad): 148 viajes.

Condiciones favorables (Good): 717 viajes.

4. Prueba de hipótesis

Se aplicó la prueba de Levene para evaluar la igualdad de varianzas y posteriormente la prueba t de Student para dos muestras independientes.

## 📈 Principales resultados

Flash Cab registró 19.558 viajes, liderando el grupo de empresas analizadas.

Los barrios Loop, River North y Streeterville presentaron los mayores promedios de viajes finalizados.

Los viajes en condiciones desfavorables registraron una duración promedio de 40,15 minutos.

Los viajes en condiciones favorables registraron una duración promedio de 34,15 minutos.

La diferencia entre ambos promedios fue de 6 minutos (17,57 %).

Resultado estadístico:

Prueba de Levene: p = 0,81952.

Estadístico t: 5,29148.

Valor p: 1,5394e-07.

Nivel de significación: 0,05.

Se rechazó la hipótesis nula y se encontró evidencia estadística de diferencias en la duración promedio de los viajes según las condiciones meteorológicas.

Los resultados muestran una asociación entre las condiciones meteorológicas desfavorables y mayores tiempos de desplazamiento, sin demostrar que el clima sea la única causa.

## 💡 Conclusiones y recomendaciones

El análisis permitió identificar los principales competidores del mercado de taxis de Chicago, reconocer los barrios con mayor promedio de viajes finalizados y comprobar diferencias estadísticamente significativas en los tiempos de desplazamiento según las condiciones meteorológicas.

Se recomienda considerar estos resultados para la planificación operativa, el análisis de la competencia y la estimación de los tiempos de viaje de Zuber.

## 📁 Contenido del repositorio

notebook.ipynb: desarrollo del análisis, procesamiento de datos, visualizaciones, pruebas estadísticas y conclusiones.

Nota: Los conjuntos de datos originales fueron proporcionados por TripleTen y se utilizaron desde el entorno de trabajo del bootcamp. Para reproducir el notebook fuera de ese entorno será necesario disponer de los archivos CSV y adaptar sus rutas de lectura.

## 🎓 Formación

Proyecto desarrollado como parte del Bootcamp de Data Science de TripleTen.

Estado: Proyecto aprobado en la segunda iteración de revisión.
