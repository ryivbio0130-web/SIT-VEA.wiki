
# 🗺️ Validación Territorial del Proyecto SIT-VEA

### Sistema de Inteligencia Territorial para la Valoración y Evaluación Ambiental

**Documentación técnica y científica · Pruebas territoriales y verificación de resultados**

---

## 1. Presentación

La validación territorial de SIT-VEA comprende el conjunto de procedimientos destinados a comprobar el funcionamiento del sistema al utilizar información ambiental, geoespacial y territorial correspondiente a un área de estudio determinada.

El proyecto contempla utilizar el departamento de **Casanare, Colombia**, como territorio principal de pruebas durante su etapa académica.

Esta selección permite organizar un caso demostrativo para revisar la gestión de estudios, la incorporación de datos, el procesamiento geoespacial, la integración de módulos científicos y la generación de productos.

Sin embargo, SIT-VEA no se concibe como una herramienta exclusiva para Casanare. Su arquitectura debe permitir configurar diferentes territorios sin modificar de manera estructural los procedimientos de análisis.

La presente página documenta el protocolo de pruebas propuesto, los criterios de evaluación y las evidencias necesarias.

**Estado de la validación:** planificación. Los resultados efectivos deberán incorporarse después de ejecutar y documentar las pruebas.

---

## 2. Objetivo general

Evaluar el funcionamiento técnico, geoespacial y metodológico de SIT-VEA mediante la aplicación de un caso territorial en Casanare, identificando resultados verificables, limitaciones y oportunidades de mejora.

### Objetivos específicos

1. Verificar la configuración de un área de estudio.
2. Evaluar la incorporación y calidad de información territorial.
3. Comprobar operaciones de procesamiento geoespacial.
4. Revisar el funcionamiento de los módulos científicos disponibles.
5. Verificar la generación de mapas, capas e informes.
6. Comprobar la recuperación y reproducibilidad de estudios.
7. Documentar errores, vacíos e incertidumbres.
8. Identificar condiciones para la replicación en otros territorios.

---

## 3. Alcance de la validación

La validación se organizará en tres niveles complementarios.

| Nivel | Propósito | Evidencia requerida |
|---|---|---|
| **1. Pruebas técnicas** | Comprobar que las funciones se ejecutan correctamente | Registros de ejecución y pruebas |
| **2. Verificación de resultados** | Comprobar consistencia de datos, cálculos y productos | Comparaciones y controles |
| **3. Validación territorial y científica** | Evaluar pertinencia de métodos e interpretación de resultados | Revisión especializada y evidencia territorial |

### Alcance académico

Durante la etapa académica se priorizarán las pruebas técnicas, geoespaciales y de consistencia que puedan ejecutarse con los recursos disponibles.

### Alcance posterior

La validación científica especializada, las pruebas adicionales y la aplicación a otros territorios se proyectan para la etapa de consolidación posterior.

**Una prueba funcional satisfactoria no equivale a una validación científica completa.**

---

# 4. Territorio principal de pruebas: Casanare

## 4.1 Identificación

| Elemento | Descripción |
|---|---|
| País | Colombia |
| Departamento | Casanare |
| Región geográfica | Orinoquía colombiana |
| Función en el proyecto | Territorio principal de pruebas |
| Periodo académico previsto | 23 al 29 de noviembre de 2026 |
| Estado | Caso de prueba planificado |

## 4.2 Justificación

Casanare se utilizará como escenario principal para evaluar el procesamiento de información territorial y ambiental en SIT-VEA.

El caso permitirá revisar la capacidad del sistema para:

- Configurar un territorio.
- Incorporar información geográfica.
- Integrar diferentes fuentes.
- Ejecutar procedimientos espaciales.
- Generar resultados asociados al área de estudio.
- Documentar limitaciones.
- Recuperar y repetir análisis.

La selección de Casanare como caso de prueba no implica que los resultados obtenidos sean representativos de toda la Orinoquía colombiana.

## 4.3 Delimitación del caso

Antes de ejecutar las pruebas deberá establecerse:

