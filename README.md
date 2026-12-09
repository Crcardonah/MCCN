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

Se hallaron 38 documentos para elaborar el análisis bibliométrico, aunque es más complejo encontrar información en un problema tan particular para el tema que se enfrenta en Colombia, con unos factores muy específicos. El archivo de Scopus (.csv) está en https://github.com/Crcardonah/MCCN/blob/main/Scopus_Subsidiado_38.csv

El documento Word con la información revisada y análisis se observa en:  
https://github.com/Crcardonah/MCCN/blob/main/An%C3%A1lisis%20de%20Informaci%C3%B3n%20en%20Bibliometrix.docx

## Extraer Sentimientos de Problemática - NLP con BERT
AL ejecutar el código para LLM se desarrollan interpretaciones mediante la inteligencia artificial con API de gemini, con los siguientes resultados por tema. El archivo generado con el análisis está en: https://github.com/Crcardonah/MCCN/blob/main/analisis_scopus_gemini.csv

*BARRERAS DE ADOPCIÓN*. El corpus analizado evidencia empíricamente que las barreras de adopción y acceso a los servicios de salud se estructuran en torno a factores socioeconómicos, demográficos y de aseguramiento, tales como la pertenencia a minorías raciales, la falta de cobertura privada, los altos gastos de bolsillo y la inseguridad alimentaria o habitacional. Estas variables generan disparidades severas en la utilización de tratamientos y incrementan el riesgo de pobreza y complicaciones clínicas. Asimismo, desde una perspectiva conceptual, se postula que el sesgo implícito de los proveedores, el racismo sistémico, la condición migratoria precaria y las fallas en los mecanismos de identificación de pobreza exacerban la exclusión social y limitan la efectividad de las intervenciones sanitarias en poblaciones vulnerables.

Respecto al anterior corpus, podemos inferir que es una problemática que se presenta en todos los países, donde las condiciones de vulnerabilidad y pobreza limitan el acceso a condiciones mínimas y de calidad del servicio médico para una salud de la población con menos recursos y no existe una política clara de los gobiernos.

*APLICACIONES FUTURAS*. Las aplicaciones futuras propuestas en la literatura se centran en el diseño de intervenciones estratégicas multisectoriales que abarquen los determinantes sociales de la salud más allá de la mera provisión de seguros. Se recomienda el despliegue de programas comunitarios y escolares de cribado, el fortalecimiento de los sistemas nacionales de salud pública mediante financiamiento basado en impuestos, y la implementación de marcos analíticos avanzados basados en aprendizaje automático y clases latentes. Estas herramientas metodológicas y políticas buscan optimizar la priorización transparente de servicios, mitigar el absentismo escolar crónico, reducir los gastos catastróficos y dirigir intervenciones preventivas personalizadas hacia perfiles de vulnerabilidad compuesta a nivel de vecindario.

Establece este punto que, es necesaria la educación para mejores prácticas y uso de recursos públicos captados de los estratos mejor remunerados, pero no es claro cómo una mejor educación previene problemas sanitarios, aunque la capacitación de manejo de los vectores y cuidado personal, permite disminuir los eventos de enfermedades y protección de los entornos, así como la seguridad en alimentación sostenible, esto va de la mano con otras políticas sociales como fuentes de empleo y campañas de salud.

*TENDENCIAS CIENTÍFICAS*. La investigación científica actual muestra una marcada tendencia metodológica hacia el uso de diseños complejos, incluyendo modelos de panel dinámico, variables instrumentales, métodos cuasiexperimentales y análisis de clases latentes para cuantificar la causalidad entre la carga financiera y la privación socioeconómica. Temáticamente, la disciplina transita desde las evaluaciones macroeconómicas tradicionales hacia un enfoque interseccional y micro-social. Esto prioriza el análisis del impacto acumulativo de múltiples desventajas estructurales, integrando de manera innovadora los determinantes sociales de la salud, las condiciones laborales, la discapacidad y biomarcadores biológicos avanzados de envejecimiento celular en la evaluación de la equidad sanitaria.

Este aspecto es técnico, pero amplio en temáticas para evaluar un problema con variables multidimensionales y multifactorial, pues tiene que realizarse una propuesta de forma integral y donde intervienen muchos actores como gobierno (local y nacional), sociedad y empresa. La solución no es una fórmula mágica, pues en las condiciones económicas, de seguridad e infraestructura que tiene Colombia, tiene un desafío para lograr avances y cambio estructural.

Igualmente se generó un proceso de análisis por año con los siguientes resultados, que se puede verificar en el archivo https://github.com/Crcardonah/MCCN/edit/main/analisis_agrupado_por_anio.csv

