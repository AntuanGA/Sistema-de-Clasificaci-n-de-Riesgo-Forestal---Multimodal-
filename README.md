# 🔥 [Incendios-Sentinel]: Lo que el satélite no te cuenta (y lo que me costó aprender)

Pensaba que predecir la gravedad de un incendio era "soplar y hacer botellas": coges unos datos de Kaggle, los pasas por un modelo y listo.

Spoiler: No era así en absoluto 😅.

Me he pasado semanas "en el barro", peleándome con coordenadas que no encajaban y descargando imágenes de satélite Sentinel-2 que parecían no querer hablarse con mi base de datos SQL.

Pero de eso trata esto, ¿no? De ensuciarse las manos para que los datos digan algo de verdad.

🧠 El Concepto: Escuchar y Mirar
La mayoría se queda en la superficie de una tabla de Excel.
Yo quería que mi IA no solo "leyera" números, sino que "viera" el bosque.

He creado un sistema híbrido:

El oído: Datos tabulares que captan sensores.

La vista: Imágenes reales de satélite para entender el contexto.

🛠️ Mi Stack (El cinturón de herramientas)
No hace falta complicarse la vida, pero sí usar lo que funciona:

Python (Pandas/Numpy): Mi navaja suiza para el 80% del trabajo.

SQL: Donde puse orden al caos de los datos históricos. 🧹

Random Forest & TensorFlow: Empecé con lo clásico y terminé dándole "cerebro" multimodal con redes neuronales. 🤖

🚀 El camino (Y dónde me di los cabezazos)
1. La limpieza no es opcional 🧼
Vincular imágenes Sentinel-2 con datos de Kaggle mediante coordenadas geográficas fue un rompecabezas. Creé un Master Dataset de 9 columnas clave, pero llegar a ese resumen me hizo sudar más que el propio entrenamiento del modelo.

2. La frustración del 50% 📉
Mi primer modelo tenía un 50% de accuracy. Básicamente, era como lanzar una moneda al aire.
¿El problema? El desbalanceo. Hay pocos incendios graves, pero son los que importan.

3. La victoria del 63% 🏆
Apliqué Undersampling para priorizar esos casos críticos. Pasamos al 63%.
No es un 99%, pero en el mundo real, pelear cada punto porcentual es donde realmente aprendes.

💡 Lo que me llevo de este proyecto
Los datos están sucios: Si no pasas el 80% del tiempo limpiando, algo estás haciendo mal. ☕

El Random Forest es un aliado fiel: Pero cuando le añades "visión" con Deep Learning, juegas en otra liga. 🚀

Mejor fallar en lo pequeño: Aprendí que prefiero que el modelo se equivoque en un incendio leve si eso significa que no se le escapa ni uno grave. 🧠

📂 ¿Qué hay en este repo?
data_prep.sql: El jabón con el que limpié los datos.

random_forest_training.py: El modelo base donde empezó todo.

Inference_Multimodal.py: El "cerebro" final que une imagen y dato.
