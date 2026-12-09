# Fase 4 - Diseño y Construcción de Dashboard de Inteligencia de Negocios
Carlos Roberto Cardona Hernández - Grupo 107071_2204_4

***Curso MÉTODOS CUANTITATIVOS Y CUALITATIVOS PARA LOS NEGOCIOS - UNAD - 2026***

## Objetivos
### General
Desarrollar un trabajo analítico relacionado con una problemática identificada en un base de datos y aplicar herramientas de machine learning y métodos estadísticos de análisis de información para la toma de decisiones estratégicas. 
   
### Específicos
- Realizar el análisis con inteligencia de negocios para identificar problemática(s) de negocio.
- Aplicar modelos de análisis de cuantitativo y cualitativo de datos y publicar en GitHub.
- Diseñar indicadores clave, definir estrategias y conclusiones que se generen con fundamento en los datos y herramientas aplicadas en caso práctico de Afiliaciones del Régimen Subsidiado en Salud.

## Introducción
Para realizar un estudio de la información relacionada con la población afiliada en el régimen subsidiado, se toma una base de datos del portal www.datos.gov.co, la cual se debe analizar su formato y calidad de datos, con el fin de desarrollar modelos predictivos y extraer con algoritmos de aprendizaje supervisado y redes neuronales para la resolución de problemas de negocio o situaciones sociales.

Desde una perspectiva de gestión pública, los problemas más críticos para la población afiliada al régimen subsidiado son: acceso oportuno a servicios especializados, desigualdad territorial en la oferta de salud, sostenibilidad financiera de las EPS e impacto de los determinantes sociales como pobreza e inseguridad alimentaria, siendo especialmente relevante en departamentos como Chocó, La Guajira, Cauca, Amazonas y Vichada, que impacta a muchos sectores poblacionales.

A esto se suma que la situación de sistema de salud en Colombia, presenta un daño estructural debido a las recientes decisiones de los gobiernos y exige desafíos para lograr una cobertura y eficiencia óptima, además de los problemas fiscales del país.

Como caso práctico se aplican diferentes modelo estadísticos y de machine learning con la ayuda de varias herramientas como Python y Bibliometrix, que permitan generar hallazgos y conclusiones de manera cuantitativa y cualitativa para toma de deciones.

## Identificar Problemática de Negocio
Se puede establecer que existe un acceso insuficiente, no oportuno y de baja calidad a los servicios de salud para la población afiliada al régimen subsidiado en Colombia, debido a múltiples factores donde habitan los grupos poblacionales más vulnerables, con pobreza multidimensional y las regiones, donde se presentan barreras administrativas en EPS e IPS, insuficiente infraestructura hospitalaria en territorios geográficos dispersos, déficit de personal médico y especialistas, limitada implementación de programas de promoción y prevención, problemas financieros del sistema de salud, entre estas el cierre o intervención de varias EPS. Es de recordar que esta población presenta baja capacidad de pago y son las personas de régimen contributivo quienes aportan para financiarlo.

En los tableros de Power BI(R) realizados, se pueden encontrar datos que ayudan a comprender la dimensión del problema, pues se observa que existen diferentes grupos de personas que requieren los servicios de salud, ya que la organización administrativa del **régimen subsidiado** requiere atender a más de 1, 3 millones de personas a nivel nacional en las regiones más apartadas, la distancia de desplazamientos, con una red hospitalaria en crisis y unos costos de operación sin control, haciendo inviable la operación de las EPS e IPS, que incrementan el déficit de recursos humanos, técnicos, físicos, financieros y la sostenibilidad, así como, el tema de la tramitología de autorizaciones y medicamentos. Se concentra en edades productivas desde 15 hasta los 55 años.

Es posible observar que la mayoría de la población se encuentra en territorio urbanos o cercanos (60%), en contraste, pero no menos importante, en zonas rurales con un 40%, lo que genera mayor desigualdad y acceso, teniendo en cuenta que impacta a todas personas, donde la mayoría (67%) son cabeza de hogar, sin importar género o edad, en calidad de vida y además de los problemas sociales, de salubridad y económicos conexos. Adicionalmente, se incrementa el mecanismo de presentación de tutelas y congestión del sistema judicial, por el derecho a la vida.