*Año 2018*. Con 6 documentos y la principal contribución científica de las publicaciones analizadas consistió en evaluar el impacto financiero, la efectividad y la satisfacción de los esquemas de seguro de salud público y comunitario en distintas poblaciones, subrayando la necesidad de integrar la atención primaria para mitigar la carga de enfermedades crónicas, la pobreza y la exclusión de sectores vulnerables como los pobres urbanos. Metodológicamente, los estudios predominantes se basaron en diseños cuantitativos observacionales, destacando las encuestas transversales a nivel de hogares (*cross-sectional surveys*), el análisis de datos secundarios mediante modelos econométricos y estadísticos avanzados —tales como diferencias en diferencias (*differences-in-differences*), modelos bayesianos de dos etapas (*hurdle models*) y regresiones logísticas o lineales—, así como técnicas de análisis espacial, agrupamiento (*cluster analysis*) y partición recursiva para la priorización y el mapeo de riesgos poblacionales.

*Año 2019*. Con 3 documentos, cuya principal contribución científica observada en las publicaciones analizadas radica en la identificación multifactorial de determinantes en salud y políticas sanitarias, destacando la inviabilidad de implementar un seguro nacional en contextos con baja cobertura formal, la asociación crítica entre morbilidades como el asma y el ausentismo escolar crónico, y la evidencia de disparidades según el sexo en la utilización de servicios ambulatorios hospitalarios. Metodológicamente, las investigaciones predominantes se basaron en el análisis cuantitativo de fuentes de datos secundarios provenientes de encuestas nacionales de panel y paneles de gastos médicos, empleando modelos estadísticos avanzados tales como regresiones logísticas multivariables con ajuste para diseños de muestreo complejo y regresiones logísticas fraccionales. Asimismo, se integraron metodologías cualitativas y evaluativas basadas en marcos de evaluación comparativa de financiamiento de la salud, revisiones bibliográficas, entrevistas a informantes clave y análisis de proyecciones financieras institucionales.

*Año 2020*. Con 4 documentos, donde la principal contribución científica de este conjunto de estudios consistió en profundizar en el análisis de los determinantes sociales de la salud y las disparidades en el acceso, utilización y retrasos en la atención sanitaria, abordando poblaciones vulnerables específicas como mujeres embarazadas indocumentadas, familias de bajos ingresos con cobertura pública, adultos que requieren servicios de salud oral y pacientes con cáncer de próstata. Metodológicamente, las publicaciones analizadas se caracterizaron por el predominio de enfoques cuantitativos y observacionales, destacando el uso de modelos de regresión logística multivariable compleja sobre datos de encuestas nacionales, diseños cuasiexperimentales de diferencias en diferencias basados en estudios longitudinales, técnicas de análisis de clases latentes aplicadas a registros de cáncer poblacionales, y metodologías de corte cualitativo respaldadas por revisiones de literatura orientadas a marcos de derechos humanos.

*Año 2021*. Con 7 documentos y la principal contribución científica del año 2021 se centra en la evaluación de las disparidades socioeconómicas, raciales y territoriales en el acceso, uso y efectividad de los sistemas de salud, seguros públicos y privados, así como tecnologías médicas en diversas poblaciones globales. Los estudios analizaron cómo factores como la riqueza, la ubicación geográfica y la raza influyen en los resultados sanitarios, evidenciando desigualdades críticas en la atención de enfermedades crónicas, salud mental y cobertura farmacológica. En cuanto a las metodologías predominantes observadas, destacan los diseños cuantitativos observacionales, predominando los estudios longitudinales y transversales que emplean análisis de regresión multivariada (como el de riesgos proporcionales de Cox y logística), modelos de emparejamiento por puntuación de propensión con diferencia en diferencias, así como el cálculo de índices de concentración y análisis de descomposición para medir inequidades en salud. Adicionalmente, se evidencia la incorporación de marcos de análisis predictivo basados en aprendizaje automático interpretable.

*Año 2022*. Con 2 documentos, durante el año 2022 la producción científica analizada aportó como principal contribución la evidencia crítica sobre cómo los determinantes socioeconómicos, el estatus de aseguramiento y la raza generan disparidades significativas en el acceso, la gestión clínica y los resultados de salud, tanto en el manejo de lesiones del ligamento cruzado anterior como en la viabilidad de la cobertura sanitaria universal. Metodológicamente, los estudios examinados adoptaron enfoques de síntesis y análisis comparativo.

*Año 2023*. Con 2 documentos y como experto metodólogo, la síntesis estricta de las publicaciones de 2023 evidencia que la principal contribución científica radica en la demostración empírica de los efectos adversos de la interseccionalidad de desventajas sistémicas en poblaciones vulnerables, destacando tanto la eficacia de programas de cribado escolar para identificar asma no diagnosticada o descontrolada en comunidades urbanas desatendidas como el impacto acumulativo de la marginalización múltiple en la mortalidad, el uso de opioides y el acceso a rehabilitación tras lesiones cerebrales traumáticas. En cuanto a las metodologías predominantes observadas, ambos estudios emplearon diseños observacionales de carácter retrospectivo basados en el análisis cuantitativo de datos secundarios, integrando respectivamente registros escolares de cribado mediante cuestionarios estandarizados y la vinculación de historias clínicas electrónicas con registros de trauma complementada con análisis de clases latentes para estratificar grupos de desventaja sistémica, cumpliendo rigurosamente con los criterios de evaluación de cohortes y poblaciones clínicas específicas.