1. Si el análisis comprende todo el departamento o un área específica.
2. Cuál será la geometría oficial de referencia.
3. Qué sistema de coordenadas se utilizará.
4. Qué escala espacial es adecuada.
5. Qué periodos temporales cubrirán los datos.
6. Qué módulos se evaluarán.
7. Qué resultados podrán interpretarse científicamente.

No se deberá asumir que todos los datos disponibles tienen la misma cobertura espacial o temporal.

---

# 5. Información requerida

El caso territorial requiere organizar fuentes de información según su función dentro del sistema.

| Grupo de datos | Información prevista | Uso |
|---|---|---|
| Límites administrativos | Departamento, municipios u otras unidades pertinentes | Delimitación |
| Información hidrográfica | Ríos, drenajes y cuerpos de agua | Contexto y análisis espacial |
| Ecosistemas | Unidades ecosistémicas | Análisis ambiental |
| Coberturas de la tierra | Clases de cobertura | Caracterización territorial |
| Biodiversidad | Registros biológicos | Análisis ecológico |
| Variables climáticas | Datos e indicadores climáticos | Análisis climático |
| Actividades y presiones | Información sobre intervenciones | Contexto de impactos |
| Información económica | Variables pertinentes para VEA | Valoración |
| Información de referencia | Metadatos y documentos metodológicos | Trazabilidad |

Esta tabla representa necesidades de información, no un inventario de bases de datos ya incorporadas.

---

## 6. Inventario y control de fuentes

Antes del procesamiento deberá elaborarse un inventario que permita conocer el origen y las características de cada conjunto de datos.

### Formato de registro

| Campo | Descripción |
|---|---|
| ID de fuente | Identificador único |
| Nombre | Denominación del conjunto de datos |
| Entidad o autor | Responsable de la información |
| Fecha | Fecha o periodo de referencia |
| Cobertura | Área geográfica |
| Escala o resolución | Nivel de detalle |
| Formato | Tipo de archivo o servicio |
| Sistema de referencia | CRS, cuando corresponda |
| Licencia | Condiciones de utilización |
| Calidad | Observaciones y restricciones |
| Uso previsto | Módulo o procedimiento |

### Fuentes potenciales por verificar

Entre las entidades y sistemas que podrían aportar información pertinente se encuentran:

- Instituto Geográfico Agustín Codazzi (IGAC).
- Instituto de Hidrología, Meteorología y Estudios Ambientales (IDEAM).
- Instituto Alexander von Humboldt.
- Sistema de Información sobre Biodiversidad de Colombia (SiB Colombia).
- Autoridades ambientales competentes.
- Entidades territoriales.
- Otras fuentes oficiales o científicas apropiadas.

**La mención de estas entidades no significa que se hayan descargado, procesado o validado datos procedentes de ellas.**

Cada fuente efectivamente utilizada deberá incorporarse al inventario con su referencia específica.

---

# 7. Preparación de datos territoriales

La preparación de información constituye una fase necesaria antes de ejecutar análisis.

## 7.1 Verificación inicial

Se deberán revisar:

- Existencia de los archivos.
- Integridad y legibilidad.
- Estructura de atributos.
- Tipos de datos.
- Identificación de valores faltantes.
- Sistemas de coordenadas.
- Geometrías inválidas.
- Registros duplicados.
- Cobertura territorial.
- Fechas de referencia.

## 7.2 Normalización

Cuando corresponda, los datos podrán requerir:

1. Homologación de nombres de campos.
2. Conversión de tipos de datos.
3. Transformación de sistemas de referencia.
4. Reparación de geometrías.
5. Recorte por área de estudio.
6. Integración de capas.
7. Documentación de transformaciones.

Las modificaciones deben conservarse en registros de procesamiento para facilitar su revisión.

## 7.3 Tratamiento de información faltante

Cuando no exista información suficiente, el sistema deberá:

- Identificar el vacío.
- Registrar su posible efecto.
- Informar al usuario.
- Permitir completar los datos cuando corresponda.
- Limitar o impedir cálculos que requieran información indispensable.

**No se deben inventar datos para completar automáticamente los análisis.**

---

# 8. Protocolo de pruebas territoriales

El protocolo contempla una secuencia de pruebas identificadas mediante códigos.

