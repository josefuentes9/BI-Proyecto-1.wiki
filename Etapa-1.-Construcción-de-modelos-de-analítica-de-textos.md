# Enunciado.

El desarrollo de soluciones analíticas basadas en modelos analíticos para una organización incluye la participación de diferentes roles. En particular, en ese proceso de desarrollo, haremos énfasis en los roles del científico de datos, ingeniero de datos e ingeniero de
software. El científico de datos tiene la responsabilidad de seguir un proceso replicable y de calidad, para entender los datos, prepararlos, construir el modelo analítico y evaluarlo, tanto a nivel cuantitativo como cualitativo. Este proceso se realizado en gran medida en la etapa 1 de este proyecto. Por su parte, el ingeniero de datos tiene la responsabilidad de tomar el resultado entregado por el científico de datos, completarlo incluyendo elementos como pruebas, organización de código, validación de atributos de calidad (e.g., eficiencia), además de persistir el modelo generado en un repositorio específico para este fin. Adicionalmente, deben extender el código para incluir el registro o log, que permita en caso de falla, revisar las entradas al modelo, los datos utilizados para el entrenamiento y prueba del modelo y el resultado de la preparación. Finalmente, el ingeniero de software toma ese
resultado como entrada de la aplicación web o móvil que debe diseñar y construir. Esta aplicación es utilizada por el usuario final para ingresar su solicitud al modelo, interactuar con el resultado y apoyar sus acciones o decisiones.

# Objetivos.

* Aplicar la metodología de analítica de textos para la construcción de soluciones de analítica alineadas con los objetivos de organizaciones en un contexto de aplicación.
 
* Planear la interacción con un grupo interdisciplinario para identificar usuarios y posibles herramientas a desarrollar que faciliten la interacción del resultado del modelo analítico desarrollado.

# Descripción de la etapa 1.
En esta etapa desempeñan principalmente el rol de científico de datos. Cada grupo debe trabajar con reseñas de sitios turísticos y calificaciones dadas a los mismos para construir un modelo analítico que permita realizar la calificación automática de nuevas reseñas, con un alto nivel de precisión y de sensibilidad (recall). De igual manera, deben describir las palabras seleccionadas para representar las reseñas, las cuales corresponden a las variables a utilizar en el modelo analítico.

# Entendimiento del negocio y enfoque analítico.

#### a)	Definición de los objetivos y criterios de éxito desde el punto de vista del negocio. En este punto debe incluir para uno de los actores del sector turismo el que se enmarca este proyecto, el impacto que puede tener en Colombia este proyecto.

Definicion de objetivos:
* Mejorar la eficiencia y precisión en la toma de decisiones relacionadas con el sector turismo en Colombia.
* Optimizar la experiencia del usuario final al proporcionar herramientas analíticas intuitivas y de fácil acceso.
* Incrementar la competitividad de las empresas turísticas colombianas al permitirles utilizar datos para personalizar y mejorar sus servicios.
* Facilitar la identificación de tendencias y patrones en el comportamiento de los turistas, lo que puede ayudar a desarrollar estrategias de marketing más efectivas.

* Impulsar el crecimiento económico del sector turismo en Colombia al aumentar la satisfacción del cliente y promover la retención de clientes.

Criterios de exito:

* Mejora en la precisión de las predicciones y recomendaciones ofrecidas por el modelo analítico.
* Incremento en la satisfacción del cliente y retroalimentación positiva de los usuarios finales.
* Aumento en los ingresos generados por las empresas turísticas que utilizan la solución analítica desarrollada.

Impacto que puede tener en Colombia este proyecto:

* La implementación de soluciones analíticas puede ayudar a las empresas turísticas colombianas a competir de manera más efectiva a nivel nacional e internacional al ofrecer servicios más personalizados y adaptados a las necesidades de los turistas. Este tambien podria generar  el crecimiento del sector turismo como resultado de la mejora en la calidad de los servicios y la experiencia del usuario, lo cual, puede conducir a la creación de nuevos empleos en diversas áreas, desde la atención al cliente hasta el análisis de datos. Por ultimo, esto podria contribuir al desarrollo económico de regiones específicas del país, promoviendo la inversión en infraestructura turística y generando oportunidades de empleo en áreas que históricamente han sido menos desarrolladas.