*Año 2024*. Con 3 documentos, las publicaciones analizadas con contribución científica radica en la evaluación de los determinantes sociales de la salud y las disparidades en la atención médica, evidenciando el impacto diferencial de la cobertura de seguros en Estados Unidos frente a China, la fuerte asociación de la inseguridad socioeconómica con el sufrimiento psicológico en personas con discapacidad, y la identificación de brechas en los resultados de calidad asistencial ambulatoria según el estatus de formación del médico de atención primaria. Metodológicamente, los estudios predominantes emplean análisis cuantitativos basados en el aprovechamiento de grandes bases de datos poblacionales y encuestas de salud comparativas, así como diseños de estudios de cohortes que aplican modelos estadísticos avanzados, específicamente regresiones log-binomiales con ecuaciones de estimación generalizada para ajustar variables socioeconómicas y controlar el agrupamiento a nivel de proveedor en poblaciones clínicas específicas.

*Año 2025*. Con 5 documentos, identificando que la principal contribución científica de las publicaciones de 2025 radica en la profundización sobre cómo los determinantes sociales de la salud, las políticas públicas y la cobertura sanitaria universal modulan el acceso a los servicios, la cronicidad y los biomarcadores biológicos del envejecimiento en poblaciones vulnerables, destacando la asociación entre el aseguramiento y una menor edad epigenética, así como el impacto de las barreras socioeconómicas y geográficas en adultos mayores y jóvenes con discapacidades. Metodológicamente, los estudios de este período se caracterizan por un predominio de diseños cuantitativos transversales basados en el análisis estadístico de grandes encuestas nacionales (como NHANES y NDHS) mediante regresiones logísticas, así como perspectivas analíticas que sintetizan literatura y marcos normativos, y metodologías cualitativas fundamentadas en entrevistas semiestructuradas con informantes clave analizadas mediante enfoques temáticos guiados por marcos teóricos de sistemas de salud.

*Año 2026*. Con 6 documentos, cuyas publicaciones científicas convergen en demostrar que los gastos de bolsillo, la insuficiencia de los seguros públicos y los determinantes socioeconómicos, como la inseguridad alimentaria y la falta de apoyo familiar, continúan generando barreras críticas para el acceso equitativo a la salud y profundizan los ciclos de pobreza, afectando desproporcionadamente a poblaciones vulnerables como comunidades rurales, mujeres trabajadoras y niños con necesidades especiales. Metodológicamente, la literatura de este año muestra un predominio claro de diseños cuantitativos y mixtos, destacándose los estudios transversales basados en encuestas demográficas y de salud, análisis de regresión logística multivariada, modelos de datos de panel avanzados (como System GMM y mínimos cuadrados en dos etapas para controlar la endogeneidad), así como la integración de análisis de contenido cualitativo inductivo y la ponderación por probabilidad inversa de puntajes de propensión en cohortes prospectivas multicéntricas.

En relación con el análisis de sentimiento, en la gráfica se puede observar que los años 2020 y 2022 tienen un lenguaje positivo mayor a los demás años (superior 3,5) y los demás años tiene un lenguaje neutro, a excepción de 2023 donde presenta el dato más bajo. Esto puede significar que los documentos realizan análisis de la información mostrando la situación actual pero no reconocería la problemática y sus efectos negativos en la comunidad.

Se ha creado un archivo de Scopus con sentimientos: https://github.com/Crcardonah/MCCN/blob/main/datos_scopus_con_sentimiento.csv

El archivo de Google Colab con el código para LLM con gráficas en Python está en https://github.com/Crcardonah/MCCN/blob/main/Fase4_LLM_CarlosCardona.ipynb

## Modelar Tendencia con Predictivo - ML 


## Tablero de Control Dinámico con LLM e Interpretación


(https://github.com/Crcardonah/MCCN/blob/main/Fase5_MCCN_CarlosCardona.pbix)

## Diseño de Estrategias de Negocios


## Diseño de Indicadores Clave de Desempeño - KPI


## Conclusiones
La población del régimen subsidiado convive con condiciones de vulnerabilidad social (pobreza, informalidad laboral, desnutrición, falta de saneamiento básico). Estos factores exacerban la carga de enfermedad, haciendo que requieran una atención integral que el sistema puramente asistencialista no logra resolver de manera oportuna.



## Recomendaciones


## Limitaciones
En la base de datos trabajada se encontraron algunos tipos o campos de información que fue necesario transformar para poder ser analizada, así como otras variables que no aportaban valor agregado o no comprensible (cantidad o estado), así como el campo "nivel del Sisbén", que presenta diferentes categorías algunas no vigentes, pero que con los datos que se cuenta sirve para efectuar el estudio.

No se tiene conocimiento de los problemas estructurales de fondo y sus alcances, pero es un tema de alta importancia y prioridad, donde las políticas públicas y sus actores vinculados deben corregir.

Debe existir una medición de la calidad y oportunidad de la atención y clasificar por los motivos o fallas para enfocar las soluciones.