| Código | Prueba | Propósito | Evidencia esperada |
|---|---|---|---|
| VT-01 | Crear estudio Casanare | Verificar creación de estudios | Identificador y configuración |
| VT-02 | Cargar delimitación | Verificar definición territorial | Geometría válida |
| VT-03 | Incorporar datos | Comprobar ingesta | Registro de fuentes |
| VT-04 | Evaluar calidad | Identificar inconsistencias | Informe de calidad |
| VT-05 | Ejecutar análisis espacial | Verificar operaciones SIG | Capas resultantes |
| VT-06 | Exportar GeoPackage | Comprobar productos espaciales | Archivo GPKG legible |
| VT-07 | Ejecutar módulos científicos | Verificar integración funcional | Resultados y registros |
| VT-08 | Visualizar resultados | Comprobar visor cartográfico | Evidencia de visualización |
| VT-09 | Generar informe PDF | Verificar documentación de resultados | Archivo PDF |
| VT-10 | Recuperar estudio | Comprobar persistencia | Estudio restaurado |
| VT-11 | Repetir procesamiento | Evaluar reproducibilidad | Comparación de resultados |
| VT-12 | Gestionar errores | Comprobar respuestas ante datos inválidos | Advertencias y registros |

Las pruebas deberán ejecutarse sobre versiones identificadas del sistema y de los datos.

---

# 9. Procedimiento de ejecución

## Fase 1. Preparación

**Actividades:**

1. Seleccionar la delimitación territorial.
2. Definir el alcance del caso.
3. Identificar las fuentes.
4. Preparar los archivos.
5. Registrar versiones y parámetros.

**Producto:** conjunto de datos preparado y documentado.

## Fase 2. Creación del estudio

**Actividades:**

1. Crear el estudio.
2. Asignar un identificador.
3. Configurar el territorio.
4. Registrar parámetros iniciales.
5. Verificar el almacenamiento.

**Producto:** estudio configurado.

## Fase 3. Procesamiento geoespacial

**Actividades:**

1. Incorporar capas.
2. Validar geometrías.
3. Verificar sistemas de referencia.
4. Ejecutar operaciones espaciales.
5. Generar capas de salida.
6. Revisar resultados.

**Producto:** resultados geoespaciales verificables.

## Fase 4. Procesamiento científico

**Actividades:**

1. Identificar los módulos disponibles.
2. Comprobar requisitos de entrada.
3. Ejecutar procedimientos habilitados.
4. Registrar parámetros.
5. Revisar errores.
6. Documentar resultados y limitaciones.

**Producto:** registro de funcionamiento de los módulos evaluados.

## Fase 5. Generación de productos

**Actividades:**

1. Exportar capas.
2. Revisar atributos y geometrías.
3. Generar mapas.
4. Producir informes.
5. Verificar la correspondencia entre resultados y productos.

**Producto:** conjunto de archivos y evidencias.

## Fase 6. Recuperación y reproducibilidad

**Actividades:**

1. Guardar el estudio.
2. Cerrar y recuperar su estado.
3. Verificar datos y parámetros.
4. Repetir procedimientos seleccionados.
5. Comparar resultados.
6. Documentar diferencias.

**Producto:** informe de recuperación y reproducibilidad.

---

# 10. Pruebas geoespaciales específicas

| Prueba | Verificación | Criterio propuesto |
|---|---|---|
| Lectura de capas | Apertura correcta | Sin errores de lectura |
| Sistema de referencia | CRS identificado | Documentado y compatible |
| Geometrías | Validez espacial | Errores identificados o corregidos |
| Recorte territorial | Correspondencia con área de estudio | Geometrías dentro del alcance previsto |
| Intersecciones | Coherencia espacial | Resultados verificables |
| Cálculo de áreas | Unidades adecuadas | Valores consistentes |
| Atributos | Integridad de campos | Sin pérdidas no justificadas |
| GeoPackage | Archivo generado | Lectura correcta en herramienta compatible |
| Cartografía | Correspondencia espacial | Capas y leyendas coherentes |

Cuando se utilicen tolerancias numéricas, deberán definirse según el procedimiento, las unidades y la precisión esperada.

---

# 11. Pruebas de módulos científicos

