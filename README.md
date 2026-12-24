# ConnectaTel | Consumo de voz y mensajes en 2024

[![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/meloxddash-ship-it/connectatel-analisis/blob/main/ConnectaTel.ipynb)

¿Cómo distinguir a un cliente que llama muchas veces de uno que hace pocas llamadas largas? Este proyecto del sprint 7 de TripleTen compara los planes Básico y Premium para 4.000 clientes y 40.000 eventos en México y Colombia.

**Resultado principal.** De 96 clientes con minutos atípicos, 73 no pertenecen al grupo de alta frecuencia. El análisis propone probar paquetes de voz según duración y revisar la calidad de las fechas antes de lanzar una campaña.

## Datos y alcance

El archivo [ConnectaTel.ipynb](ConnectaTel.ipynb) incluye exploración, limpieza, validaciones de integridad, agrupación por cliente, histogramas, diagramas de caja, detección por rango intercuartílico, segmentación y recomendaciones.

Los CSV pertenecen al material de práctica y se obtienen en la sección de datasets del proyecto de TripleTen. Para proteger los registros individuales, el repositorio contiene solo el notebook sin salidas y esta guía.

| Archivo | Contenido |
| --- | --- |
| `plans.csv` | Cuotas, capacidad y tarifas de dos planes |
| `users_latam.csv` | Datos de registro y plan contratado |
| `usage.csv` | Eventos de llamada y mensajería |

## Reproducción

1. Abre el enlace a Colab y sube los tres CSV al directorio de trabajo. En Jupyter local puedes colocarlos en `data/` junto al notebook. En TripleTen se leen desde `/datasets/`.
2. Usa Python 3 con pandas, NumPy, Matplotlib, Seaborn e IPython. Si trabajas localmente puedes instalarlos con `python -m pip install jupyterlab pandas numpy matplotlib seaborn`.
3. Reinicia el kernel y ejecuta todas las celdas en orden. Comprueba que aparezcan 4.000 perfiles, 160 clientes distintos para revisión y 278 de alto uso antes del filtro de fechas.
4. Compara el resultado con el escenario que excluye fechas de actividad ausentes o anteriores al alta. El número de clientes de alto uso baja a 183.

Los eventos fechados cubren del 1 de enero al 30 de junio de 2024. Las cifras de consumo acumulado no se pueden comparar directamente con las cuotas mensuales.