#### b)	Descripción del enfoque analítico para alcanzar los objetivos del negocio.

Para alcanzar los objetivos de negocio se propone un enfoque dividido en varias etapas clave.

La primera seria la de Entendimiento del negocio y definición de objetivos: 

En esta etapa, es crucial entender las necesidades específicas del sector turismo en Colombia, así como los desafíos y oportunidades existentes. Se deben definir claramente los objetivos del proyecto, como mejorar la eficiencia en la toma de decisiones, personalizar la experiencia del usuario, y aumentar la competitividad de las empresas turísticas.

La segunda seria la recopilacion y preparacion de los datos

En esta etapa, se recolectan y preparan los datos relevantes para el análisis. En este caso serian las reviews y sus calificaciones.

La tercera etapa seria hacer un analisis exploratorio de los datos:

En esta etapa se busca identificar patrones, tendencias y relaciones significativas. Esto puede implicar el uso de técnicas estadísticas y visualización de datos para comprender mejor el comportamiento de los turistas, las preferencias de los clientes y otros factores relevantes.

La cuarta etapa seria la validacion y evaluacion de los modelos analiticos implementados:

En esta etapa se validan y evalúan los modelos analíticos para garantizar su precisión y relevancia en la toma de decisiones. Esto puede implicar el uso de conjuntos de datos de prueba y técnicas de validación cruzada para evaluar el rendimiento de los modelos en situaciones del mundo real.

La quinta y ultima etapa seria la implementacion y despliegue de la solucion la cual posteriormente hacer monitoreos y mantenimiento.

#### c)	Nombres de los estudiantes del curso de estadística con los cuales va a interactuar para validar el enfoque que le está dando el proyecto, a nivel de actor del sector que se verá beneficiado del proyecto, los impactos esperados y la formalidad a utilizar al momento de presentar resultados del modelo analítico construido. Adicionalmente, debe incluir a nivel de planeación, la fecha en que se reunirá con esos estudiantes y el canal que utilizará para socializar el resultado de esta etapa 1 e iniciar el trabajo de la etapa2. Incluya los elementos solicitados en la siguiente tabla:

Nombres de los estudiantes del curso de estadística:

* Matias Bayona Henao

* Laura Rivera Zuluaga

Runion socializacion de los resultados e iniciar el trabajo de la etapa 2: 08/04/2024
|Oportunidad/Problema Negocio | La oportunidad de   negocio identificada es mejorar la eficiencia en la toma de decisiones y la   personalización de la experiencia del usuario en el sector turismo de   Colombia. Un problema específico es la falta de herramientas analíticas que   permitan a las empresas turísticas comprender mejor las necesidades y   preferencias de los turistas, así como optimizar sus servicios para   satisfacer esas demandas de manera más efectiva.
-- | --
Enfoque analítico (Descripción   del requerimiento desde el punto de vista de aprendizaje automático) e   incluya las técnicas y algoritmos que propone utilizar. | Para abordar esta oportunidad, se propone utilizar técnicas   avanzadas de aprendizaje automático que puedan procesar grandes volúmenes de   datos y generar insights útiles para las empresas turísticas. Algunas de las   técnicas y algoritmos que se pueden utilizar incluyen:   Regresión logística y lineal, Multinomial Naive Bayes, Random Forest y   Nearest Neighbours: Para predecir variables como que features son las que un   usuario más evalúa en una reseña.
Organización y rol dentro de   ella que se beneficia con la oportunidad definida | La organización   beneficiada con esta oportunidad es la industria turística en Colombia,   incluyendo hoteles, agencias de viajes, aerolíneas, empresas de transporte y   atracciones turísticas. Dentro de estas organizaciones, los roles que se   beneficiarían incluyen gerentes de marketing, gerentes de operaciones,   analistas de datos y directores de experiencia del cliente.
Contacto con experto externo   al proyecto y detalles de la planeación | Se planea establecer   contacto con expertos en análisis de datos y aprendizaje automático,   preferiblemente con experiencia específica en la industria turística o en   proyectos similares en otros sectores.


