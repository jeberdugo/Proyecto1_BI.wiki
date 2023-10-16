## Entendimiento del negocio y enfoque analítico

| Elemento | Respuesta |
|---|---|
| Oportunidad/problema Negocio | La ONU ha establecido unos Objetivos de Desarrollo Sostenible(ODS) para orientar el desarrollo sostenible de los países, que abarcan temas como la erradicación de la pobreza, la salud y la educación universal, la igualdad de género, el cuidado del medio ambiente, entre otros. Estos objetivos son importantes para Colombia, que enfrenta diversos desafíos sociales, económicos y ambientales. El UNFPA es una agencia de la ONU que apoya el cumplimiento de los ODS relacionados con la población y el desarrollo, especialmente en temas de salud sexual y reproductiva, igualdad de género y juventud. Para ello, el UNFPA realiza procesos de planeación participativa con las comunidades locales, donde recoge sus opiniones y necesidades sobre las problemáticas que les afectan. Sin embargo, el análisis de esta información textual es un proceso complejo que requiere de expertos humanos que clasifiquen los textos según los ODS correspondientes. Esto implica un alto costo de tiempo y recursos, y puede generar errores o sesgos. Por lo tanto, se plantea la oportunidad de desarrollar un modelo de clasificación automática que facilite el trabajo del UNFPA y le permita obtener resultados más rápidos y confiables. |
| Enfoque analítico | Se propone utilizar diferentes modelos de representación de texto y algoritmos de aprendizaje automático. Los modelos de representación de texto son técnicas que transforman el texto en un formato que puede ser procesado por los algoritmos de aprendizaje automático. En este caso, se propone utilizar tres modelos: |
| Organización y rol dentro de ella que se beneficia con la oportunidad definida |     La organización que se beneficia con este proyecto es el UNFPA, que   es el Fondo de Poblaciones de las Naciones Unidas. Su rol es promover el   desarrollo sostenible y los derechos humanos en temas relacionados con la   población y el desarrollo. El UNFPA trabaja con gobiernos, organizaciones   sociales y comunidades locales para diseñar e implementar políticas públicas   que contribuyan al cumplimiento de los ODS. El modelo de clasificación   automática les permitiría tener una herramienta eficiente y efectiva para   analizar la información textual que recogen en sus procesos de planeación   participativa. Así podrían identificar las necesidades y demandas de las   comunidades locales sobre las problemáticas que les afectan, y relacionarlas   con los ODS correspondientes. Esto facilitaría la toma de decisiones basadas   en evidencia y el seguimiento y evaluación de las políticas públicas   implementadas.    |
| Contacto con experto externo al proyecto | Se hizo contacto con el experto Martin Salazar(m.salazar112@uniandes.edu.co) y se agendo una reunión virtual a través de Zoom para el día jueves 19 de Octubre a las 11 de la mañana, con el objetivo de presentar los resultados obtenidos en esta etapa del proyecto. |

## Entendimiento y preparación de los datos

El conjunto de datos proporcionado para este proyecto consta de dos columnas principales. La primera columna, “Textos_espanol”, contiene opiniones que representan la voz de los habitantes locales sobre problemáticas de su entorno particular. La segunda columna, “sdg”, representa el Objetivo de Desarrollo Sostenible (ODS) correspondiente a cada opinión.
Tras un análisis preliminar, se han observado las siguientes características en los datos:

•	Unicidad de los registros: No se han encontrado filas duplicadas en el conjunto de datos, lo que indica que cada registro es una entrada única.

•	Frecuencia de las palabras: Las palabras más mencionadas en las opiniones son preposiciones y conjunciones comunes en español como “de”, “la”, “en”, “los” y “y”. Esto es típico en cualquier análisis de texto y puede no proporcionar mucha información útil para la clasificación.

•	Longitud del texto: Las opiniones presentadas no superan las 38 palabras. Esto sugiere que los textos son relativamente cortos y concisos.

•	Calidad de los datos: Se han identificado registros con datos fuera del formato de texto esperado o con caracteres no correspondientes. Esto subraya la necesidad de un preprocesamiento y limpieza adecuados de los datos antes de su uso en cualquier modelo de aprendizaje automático.

Estos hallazgos proporcionan una visión valiosa para el desarrollo posterior del modelo de clasificación y la aplicación asociada. Es crucial tener en cuenta estas características durante las etapas de preprocesamiento y modelado para garantizar que el modelo final sea preciso y eficaz.
Teniendo en cuenta lo anterior, Para garantizar que los datos estén en un formato adecuado para el análisis, se han decidido los siguientes pasos de preprocesamiento:
•	Cambiar tipo de datos de la columna de textos.
•	Arreglar caracteres: Este paso implica corregir cualquier carácter mal formado o no estándar en el texto. Esto asegura que el texto esté en un formato coherente y legible para el procesamiento posterior.
•	Conservación de stop words: Las stop words son palabras comunes que a menudo no aportan mucho valor al significado del texto, como “de”, “la”, “en”, etc. Sin embargo, en algunos casos, estas palabras pueden ser importantes para capturar el contexto y la estructura del texto. En este caso, los textos son pequeños, por lo que eliminarlas puede llevar a la pérdida de información valiosa, ya que estas palabras a menudo se usan para conectar ideas y dar coherencia al texto

