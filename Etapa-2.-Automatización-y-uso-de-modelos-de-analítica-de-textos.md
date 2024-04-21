## 1. Proceso de automatización del proceso de preparación de datos, construcción del modelo, persistencia del modelo y acceso por medio de API:

a) Preparación de Datos:
* Extracción de datos de las fuentes relevantes del sector turismo en Colombia.
* Limpieza y transformación de datos para garantizar la consistencia y calidad.

b) Construcción del Modelo:

* Selección del algoritmo de aprendizaje automático adecuado según los objetivos del negocio y la naturaleza de los datos.
* Entrenamiento del modelo utilizando los datos preparados.
* Validación cruzada para evaluar el rendimiento del modelo y ajustar los hiperparámetros si es necesario.
* Creación del pipeline y guardado en un archivo pickle-

c) Persistencia del Modelo:
* Guardado del modelo entrenado en un repositorio específico para su posterior acceso y uso. También los datos recogidos se guardan en una base de datos SQLite relacional ya que ofrece una estructura organizada y coherente para almacenar datos, lo que facilita consultas complejas y garantiza la integridad de los datos mediante la aplicación de restricciones y relaciones.

d) Desarrollo de la API con Flask:
* Utilización del framework Flask para el desarrollo de la API web.
* Definición de rutas y métodos para interactuar con el modelo. (@app.route('/'), @app.route('/results', methods=['POST']), '/thanks', methods=['POST'])
* Implementación de endpoints para recibir solicitudes de los usuarios y devolver respuestas basadas en las predicciones del modelo.

Codigo de los pipelines implementados en el Notebook: https://github.com/josefuentes9/BI-Proyecto-1/blob/main/Proyecto1_Algoritmo_1_Parte_2.ipynb
Codigo de la aplicacion: https://github.com/josefuentes9/BI-Proyecto-1/tree/main/BI-Project1
## 2. Desarrollo de la aplicación y justificación.

Se definió que el usuario/rol de la organización que utilizará la aplicación será cualquier entidad o empresa vinculada a la gestión de servicios turísticos, como hoteles, agencias de viajes, plataformas de reserva en línea, destinos turísticos, entre otros. Estas entidades podrían emplear la aplicación para analizar y comprender mejor las opiniones de los clientes, identificar áreas de mejora y tomar decisiones informadas para mejorar la experiencia del cliente, aumentando así su satisfacción y fidelidad. 

Además, esta aplicación permitirá a la organización solicitar información sobre la opinión de los clientes acerca de su estadía, y en función de esas opiniones, determinar si se trata de una recomendación o si los clientes no están satisfechos. Esto permitirá mejorar en las áreas mencionadas por los clientes antes de que estos publiquen una revisión, lo que a su vez mejorará la calificación futura otorgada por los siguientes clientes. 

Esta retroalimentación continua de los clientes es fundamental para la mejora continua de los servicios turísticos ofrecidos por la organización, fortaleciendo así su reputación en el mercado turístico al demostrar su compromiso con la calidad y la satisfacción del cliente

Esto podría tener un impacto significativo en varios frentes. En primer lugar, en el área de marketing, ya que tener revisiones positivas implicaría que el lugar es de alta calidad, lo que facilitaría su promoción y venta al mostrar esas críticas favorables. Además, en el ámbito económico, el aumento en el número de clientes resultaría en mayores ingresos para los negocios, lo que impulsaría su rentabilidad y crecimiento

## 3. Resultados
La aplicación MVP desarrollada es una página para dejar comentarios o reseñas sobre el lugar. Al ingresar una reseña, el usuario proporcionará una calificación y tendrá la opción de confirmar si la evaluación del modelo es precisa o no. Si se confirma como precisa, el modelo guardará la información junto con la calificación proporcionada en una base de datos SQLite. Estos datos se utilizarán para retroalimentar el modelo y mejorar la precisión de las predicciones. Esta elección se hizo debido a la falta de datos de entrenamiento; capturar más datos ayudará a obtener estimaciones más precisas. En una segunda etapa, se eliminará el botón de confirmación y se dejará solo el espacio para escribir la reseña. Esto sería ventajoso para el turista, ya que no tendría que escribir explícitamente la calificación; esta se proporcionaría automáticamente y no habría mucha ambigüedad entre las calificaciones. 

A continuación hay imágenes acerca de la aplicación construida:
![image](https://github.com/josefuentes9/BI-Proyecto-1/assets/53950964/d38f3dc4-b09f-4a4c-947d-c15e3a1c37f0)
![image](https://github.com/josefuentes9/BI-Proyecto-1/assets/53950964/24c1e0d3-cd94-4d6a-b9ae-8616ada17ed8)
![image](https://github.com/josefuentes9/BI-Proyecto-1/assets/53950964/a6c74775-433c-44c7-9e04-0cefa2cb16f0)

Video Parte 2: https://youtu.be/JBseEpik578