# Entendimiento y preparación de los datos.

Al cargar el dataset podemos observar que existen 2 columnas una con el Review o comentario acerca del hotel o lugar en donde estuvieron los usuarios y la segunda con una calificacion dada al sitio. A continuacion vamos a evaluar los requerimientos de completitud, unicidad, consistencia, validez asi como ver que tan sesgado pueden estar los datos seleccionados para apartir de ello identificar las actividades de preparación que requieren los datos.

Podemos observar que exiten 7875 registros en los datos con 2 columnas asociadas la primera, los reviews y la segunda el class que se puede definir como la calificacion dada al sitio

* Unicidad
Se encontraron 109 registros duplicados por lo que se procedera a eliminar estos registros ya que es muy minima la cantidad de registros duplicados.

* Completitud
Podemos ver que los datos estan completos sin ningun campo faltante o nulo por lo tanto no tendremos que hacer eliminacion de datos nulos dentro del set de datos

* Consistencia
Podemos ver que los datos no presentan problemas de consistencia en cuanto al tipo de variables manejados dentro de cada columna ya que tienen los tipos de atributos que deberian tener

* Validez
Corraboramos una vez mas que la validez en el set de datos no se incumple ya que las calificaciones tienen que ser menores o iguales a 5 y al revisar esto no hay ninguna review que exceda esa calificacion asi mismo no existe como tal un formato para las reviews por lo que cualquier tipo de string es aceptado

* Sesgo
Podemos ver que existe un poco de sesgo en los datos ya que hay una diferencia muy grande en cuanto la cantidad de reviews de calificacion 5 vs los de 1, 2, 3. Sin embargo no podemos solucionar esto puesto que requeririamos generar mas reviews para completar el dataset y que no haya tanto sesgo entre las calificaciones

* Limpieza de datos

* Para la limpieza de datos primero se eliminaran los datos duplicados y despues se procedera a eliminar los simbolos puesto que estos no representan mucha informacion, sin embargo se mantendran los emoticonos puesto que estos son una forma de expresar sentimientos. Asi mismo se procedera a tokenizar cada palabra y se quitaran los stopwords que son palabras que se repiten mucho pero que en general no dicen mucho del sentimiento detras del texto. Luego construiremos un bag of words basado en el numero de veces que se repite una palabra en el documento para saber cuales son las mas relevantes y se procedera a  analizar datos de texto, donde  a menudo nos encontramos con palabras que aparecen en varios documentos de ambas clases. Estas palabras que ocurren con frecuencia típicamente no contienen información útil o discriminatoria. La frecuencia de término-inversa de frecuencia de documento (tf-idf), que utilizarmeos para reducir el peso de estas palabras que ocurren con frecuencia en los vectores de características, se define como el producto de la frecuencia del término y la frecuencia inversa del documento.

# Modelado y evaluación.

Para el modelado y evaluacion primeros se usaran los 4 modelos mencionados anteriormente en el enfoque analitico para ver cual es el que tiene un mayor puntaje en precision, f1-score y recall con el fin de usar el mas preciso de todos asi mismo se utilizara un set de datos de prueba para que estos generen calificaciones de las reviews proporcionados y evaluar que tan correctos pueden ser.

A continuacion se presentaran las razones por las que se escogieron estos 4 algoritmos

* Se escogio El modelo logistico de regresion ya que es una opcion atractiva para el proyecto analítico en el sector turismo en Colombia debido a su capacidad para predecir variables binarias de manera eficiente, interpretar probabilidades, su flexibilidad y robustez, así como su amplia aplicabilidad en diversas situaciones dentro de la industria turística.

* Se escogio el modelo de Naive Bayes debido a su eficiencia computacional, simplicidad, capacidad para manejar datos desbalanceados y categóricos, así como su buen desempeño en conjuntos de datos pequeños.

* Se escogio el modelo de Random forest debido a su alta precisión, capacidad para manejar datos desbalanceados, flexibilidad, robustez y escalabilidad. Al implementar este modelo, las empresas turísticas pueden obtener insights más precisos y útiles para mejorar la experiencia del cliente, optimizar sus servicios y tomar decisiones informadas basadas en datos.