El caso Casanare permitirá revisar la integración funcional de los módulos que se encuentren disponibles.

| Módulo | Aspecto por comprobar | Limitación de la prueba |
|---|---|---|
| EIA | Entradas, ejecución y resultados | No sustituye validación metodológica |
| VEA | Clasificación, parámetros y cálculos | Requiere revisión económica especializada |
| Pérdidas y daños | Estructura y procesamiento | Requiere revisión conceptual |
| Biodiversidad | Datos y resultados espaciales | Depende de calidad y representatividad |
| Vulnerabilidad climática | Variables e indicadores | Requiere marco metodológico verificado |

### Criterios comunes

Para cada módulo se deberá registrar:

- Versión del componente.
- Datos de entrada.
- Parámetros.
- Procedimiento ejecutado.
- Resultado obtenido.
- Advertencias.
- Errores.
- Limitaciones.
- Estado de verificación.

Los resultados no deberán presentarse como científicamente validados únicamente por haberse generado correctamente.

---

# 12. Validación del visor cartográfico

El sistema contempla un visor interactivo para consultar resultados territoriales.

Se prevé verificar su funcionamiento con capas generadas para el caso Casanare.

### Pruebas propuestas

1. Visualización de la delimitación territorial.
2. Carga de capas temáticas.
3. Correspondencia entre geometrías y atributos.
4. Visualización de leyendas.
5. Navegación y consulta.
6. Funcionamiento con distintas escalas.
7. Presentación de imágenes base.
8. Gestión de errores de carga.

### Servicio de referencia

Se contempla utilizar **Esri World Imagery** como una de las opciones de imagen base, sujeto a disponibilidad y condiciones de uso.

La imagen base no debe confundirse con una fuente de validación automática de los resultados científicos.

---

# 13. Validación de informes y productos

Los informes generados deben reflejar fielmente los datos y procedimientos utilizados.

## 13.1 Requisitos del informe

| Elemento | Verificación |
|---|---|
| Identificación | Nombre o código del estudio |
| Territorio | Área analizada |
| Fuentes | Procedencia de datos |
| Metodología | Procedimientos empleados |
| Parámetros | Valores relevantes |
| Resultados | Correspondencia con el procesamiento |
| Mapas | Información cartográfica correcta |
| Limitaciones | Advertencias y vacíos |
| Fecha y versión | Trazabilidad |

## 13.2 Requisitos cartográficos

Los mapas deberán incluir, cuando corresponda:

- Título.
- Leyenda.
- Escala.
- Orientación.
- Sistema de referencia.
- Fuente de información.
- Fecha o periodo de los datos.
- Identificación del territorio.

La ausencia de alguno de estos elementos deberá evaluarse según el propósito del mapa y las características del producto.

---

# 14. Prueba de reproducibilidad

La reproducibilidad se evaluará mediante la comparación de ejecuciones equivalentes.

### Escenario propuesto

**Ejecución A**

1. Crear un estudio.
2. Incorporar datos.
3. Definir parámetros.
4. Ejecutar procedimientos.
5. Guardar resultados.

**Ejecución B**

1. Recuperar el estudio.
2. Verificar datos y parámetros.
3. Ejecutar los mismos procedimientos.
4. Comparar resultados.

### Comparación

| Elemento | Ejecución A | Ejecución B | Evaluación |
|---|---|---|---|
| Identificación del estudio | Por registrar | Por registrar | Pendiente |
| Fuentes | Por registrar | Por registrar | Pendiente |
| Parámetros | Por registrar | Por registrar | Pendiente |
| Capas | Por registrar | Por registrar | Pendiente |
| Resultados numéricos | Por registrar | Por registrar | Pendiente |
| Informes | Por registrar | Por registrar | Pendiente |

**Criterio:** los resultados deberán ser equivalentes dentro de las tolerancias definidas, considerando diferencias técnicas justificables como metadatos temporales o identificadores de ejecución.

---

# 15. Criterios de aceptación del caso territorial

El caso Casanare podrá considerarse técnicamente satisfactorio cuando exista evidencia de que:

