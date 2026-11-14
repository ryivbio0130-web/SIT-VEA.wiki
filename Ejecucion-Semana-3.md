# Ejecución Proyecto — Semana 3

**Proyecto:** SIT-VEA — Sistema de Inteligencia Territorial para la Valoración y Evaluación Ambiental  
**Periodo:** 9 al 15 de noviembre de 2026  
**Fase:** Ejecución académica  
**Actividades programadas:** A07, A08 y A09  
**Enfoque de ejecución:** Evaluación metodológica y revisión de requerimientos del motor  
**Versión del motor:** Sin nueva versión implementada durante el periodo reportado

## 1. Cumplimiento del cronograma

Durante la tercera semana, el trabajo se concentró en la evaluación de las capacidades, limitaciones y oportunidades de mejora del motor SIT-VEA, especialmente en los procedimientos de Valoración Económica Ambiental (VEA), vulnerabilidad climática y pérdidas y daños.

A diferencia de la Semana 2, no se realizaron modificaciones directas al código ni nuevas pruebas funcionales del motor. Las actividades se orientaron a revisar los requerimientos metodológicos y de información necesarios para fortalecer la consistencia de los análisis y determinar cuáles procedimientos podrían automatizarse y cuáles requieren necesariamente información primaria.

Este ejercicio permitió identificar aspectos que deben resolverse antes de ampliar la implementación de los módulos científicos, particularmente en relación con la estructura de los DataFrames, la selección de variables, la disponibilidad de fuentes de información y la pertinencia de incorporar técnicas de aprendizaje automático.

### Actividades programadas y ejecutadas

| Código | Actividad programada | Trabajo realizado | Estado |
|---|---|---|---|
| A07 | Pruebas de ingesta y calidad de datos | Revisión conceptual de las variables requeridas, su disponibilidad y las posibilidades de automatización o recolección primaria. | En desarrollo; pruebas pendientes |
| A08 | Pruebas de procesamiento geoespacial | Evaluación de los requerimientos de información de los módulos VEA, vulnerabilidad climática y pérdidas y daños, sin ejecutar nuevas pruebas geoespaciales. | Reprogramada |
| A09 | Revisión de productos y respaldos | Análisis de las capacidades y limitaciones de los resultados científicos esperados, sin realizar nuevas verificaciones de archivos o respaldos. | Reprogramada |

### Evaluación de los módulos científicos

**Valoración Económica Ambiental (VEA).** Se revisaron las posibilidades de ampliar la automatización de los procedimientos de valoración, reconociendo la necesidad de diferenciar las variables que pueden obtenerse de fuentes secundarias de aquellas que requieren levantamiento de información primaria. También se identificó la importancia de revisar la estructura de los datos de entrada para asegurar su correspondencia con los métodos de valoración seleccionados.

**Vulnerabilidad climática.** Se analizaron los requerimientos de información para fortalecer los procedimientos de evaluación de vulnerabilidad, considerando la disponibilidad de variables, la pertinencia de su automatización y las limitaciones de las fuentes secundarias para representar condiciones territoriales específicas.

**Pérdidas y daños.** Se examinó la necesidad de diferenciar metodológicamente las pérdidas y daños susceptibles de valoración económica de aquellos que requieren procedimientos de valoración no monetaria.

Para las pérdidas y daños no económicos se planteó explorar el desarrollo de índices que permitan caracterizar y valorar cualitativamente las afectaciones, sin reducirlas a una estimación monetaria. Esta posibilidad requiere una revisión y contrastación de la literatura científica existente antes de definir indicadores, escalas o procedimientos de cálculo.

### Reestructuración de información y DataFrames

Uno de los principales aspectos examinados fue la necesidad de reorganizar las estructuras de información utilizadas por los módulos científicos.

La revisión se orientó a establecer criterios para:

- Identificar las variables requeridas por cada procedimiento.
- Diferenciar información secundaria disponible de datos que deben obtenerse mediante trabajo de campo u otros mecanismos de recolección primaria.
- Determinar cuáles variables pueden integrarse mediante adquisición automática.
- Reconocer las limitaciones de cobertura, calidad y representatividad de los datos.
- Evaluar la estructura que deberán adoptar los DataFrames para alimentar los diferentes métodos científicos.

La reestructuración definitiva de los DataFrames permanece pendiente. Durante esta semana se avanzó en su conceptualización, sin cerrar un esquema técnico final.