## Modelado y evaluación

En el marco del proyecto de clasificación de opiniones para la Organización de las Naciones Unidas (ONU), se han validado tres modelos de aprendizaje automático, cada uno con una técnica de representación de texto y un algoritmo de clasificación específicos. A continuación, se detallan los modelos y las razones de su elección:

1.	Modelo Bag-of-Words (BOW) con Naive Bayes: El modelo BOW es una técnica simple pero efectiva que transforma el texto en una representación numérica basada en la frecuencia de las palabras en el texto. Este modelo fue emparejado con el algoritmo Naive Bayes debido a su eficacia en tareas de clasificación de texto y su capacidad para manejar un gran número de características, que es típico en la representación BOW.

2.	Modelo One-Hot con Regresión Logística: El modelo One-Hot representa cada palabra como un vector binario en un espacio de alta dimensión. Este modelo fue emparejado con la Regresión Logística, un algoritmo robusto y ampliamente utilizado que puede manejar relaciones no lineales entre las características y la variable objetivo.

3.	Modelo TF-IDF (Term Frequency-Inverse Document Frequency) con Random Forest: El modelo TF-IDF pondera las palabras según su importancia en el documento y en todo el corpus, lo que puede ayudar a resaltar las palabras más relevantes para la clasificación. Este modelo fue emparejado con Random Forest, un algoritmo basado en árboles que puede capturar interacciones complejas entre las características y proporcionar una clasificación precisa.

Cada uno de estos modelos tiene sus propias fortalezas y puede ser más adecuado para ciertos tipos de datos o tareas. La elección de estos modelos se basó en su aplicabilidad a la tarea de clasificación de texto y su capacidad para manejar las características específicas del conjunto de datos del proyecto. La validación de múltiples modelos permite una comparación directa de su rendimiento y facilita la elección del modelo más adecuado para la tarea final.

## Resultados

Se desarrollaron y se evaluaron tres modelos de clasificación de textos con el objetivo de automatizar la interpretación y análisis de la información textual recopilada. Los resultados obtenidos son los siguientes:

1.	Modelo Bag-of-Words (BOW) con Naive Bayes: Este modelo ha demostrado un rendimiento excepcional, con una precisión, recall y f1-score de 0.97.

2.	Modelo One-Hot con Regresión Logística: Este modelo, por otro lado, ha mostrado un rendimiento significativamente más bajo, con una precisión de 0.11, recall de 0.33 y f1-score de 0.16.

3.	Modelo TF-IDF (Term Frequency-Inverse Document Frequency) con Random Forest: Este modelo ha igualado el alto rendimiento del primer modelo, con una precisión, recall y f1-score de 0.97.

Dada la eficacia demostrada y la velocidad superior del Modelo Bag-of-Words (BOW) con Naive Bayes, se recomienda su implementación en este contexto. La mayor rapidez de este modelo se debe a su simplicidad inherente: el modelo BOW transforma el texto en vectores de frecuencia de palabras, lo que es computacionalmente menos costoso que los métodos utilizados en los otros modelos. Además, el algoritmo Naive Bayes es conocido por su eficiencia debido a su suposición de independencia entre las características.

Esperamos que esta recomendación apoye eficazmente los esfuerzos del UNFPA y la Universidad de los Andes en su importante trabajo hacia el cumplimiento de los Objetivos de Desarrollo Sostenible.

## Mapa de actores relacionado con un producto de datos creado con el modelo analítico construido.

| Rol dentro de la empresa | Tipo de actor | Beneficio | Riesgo |
|---|---|---|---|
| Decisor político | Cliente | Puede utilizar los resultados del modelo para tomar decisiones informadas y eficaces en materia de política social. | Puede depender demasiado del modelo y pasar por alto otros factores importantes en la toma de decisiones. |
| Analista de datos | Proveedor | Tiene la oportunidad de mejorar sus habilidades y conocimientos trabajando con un modelo analítico avanzado. | Puede enfrentarse a desafíos técnicos al trabajar con un nuevo modelo. |
| Ciudadano | Beneficiado | Se beneficia de las políticas sociales mejor informadas y más eficaces. | Puede ser afectado negativamente si el modelo no es completamente preciso o si se utiliza incorrectamente. |
| Organización financiadora | Financiador | Puede ver el impacto directo de su financiación a través de los resultados del modelo. | Puede no ver el retorno de la inversión si el modelo no se implementa o utiliza correctamente. |

## Trabajo en equipo

•	Líder de proyecto: Camilo Otálora Está a cargo de la gestión del proyecto.

•	Líder de negocio: Juan E. Berdugo Es responsable de velar por resolver el problema o la oportunidad identificada y estar alineado con la estrategia del negocio para el cual se plantea el proyecto.

•	Líder de datos: Camilo Otálora Se encarga de gestionar los datos que se van a usar en el proyecto y de las asignaciones de tareas sobre datos.

•	Líder de analítica: Daniel Reales Se encarga de gestionar las tareas de analítica del grupo.