1. El estudio se crea y puede recuperarse.
2. El territorio se configura correctamente.
3. Los datos se incorporan y verifican.
4. Las operaciones geoespaciales generan resultados consistentes.
5. Los productos exportados son legibles.
6. Los módulos evaluados registran sus estados y resultados.
7. Los mapas corresponden a las capas procesadas.
8. Los informes contienen información trazable.
9. Los errores se identifican y documentan.
10. Las pruebas de reproducibilidad tienen resultados verificables.

**Estos criterios se aplicarán a las funcionalidades efectivamente incluidas en el alcance de la entrega.**

La aceptación técnica no implica automáticamente aceptación científica o validación territorial integral.

---

# 16. Registro de resultados

Cada prueba deberá documentarse mediante una ficha de ejecución.

### Plantilla de prueba

| Campo | Información |
|---|---|
| Código | VT-XX |
| Nombre | Denominación de la prueba |
| Fecha | Fecha de ejecución |
| Responsable | Responsable del proyecto |
| Versión del sistema | Versión o commit |
| Datos utilizados | Identificación de fuentes |
| Procedimiento | Pasos ejecutados |
| Resultado esperado | Criterio de aceptación |
| Resultado obtenido | Evidencia observada |
| Estado | Satisfactoria / Fallida / Parcial / No ejecutada |
| Evidencia | Archivo, captura o registro |
| Observaciones | Hallazgos y limitaciones |

### Registro inicial

| Código | Prueba | Estado | Evidencia |
|---|---|---|---|
| VT-01 | Crear estudio | No ejecutada en este registro | Pendiente |
| VT-02 | Cargar delimitación | No ejecutada en este registro | Pendiente |
| VT-03 | Incorporar datos | No ejecutada en este registro | Pendiente |
| VT-04 | Evaluar calidad | No ejecutada en este registro | Pendiente |
| VT-05 | Análisis espacial | No ejecutada en este registro | Pendiente |
| VT-06 | Exportar GeoPackage | No ejecutada en este registro | Pendiente |
| VT-07 | Ejecutar módulos | No ejecutada en este registro | Pendiente |
| VT-08 | Visualizar resultados | No ejecutada en este registro | Pendiente |
| VT-09 | Generar PDF | No ejecutada en este registro | Pendiente |
| VT-10 | Recuperar estudio | No ejecutada en este registro | Pendiente |
| VT-11 | Repetir procesamiento | No ejecutada en este registro | Pendiente |
| VT-12 | Gestionar errores | No ejecutada en este registro | Pendiente |

**Nota:** esta tabla registra el estado documental inicial del protocolo. No pretende sustituir ni desconocer pruebas que pudieran haberse realizado previamente y que aún no estén incorporadas a la Wiki.

---

# 17. Gestión de incidencias

Los errores identificados durante las pruebas deberán registrarse y clasificarse.

| Severidad | Descripción | Respuesta |
|---|---|---|
| Crítica | Impide ejecutar una función esencial o compromete la integridad de resultados | Atención prioritaria |
| Alta | Afecta significativamente un entregable | Corrección priorizada |
| Media | Limita una funcionalidad sin impedir todo el flujo | Programar corrección |
| Baja | Afectación menor o de presentación | Registrar y programar |

### Registro de incidencia

| Campo | Descripción |
|---|---|
| ID | Identificador |
| Fecha | Detección |
| Módulo | Componente afectado |
| Descripción | Problema observado |
| Severidad | Clasificación |
| Pasos de reproducción | Procedimiento |
| Evidencia | Registro o captura |
| Acción | Medida propuesta |
| Estado | Abierta / En corrección / Resuelta / Cerrada |

---

# 18. Replicabilidad en otros territorios

Uno de los objetivos de SIT-VEA es permitir su aplicación en diferentes territorios.

La utilización de Casanare como caso principal no debe generar dependencias territoriales permanentes en el código.

## 18.1 Condiciones para replicación

- Delimitación configurable.
- Ausencia de rutas y nombres territoriales fijos.
- Procedimientos geoespaciales reutilizables.
- Validación de fuentes.
- Parámetros documentados.
- Métodos apropiados para el contexto.
- Productos identificados por estudio.
- Gestión de información faltante.

## 18.2 Prueba adicional proyectada