### Evaluación de aprendizaje automático

Se inició una evaluación exploratoria sobre la pertinencia de incorporar técnicas de aprendizaje automático (*machine learning*) a SIT-VEA, considerando particularmente algoritmos como Random Forest.

El análisis se orientó a identificar posibles aplicaciones para estimación, predicción o apoyo al cálculo de variables, así como los requerimientos de información necesarios para construir bases de datos de entrenamiento.

Se reconoció que la incorporación de estos modelos dependerá de la disponibilidad de datos suficientes, su calidad, representatividad, pertinencia metodológica y posibilidad de validación.

**La incorporación de Random Forest u otros modelos de aprendizaje automático continúa en evaluación.** Durante esta semana no se entrenaron modelos, no se construyeron bases de entrenamiento definitivas y no se generaron predicciones mediante estas técnicas.

### Balance del cumplimiento semanal

**Avance planificado:** ejecutar pruebas de ingesta, calidad de datos, procesamiento geoespacial, productos y respaldos.

**Avance ejecutado:** revisión metodológica de módulos científicos, identificación de necesidades de información y evaluación de alternativas de automatización y aprendizaje automático.

**Desviación del cronograma:** las pruebas técnicas previstas para A07, A08 y A09 no se completaron durante el periodo.

**Justificación:** se priorizó la revisión de los requerimientos científicos y de información antes de continuar ampliando los procedimientos automatizados.

**Estado de las actividades:** A07 en desarrollo; A08 y A09 reprogramadas.

No se asigna un porcentaje de cumplimiento técnico a estas actividades, dado que no se cuenta con pruebas ejecutadas durante la semana que permitan establecerlo de manera verificable.

## 2. Control de calidad

Durante la tercera semana, el control de calidad se orientó a la revisión conceptual y metodológica de los procedimientos científicos, en lugar de la ejecución de nuevas pruebas automatizadas.

El propósito fue identificar condiciones que podrían afectar la pertinencia, interpretación y confiabilidad de los resultados generados por SIT-VEA.

### Aspectos evaluados

| Criterio | Evaluación realizada | Resultado |
|---|---|---|
| Pertinencia metodológica | Revisión de los requerimientos de VEA, vulnerabilidad climática y pérdidas y daños. | Necesidades de fortalecimiento identificadas. |
| Calidad de información | Análisis de las variables requeridas y sus posibles fuentes. | Estructuración pendiente de definición final. |
| Automatización | Diferenciación entre datos potencialmente automatizables y datos primarios indispensables. | Criterios en evaluación. |
| Estructura de DataFrames | Revisión de la organización de entradas para los módulos científicos. | Reestructuración conceptual en desarrollo. |
| Aprendizaje automático | Exploración de Random Forest y de los requerimientos de datos para entrenamiento. | Pertinencia pendiente de evaluación. |
| Pérdidas y daños no económicos | Exploración de índices de valoración cualitativa o no monetaria. | Revisión de literatura y diseño metodológico pendientes. |
| Pruebas funcionales | No se ejecutaron nuevas pruebas del motor durante la semana. | Sin nueva evidencia de verificación. |

### Consideraciones de calidad científica

La evaluación permitió reconocer que la automatización de un procedimiento no garantiza por sí misma la validez de sus resultados.

La selección de variables, la calidad de las fuentes y la correspondencia entre los datos disponibles y los supuestos metodológicos son condiciones que deben revisarse antes de incorporar nuevos procedimientos de cálculo.

En el caso del aprendizaje automático, será necesario determinar si existen conjuntos de datos adecuados para entrenamiento y validación, así como establecer qué problema específico resolvería cada modelo y cómo se contrastarían sus resultados con métodos científicos de referencia.

Para las pérdidas y daños no económicos, la construcción de índices deberá sustentarse en literatura especializada y en criterios explícitos de interpretación, evitando presentar valoraciones cualitativas como equivalentes monetarios.

### Limitaciones del control de calidad

- No se modificó el código del motor.
- No se realizaron nuevas pruebas automatizadas.
- No se ejecutaron nuevas verificaciones geoespaciales.
- No se validaron nuevas estructuras definitivas de DataFrames.
- No se entrenaron modelos de aprendizaje automático.
- No se establecieron índices definitivos para pérdidas y daños no económicos.
- No se efectuó una validación científica integral de los módulos examinados.

