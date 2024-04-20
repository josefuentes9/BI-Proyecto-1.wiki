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