Una vez estabilizado el caso Casanare, se propone seleccionar un segundo territorio con características y disponibilidad de información diferentes.

### Aspectos por comparar

| Aspecto | Casanare | Segundo territorio |
|---|---|---|
| Configuración | Por verificar | Por verificar |
| Datos disponibles | Por inventariar | Por inventariar |
| Procesamiento | Por probar | Por probar |
| Exportación | Por probar | Por probar |
| Resultados | Por documentar | Por documentar |
| Limitaciones | Por registrar | Por registrar |

El segundo territorio deberá seleccionarse según criterios explícitos de disponibilidad de información, pertinencia y viabilidad.

---

# 19. Cronograma de validación

| Periodo | Actividad | Producto |
|---|---|---|
| 9–15 nov. 2026 | Preparación y pruebas geoespaciales | Evidencias técnicas |
| 16–22 nov. 2026 | Revisión de integración de módulos | Matriz de estado |
| 23–29 nov. 2026 | Caso territorial Casanare | Registro de pruebas |
| 30 nov.–6 dic. 2026 | Correcciones y nuevas verificaciones | Informe de incidencias |
| 7–13 dic. 2026 | Documentación de resultados | Informe técnico |
| 14–19 dic. 2026 | Presentación académica | Caso demostrativo |
| Abril de 2027 | Pruebas adicionales y revisión integrada | Informe de consolidación |

Las fechas corresponden al cronograma previsto y podrán ajustarse según los resultados y recursos disponibles.

---

# 20. Riesgos asociados a la validación

| Riesgo | Consecuencia | Medida prevista |
|---|---|---|
| Datos incompletos | Limitación de análisis | Inventario y advertencias |
| Geometrías inválidas | Errores espaciales | Validación y reparación documentada |
| Sistemas de referencia incompatibles | Resultados incorrectos | Control de CRS |
| Diferencias temporales | Comparaciones inadecuadas | Registro de fechas |
| Fallas de procesamiento | Pruebas incompletas | Correcciones y repetición |
| Resultados no reproducibles | Pérdida de confiabilidad | Comparación de ejecuciones |
| Interpretación científica incorrecta | Conclusiones no sustentadas | Revisión metodológica |
| Dependencia de Casanare | Baja replicabilidad | Configuración territorial genérica |
| Documentación insuficiente | Dificultad de auditoría | Registro sistemático |

---

# 21. Productos esperados

La validación territorial deberá producir, según las funcionalidades disponibles:

1. Inventario de fuentes.
2. Registro de calidad de datos.
3. Configuración documentada del estudio.
4. Capas geoespaciales.
5. GeoPackage de resultados.
6. Mapas de prueba.
7. Informes PDF.
8. Registros de ejecución.
9. Matriz de pruebas.
10. Registro de incidencias.
11. Informe de reproducibilidad.
12. Informe de resultados y limitaciones.

Los productos efectivamente generados deberán identificarse mediante rutas, archivos o referencias verificables del repositorio.

---

# 22. Conclusiones

La validación territorial constituye un proceso necesario para verificar la capacidad de SIT-VEA de integrar información ambiental y geoespacial en estudios concretos.

Casanare se utilizará como territorio principal de pruebas durante la etapa académica, permitiendo organizar evidencias de funcionamiento, identificar errores y documentar las limitaciones del prototipo.

La evaluación deberá distinguir entre funcionamiento técnico, consistencia de resultados y validez científica.

La replicabilidad territorial será una condición importante para la consolidación del sistema, que deberá comprobarse mediante pruebas en otros territorios.

**El resultado esperado de esta etapa no es demostrar que SIT-VEA está completamente validado, sino producir evidencia verificable de sus capacidades, limitaciones y necesidades de fortalecimiento.**

---

## 🔗 Navegación

🏠 [Inicio](Home) · 🏗️ [Arquitectura](Arquitectura-del-Sistema) · 🔬 [Metodologías Científicas](Metodologias-Cientificas) · 📅 [Cronograma](Cronograma-del-Proyecto) · ⚠️ [Riesgos](Matriz-de-Riesgos) · 📈 [Avances](Avances-del-Proyecto)

---

*SIT-VEA — Documentación académica, científica y técnica del proyecto.*