**Resultado del control de calidad:** se identificaron necesidades metodológicas y de información que deberán orientar las siguientes etapas de desarrollo y verificación.

## 3. Comunicación y colaboración

Durante la tercera semana se mantuvo la modalidad de trabajo individual, centrada en el análisis de los requerimientos científicos y técnicos del proyecto.

El trabajo se orientó a revisar las capacidades actuales del sistema y a formular alternativas para fortalecer la estructura de información, los procedimientos de automatización y las posibles aplicaciones de aprendizaje automático.

### Registro de actividades de análisis

| Aspecto | Ejecución |
|---|---|
| Responsable | Análisis y seguimiento individual del proyecto. |
| Enfoque | Revisión metodológica de VEA, vulnerabilidad climática y pérdidas y daños. |
| Evaluación técnica | Identificación de variables, requerimientos de información y posibilidades de automatización. |
| Exploración | Pertinencia de Random Forest y construcción futura de bases de entrenamiento. |
| Desarrollo metodológico | Planteamiento inicial de índices de valoración no monetaria para pérdidas y daños no económicos. |
| Documentación | Sistematización retrospectiva de los avances mediante el seguimiento semanal. |
| Reuniones | No se reportan reuniones formales de equipo durante el periodo. |

Las alternativas examinadas constituyen líneas de trabajo en evaluación y no decisiones definitivas de implementación.

## 4. Gestión de riesgos

La evaluación metodológica realizada durante la Semana 3 permitió reconocer aspectos relevantes para el seguimiento de los riesgos establecidos en la matriz original del proyecto.

### Seguimiento de riesgos priorizados

| Código | Riesgo | Observación durante la Semana 3 | Situación al cierre |
|---|---|---|---|
| R-03 | Información territorial incompleta o inconsistente. | Se identificó la necesidad de distinguir variables automatizables y datos primarios indispensables. | Requiere definición de estructuras y fuentes. |
| R-04 | Métodos sin validación científica suficiente. | Se revisaron limitaciones metodológicas de VEA, vulnerabilidad climática y pérdidas y daños. | Riesgo abierto; requiere revisión y validación científica. |
| R-09 | Incumplimiento de plazos académicos. | Las pruebas técnicas previstas para la semana fueron desplazadas por la evaluación metodológica. | Requiere revisar la programación de actividades pendientes. |
| R-13 | Resultados no reproducibles. | Se reconoció la importancia de estructurar variables, fuentes y procedimientos de manera verificable. | Controles metodológicos por definir. |
| R-15 | Aplicación de métodos sin suficiente contextualización. | Se examinó la pertinencia de los métodos frente a la disponibilidad y naturaleza de la información territorial. | Requiere profundización metodológica. |
| R-18 | Cambios de alcance sin control. | Se exploró la incorporación de aprendizaje automático y nuevos índices de valoración. | Alternativas en evaluación; no incorporadas al alcance aprobado. |

### Balance de riesgos

La revisión permitió identificar que la ampliación de las capacidades del motor debe estar acompañada de criterios de selección metodológica y suficiencia de información.

En particular, la eventual incorporación de aprendizaje automático podría generar nuevas exigencias de datos, validación y mantenimiento. Por esta razón, su pertinencia deberá evaluarse antes de comprometer recursos de desarrollo.

La exploración de índices para pérdidas y daños no económicos también requiere definir sus fundamentos científicos, alcances y limitaciones.

Adicionalmente, la modificación del enfoque de trabajo semanal hace necesario revisar las actividades técnicas pendientes y su impacto sobre el cronograma académico.

No se modifican las valoraciones originales de probabilidad e impacto sin una reevaluación documentada.

## 5. Comparativo plan vs. ejecución

La tercera semana presentó una desviación respecto de las actividades técnicas inicialmente previstas. Sin embargo, se desarrolló un trabajo de evaluación metodológica orientado a precisar los requerimientos de información y las condiciones científicas para futuras mejoras del motor.

### Comparación de planificación y ejecución