* Se escogio Near Neighbout implicidad, flexibilidad y capacidad para capturar patrones locales en los datos. Sin embargo, este posee limitaciones que pueden llegar a afectar los resultados.

https://github.com/josefuentes9/BI-Proyecto-1/blob/main/Proyecto1_Algoritmo_1.ipynb

# Resultados.

Como se pudo ver en el Jupyter notebook tuvimos resultados muy buenos en cuanto a la precision, recall y f1-score en los  algoritmos de random forest, logisitic regresion y Naive Bayes, sin embargo en cuanto al algoritmo de Nearest Neighbour este tuvo una precision, recall y f1-score demasiado bajos ya que seria mas acertado tirar una moneda y acertar la calificacion de los reviews si se usa Nearest Neighbour. Ademas se crearon graficos de torta y word cloud para poder ver la distribucion de las reseñas y tambien las palabras mas usadas en cada calificacion, de esto podemos sacar informacion como que cosas son las que mas evaluan los usuarios a la hora de viajar a un sitio. En este caso las palabras mas comunes fueron Hotel, Habitacion, Personal, Servicio, Restaurante - Comida, Ciudad - Lugar. Por lo tanto serian características de sitios turísticos que los hacen atractivos para turistas y que pueden generar una impresion negativo o positiva en una review. haciendo que estas que caracteristicas sean un aspecto a mejorar si quieren atraer mas turistas. Por ultimo, pudimos observar que hay un sesgo en los datos puesto que existen mas reviews positivas que negativas lo que hace dificil identificar la calificacion de una review.

Gracias a los resultados de este analisis pudimos Incrementar la competitividad de las empresas turísticas colombianas al permitirles utilizar datos para personalizar y mejorar sus servicios. ya que como se menciono anteriormente en las palabras mas comunes de las reseñas podemos ver que es lo que verdaderamente afecta al usuario lo que puede usarlo para mejorar sus servicios o personalizar estos. Ademas se logro facilitar las tendencias y patrones en el comportamiento de los turistas.

https://github.com/josefuentes9/BI-Proyecto-1/blob/main/Proyecto1_Algoritmo_1.ipynb

Video: https://youtu.be/SPBidr470gg

# Mapa de actores relacionado con el producto de datos creado.

Rol dentro de la empresa | Tipo de actor | Beneficio | Riesgo
-- | -- | -- | --
Cadenas hoteleras | Usuario-cliente- Proveedor | Apoya la labor dar un servicio   de calidad así como tener información de los clientes | Si el modelo es preciso puede   llegar a dar información no veraz en las cuales no hay que mejorar o asignar   dinero para la mejora
COTELCO | Financiador | Asignación de presupuesto basado   en los sitios que tienen mas probabilidad de generar ganancias. | En caso de que el modelo no   funcione generaría perdidas por la mala asignación de fondos.
Turista | Beneficiado | Recibe un servicio mejorado a   la hora de viajar a diferentes partes ya que los hoteles con la información proveerán   un mejor servicio en cuanto a las características que haya que mejorar | El turista deja reseñas   negativas acerca del sitio que puede influenciar a personas en el futuro a no   volver a ese sitio.


# Sustentación y evaluación del aporte individual.

*Entendimiento y limpieza de datos: https://github.com/josefuentes9/BI-Proyecto-1/blob/main/EntendimientoyLimpieza.csv

* Logistic Regresion: https://github.com/josefuentes9/BI-Proyecto-1/blob/main/Review_clasifiedLogisticRegresion.csv

* Multinomial Naive Bayes: https://github.com/josefuentes9/BI-Proyecto-1/blob/main/Review_clasifiedMultinomialNaiveBayes.csv

* Random Forest: https://github.com/josefuentes9/BI-Proyecto-1/blob/main/Review_clasifiedRandomforest.csv

* Nearest Neighbors: https://github.com/josefuentes9/BI-Proyecto-1/blob/main/Review_clasifiedK-NearestNeighborsClassifier.csv