## Análisis Bibliométrico (Bibliometrix/Biblioshiny)
Para este punto se realiza una búsqueda de literatura en Scopus, limitado a temas sociales y de los últimos 9 años (antes de pandemia), con la siguiente cadena:

TITLE-ABS-KEY ( ( "subsidized health" OR "subsidized regime" OR "public health insurance" OR "social health insurance" OR "subsidised health" OR "regimen subsidiado" ) AND ( "social determinants" OR "vulnerable population*" OR poverty OR "social vulnerability" OR "socioeconomic status" OR "marginalized groups" OR "multidimensional social problems" ) AND ( "health status" OR "health outcomes" OR "access to care" OR "healthcare access" OR "health inequalities" OR "morbidity" OR "barriers to healthcare" ) ) AND PUBYEAR > 2017 AND PUBYEAR < 2027 AND ( LIMIT-TO ( SUBJAREA , "SOCI" ) OR LIMIT-TO ( SUBJAREA , "HEAL" ) OR LIMIT-TO ( SUBJAREA , "ENVI" ) OR LIMIT-TO ( SUBJAREA , "ARTS" ) OR LIMIT-TO ( SUBJAREA , "ECON" ) OR LIMIT-TO ( SUBJAREA , "MULT" ) OR LIMIT-TO ( SUBJAREA , "DECI" ) OR LIMIT-TO ( SUBJAREA , "BUSI" ) )

Se hallaron 38 documentos para elaborar el análisis bibliométrico, aunque es más complejo encontrar información en un problema tan particular para el tema que se enfrenta en Colombia, con unos factores muy específicos.

El documento Word con la información revisada y análisis se observa en:  
https://github.com/Crcardonah/MCCN/blob/main/An%C3%A1lisis%20de%20Informaci%C3%B3n%20en%20Bibliometrix.docx

## Extraer Sentimientos de Problemática - NLP con BERT


## Modelar Tendencia con Predictivo - ML 


## Tablero de Control Dinámico con LLM e Interpretación


https://dpsco-my.sharepoint.com/:u:/r/personal/carlos_cardona_prosperidadsocial_gov_co/_layouts/15/onedrive.aspx?id=%2Fpersonal%2Fcarlos%5Fcardona%5Fprosperidadsocial%5Fgov%5Fco%2FDocuments%2FFase5%5FMCCN%5FCarlosCardona%2Epbix&parent=%2Fpersonal%2Fcarlos%5Fcardona%5Fprosperidadsocial%5Fgov%5Fco%2FDocuments&share=cQpBYoisXNJ9QrVuc9NHBixGEgUDaH61QUuboFb%5FTgC3CJ8YMw

## Diseño de Estrategias de Negocios


## Diseño de Indicadores Clave de Desempeño - KPI


## Conclusiones
La población del régimen subsidiado convive con condiciones de vulnerabilidad social (pobreza, informalidad laboral, desnutrición, falta de saneamiento básico). Estos factores exacerban la carga de enfermedad, haciendo que requieran una atención integral que el sistema puramente asistencialista no logra resolver de manera oportuna.



## Recomendaciones


## Limitaciones
En la base de datos trabajada se encontraron algunos tipos o campos de información que fue necesario transformar para poder ser analizada, así como otras variables que no aportaban valor agregado o no comprensible (cantidad o estado), así como el campo "nivel del Sisbén", que presenta diferentes categorías algunas no vigentes, pero que con los datos que se cuenta sirve para efectuar el estudio.

No se tiene conocimiento de los problemas estructurales de fondo y sus alcances, pero es un tema de alta importancia y prioridad, donde las políticas públicas y sus actores vinculados deben corregir.

Debe existir una medición de la calidad y oportunidad de la atención y clasificar por los motivos o fallas para enfocar las soluciones.

## Archivos o Anexos