| Componente | Planificado | Ejecutado | Estado |
|---|---|---|---|
| A07. Ingesta y calidad de datos | Pruebas de adquisición y validación de información. | Revisión de variables, fuentes y necesidades de datos primarios. | En desarrollo |
| A08. Procesamiento geoespacial | Verificación de geometrías, capas y análisis espaciales. | No se ejecutaron nuevas pruebas; se revisaron requerimientos de información de módulos científicos. | Reprogramada |
| A09. Productos y respaldos | Revisión de productos generados y mecanismos de recuperación. | No se realizaron nuevas verificaciones de productos ni respaldos. | Reprogramada |
| Módulos científicos | Continuidad del fortalecimiento funcional. | Evaluación metodológica de VEA, vulnerabilidad climática y pérdidas y daños. | Avance conceptual |
| DataFrames | Fortalecimiento de estructuras de información. | Identificación de necesidades de reestructuración y variables. | En evaluación |
| Aprendizaje automático | No contemplado como implementación de esta semana. | Exploración de Random Forest y requisitos de bases de entrenamiento. | Evaluación preliminar |
| Pérdidas y daños no económicos | Revisión de capacidades del módulo. | Planteamiento de índices cualitativos o no monetarios y necesidad de contrastación bibliográfica. | Evaluación preliminar |

### Seguimiento de recursos

Las actividades se desarrollaron mediante trabajo propio de análisis y revisión metodológica.

No se dispone de un registro consolidado de horas ni de gastos específicos asociados a esta semana. Por tanto, no se calcula una desviación monetaria frente al presupuesto base.

La eventual incorporación de modelos de aprendizaje automático deberá evaluarse también en términos de disponibilidad de datos, infraestructura, mantenimiento y recursos requeridos.

### Evidencias del periodo

La evidencia principal de esta semana corresponde a la identificación y sistematización de necesidades metodológicas y técnicas comunicadas en el seguimiento del proyecto.

No se reportan nuevos archivos de código, resultados de pruebas, modelos entrenados ni productos geoespaciales generados durante el periodo.

Para las siguientes etapas será necesario documentar las decisiones que se adopten sobre variables, estructuras de información, métodos científicos y alternativas de automatización.

### Balance semanal

Durante la Semana 3, SIT-VEA avanzó en la evaluación de sus capacidades científicas y de automatización, con énfasis en VEA, vulnerabilidad climática y pérdidas y daños.

El trabajo permitió reconocer la necesidad de reestructurar las entradas de información, diferenciar los datos que pueden adquirirse automáticamente de aquellos que requieren levantamiento primario y examinar alternativas metodológicas para ampliar las capacidades del sistema.

También se inició una evaluación sobre la pertinencia de incorporar modelos de aprendizaje automático, particularmente Random Forest, y se planteó explorar índices de valoración cualitativa o no monetaria para pérdidas y daños no económicos.

Estas alternativas permanecen en estudio y no constituyen funcionalidades implementadas.

**Cumplimiento del cronograma:** las actividades técnicas A07, A08 y A09 no se completaron conforme a lo inicialmente previsto.

**Avance alcanzado:** evaluación metodológica y conceptual de requerimientos científicos y de información.

**Desviación identificada:** aplazamiento de las pruebas técnicas de ingesta, procesamiento geoespacial y revisión de productos.

**Aspectos pendientes:** definición de estructuras de DataFrames, revisión bibliográfica de métodos e índices, evaluación de pertinencia de aprendizaje automático y ejecución de las pruebas técnicas reprogramadas.

**Continuidad:** durante la siguiente etapa será necesario determinar cómo incorporar los requerimientos identificados al plan de desarrollo, sin comprometer la validación científica ni el cumplimiento de los entregables académicos.

---

### Referencias internas del proyecto

- [Ejecución — Semana 1](https://github.com/ryivbio0130-web/SIT-VEA/wiki/Ejecucion-Semana-1)
- [Ejecución — Semana 2](https://github.com/ryivbio0130-web/SIT-VEA/wiki/Ejecucion-Semana-2)
- [Cronograma del Proyecto](https://github.com/ryivbio0130-web/SIT-VEA/wiki/Cronograma-del-Proyecto)
- [Alcance del Proyecto](https://github.com/ryivbio0130-web/SIT-VEA/wiki/Alcance-del-Proyecto)
- [Matriz de Riesgos](https://github.com/ryivbio0130-web/SIT-VEA/wiki/Matriz-de-Riesgos)
- [Arquitectura del Sistema](https://github.com/ryivbio0130-web/SIT-VEA/wiki/Arquitectura-del-Sistema)
- [Avances del Proyecto](https://github.com/ryivbio0130-web/SIT-VEA/wiki/Avances-del-Proyecto)