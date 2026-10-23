
# 🏗️ Arquitectura del Sistema SIT-VEA

### Sistema de Inteligencia Territorial para la Valoración y Evaluación Ambiental

**Documentación técnica · Arquitectura e integración**

---

## 1. Presentación

La arquitectura de SIT-VEA se concibe como una estructura modular para integrar la gestión de estudios territoriales, la información geoespacial, el procesamiento científico, la evaluación de calidad de datos y la generación de productos ambientales.

Su propósito es facilitar el desarrollo de un sistema mantenible, reproducible, auditable y adaptable a distintos territorios.

La arquitectura objetivo se organiza alrededor de un principio fundamental:

**Todos los estudios deben utilizar un mismo motor de procesamiento científico y geoespacial, independientemente de que sean nuevos o recuperados.**

Esta página documenta el diseño previsto del sistema. La correspondencia entre esta arquitectura y el código existente deberá verificarse mediante revisión técnica.

---

## 2. Objetivo de la arquitectura

Definir una organización técnica que permita integrar los diferentes componentes de SIT-VEA, establecer sus responsabilidades y describir los flujos de información necesarios para procesar estudios ambientales territoriales.

### Objetivos específicos

1. Establecer una arquitectura modular.
2. Unificar los flujos de creación y recuperación de estudios.
3. Separar la gestión de información del procesamiento científico.
4. Integrar herramientas y formatos geoespaciales.
5. Incorporar controles de calidad y trazabilidad.
6. Facilitar la generación de mapas, matrices e informes.
7. Permitir pruebas, mantenimiento y ampliaciones futuras.

---

## 3. Principios de diseño

| Principio | Aplicación prevista |
|---|---|
| Modularidad | Separación de responsabilidades entre componentes |
| Reutilización | Uso de servicios comunes para distintos estudios |
| Reproducibilidad | Registro de datos, parámetros y procedimientos |
| Trazabilidad | Identificación de fuentes y transformaciones |
| Interoperabilidad | Uso de formatos geoespaciales documentados |
| Escalabilidad territorial | Adaptación a diferentes áreas de estudio |
| Mantenibilidad | Organización del código y reducción de duplicaciones |
| Integridad | Protección de estudios y productos |
| Transparencia científica | Identificación de métodos, supuestos y limitaciones |
| Verificabilidad | Pruebas y evidencias del funcionamiento |

---

## 4. Arquitectura lógica general

La arquitectura objetivo se organiza en siete capas funcionales.

| Capa | Función principal |
|---|---|
| 1. Presentación | Interacción con usuarios y visualización |
| 2. Gestión de estudios | Creación, recuperación y configuración |
| 3. Ingesta y calidad | Incorporación, validación y normalización de datos |
| 4. Procesamiento geoespacial | Operaciones espaciales y generación de capas |
| 5. Procesamiento científico | Ejecución de metodologías ambientales |
| 6. Persistencia y trazabilidad | Conservación de estudios, fuentes y resultados |
| 7. Productos y reportes | Exportación, cartografía e informes |

Estas capas representan responsabilidades lógicas. No implican necesariamente siete aplicaciones o servicios desplegados de manera independiente.

---

## 5. Diagrama general de arquitectura

El siguiente esquema representa el flujo lógico propuesto.

```text
                  ┌─────────────────────────┐
                  │        USUARIO          │
                  │  Interfaz SIT-VEA       │
                  └────────────┬────────────┘
                               │
                  ┌────────────▼────────────┐
                  │   GESTIÓN DE ESTUDIOS   │
                  │  Nuevo / Recuperado     │
                  └────────────┬────────────┘
                               │
                  ┌────────────▼────────────┐
                  │  CONFIGURACIÓN COMÚN    │
                  │ Territorio / Parámetros │
                  └────────────┬────────────┘
                               │
                  ┌────────────▼────────────┐
                  │ INGESTA Y CALIDAD       │
                  │ Datos / Validaciones    │
                  └────────────┬────────────┘
                               │
                  ┌────────────▼────────────┐
                  │ MOTOR GEOESPACIAL COMÚN │
                  │ Geometrías / Cruces SIG │
                  └────────────┬────────────┘
                               │
                  ┌────────────▼────────────┐
                  │ MÓDULOS CIENTÍFICOS     │
                  │ EIA / VEA / Pérdidas    │
                  │ Biodiversidad / Clima   │
                  └────────────┬────────────┘
                               │
                  ┌────────────▼────────────┐
                  │ AUDITORÍA Y TRAZABILIDAD│
                  │ Fuentes / Parámetros    │
                  └────────────┬────────────┘
                               │
                  ┌────────────▼────────────┐
                  │ PRODUCTOS Y RESULTADOS  │
                  │ GPKG / Mapas / PDF      │
                  └─────────────────────────┘
```

**Interpretación:** El diagrama describe una secuencia conceptual. En una implementación concreta, los controles de calidad, la persistencia y la trazabilidad también pueden ejecutarse transversalmente en varias etapas.

---

## 6. Capa de presentación

La capa de presentación constituye el punto de interacción entre los usuarios y las funcionalidades del sistema.

### Responsabilidades previstas

- Presentar opciones de gestión de estudios.
- Permitir seleccionar o definir un territorio.
- Facilitar la incorporación de información.
- Mostrar estados de procesamiento.
- Presentar advertencias y resultados.
- Facilitar la consulta de mapas y reportes.

### Componentes de interfaz previstos

| Componente | Función |
|---|---|
| Panel de estudios | Acceso a estudios nuevos y existentes |
| Configuración territorial | Definición del área de análisis |
| Formularios de información | Incorporación y revisión de datos |
| Panel de procesamiento | Seguimiento de operaciones |
| Visor cartográfico | Consulta espacial de resultados |
| Panel de resultados | Acceso a productos e informes |

La implementación efectiva de cada componente deberá verificarse en el prototipo.

---

## 7. Gestión de estudios

La gestión de estudios permite organizar las unidades de trabajo territorial.

### 7.1 Creación de un estudio nuevo

El flujo previsto comprende:

1. Crear un identificador de estudio.
2. Definir el territorio de análisis.
3. Registrar información de configuración.
4. Crear la estructura de almacenamiento.
5. Incorporar fuentes de datos.
6. Ejecutar el motor común de procesamiento.
7. Conservar resultados y estado del estudio.

### 7.2 Recuperación de un estudio existente

El flujo previsto comprende:

1. Seleccionar un estudio previamente guardado.
2. Recuperar su configuración.
3. Verificar la disponibilidad de datos.
4. Restaurar parámetros y estado.
5. Identificar productos existentes.
6. Continuar mediante el mismo motor de procesamiento.
7. Registrar nuevos resultados y cambios.

### 7.3 Regla de integración

Los estudios nuevos y recuperados deben compartir las mismas funciones científicas y geoespaciales.

| Aspecto | Estudio nuevo | Estudio recuperado |
|---|---|---|
| Identificador | Se crea | Se recupera |
| Configuración | Se define | Se restaura |
| Fuentes de datos | Se incorporan | Se verifican o actualizan |
| Motor geoespacial | Común | Común |
| Módulos científicos | Comunes | Comunes |
| Generación de productos | Común | Común |
| Trazabilidad | Se inicia | Se continúa |

**Criterio de verificación:** ante datos, parámetros y versiones equivalentes, ambos flujos deben generar resultados equivalentes dentro de las tolerancias definidas para cada proceso.

---

## 8. Ingesta y gestión de información

La capa de ingesta tiene como propósito incorporar información proveniente de distintas fuentes y preparar los datos para su procesamiento.

### Modalidades previstas

| Modalidad | Descripción |
|---|---|
| Manual | Información proporcionada directamente por el usuario |
| Automática | Información obtenida mediante procedimientos automatizados |
| Mixta | Combinación de datos manuales y automatizados |

### Tipos de información

- Límites territoriales.
- Capas ambientales.
- Coberturas y ecosistemas.
- Registros de biodiversidad.
- Variables climáticas.
- Actividades y presiones ambientales.
- Información económica.
- Indicadores territoriales.

### Controles de calidad

La arquitectura debe permitir identificar:

1. Registros incompletos.
2. Valores fuera de rangos esperados.
3. Geometrías inválidas.
4. Sistemas de referencia incompatibles.
5. Duplicaciones.
6. Inconsistencias entre unidades.
7. Fuentes sin metadatos suficientes.
8. Vacíos de información.

Cuando los datos sean insuficientes, el sistema deberá registrar la limitación y, cuando resulte pertinente, generar orientaciones o plantillas para completar la información.

**No se deben sustituir automáticamente datos ausentes por valores inventados.**

---

## 9. Motor de procesamiento geoespacial

El motor geoespacial constituye un componente transversal del sistema.

### Funciones previstas

- Lectura de información espacial.
- Validación de geometrías.
- Transformación de sistemas de referencia.
- Operaciones de intersección.
- Análisis de superposición.
- Cálculo de áreas y distancias.
- Integración de capas temáticas.
- Generación de productos cartográficos.
- Exportación de información geográfica.

### Formato de intercambio y resultados

Se contempla el uso de **GeoPackage (GPKG)** como formato para almacenar y compartir productos geoespaciales.

| Elemento | Consideración |
|---|---|
| Geometrías | Verificar su validez |
| Sistema de referencia | Documentar el CRS utilizado |
| Unidades | Evitar cálculos incompatibles |
| Atributos | Mantener nombres y tipos consistentes |
| Fuentes | Conservar información de procedencia |
| Exportación | Verificar integridad del archivo generado |

### Escalabilidad territorial

La arquitectura debe permitir cambiar el territorio de análisis sin modificar de forma estructural los algoritmos.

Casanare se utilizará como caso principal de pruebas, pero no debe constituir una dependencia fija del código.

---

## 10. Motor de procesamiento científico

El motor científico articula los módulos especializados de SIT-VEA.

### Componentes previstos

| Módulo | Propósito |
|---|---|
| EIA | Evaluación de impactos ambientales |
| VEA | Valoración económica ambiental |
| Pérdidas y daños | Análisis de afectaciones ambientales y climáticas |
| Biodiversidad | Integración y análisis de información ecológica |
| Vulnerabilidad climática | Evaluación de variables de amenaza y vulnerabilidad |

### Requisitos de integración

Cada módulo debe procurar:

- Recibir entradas definidas y documentadas.
- Validar los datos requeridos.
- Registrar parámetros metodológicos.
- Ejecutar procedimientos identificables.
- Producir resultados estructurados.
- Comunicar errores y limitaciones.
- Permitir pruebas independientes.
- Integrarse con la trazabilidad general.

### Separación de responsabilidades

La arquitectura debe distinguir entre:

**Procesamiento técnico:** ejecución de operaciones informáticas.

**Aplicación metodológica:** implementación de procedimientos científicos.

**Validación científica:** evaluación independiente de la pertinencia y consistencia de esos procedimientos.

El funcionamiento informático de un módulo no demuestra por sí solo su validez científica.

---

## 11. Integración de Evaluación de Impacto Ambiental

El módulo EIA busca apoyar la identificación y evaluación de relaciones entre actividades, factores ambientales e impactos.

Entre las referencias metodológicas previstas se encuentra el enfoque de redes complejas asociado a Martínez Bernal y colaboradores (2016), junto con materiales de referencia del caso Boquerón.

### Responsabilidades previstas

- Organizar actividades y factores ambientales.
- Representar relaciones de impacto.
- Procesar matrices o estructuras de relaciones.
- Aplicar los procedimientos metodológicos documentados.
- Generar resultados interpretables.
- Conservar la trazabilidad de parámetros y cálculos.

La correspondencia entre la implementación y las referencias metodológicas deberá ser revisada antes de afirmar su validación científica.

---

## 12. Integración de Valoración Económica Ambiental

El módulo VEA busca organizar información sobre servicios ecosistémicos, métodos de valoración y parámetros económicos.

### Referencias de clasificación

Se contempla el uso de **CICES 5.2** como referencia para la clasificación de servicios ecosistémicos.

### Responsabilidades previstas

- Identificar servicios ecosistémicos.
- Asociar información ambiental y territorial.
- Registrar métodos de valoración.
- Documentar parámetros económicos.
- Conservar unidades y supuestos.
- Generar resultados trazables.
- Identificar incertidumbres y limitaciones.

Los métodos de valoración deberán seleccionarse de acuerdo con la naturaleza del servicio, la información disponible y la pertinencia metodológica.

---

## 13. Integración de pérdidas y daños

El componente de pérdidas y daños busca apoyar el análisis de afectaciones relacionadas con procesos ambientales y climáticos.

### Responsabilidades previstas

- Organizar categorías de afectaciones.
- Diferenciar dimensiones económicas y no económicas cuando corresponda.
- Relacionar información territorial y ambiental.
- Registrar fuentes y supuestos.
- Documentar limitaciones e incertidumbre.
- Generar resultados estructurados.

La metodología específica deberá revisarse para evitar confundir impactos ambientales, pérdidas económicas y daños no económicos.

---

## 14. Biodiversidad y vulnerabilidad climática

### Biodiversidad

El componente de biodiversidad contempla la integración de registros biológicos, información ecosistémica y variables espaciales pertinentes.

Los controles deben considerar:

- Procedencia de registros.
- Calidad de coordenadas.
- Consistencia taxonómica.
- Cobertura espacial.
- Posibles sesgos de muestreo.
- Limitaciones de interpretación.

### Vulnerabilidad climática

El componente climático contempla el análisis de variables relacionadas con amenazas, exposición, sensibilidad y capacidad adaptativa, según la metodología seleccionada.

La arquitectura debe permitir registrar las definiciones, fuentes y procedimientos utilizados.

También se contempla revisar la integración de enfoques y herramientas como SIIVRA, precisando su alcance metodológico y técnico.

---

## 15. Persistencia y almacenamiento

La arquitectura debe permitir conservar el estado de los estudios, sus datos y sus productos.

### Elementos a almacenar

| Elemento | Contenido |
|---|---|
| Identificación del estudio | Código y metadatos |
| Configuración | Territorio y parámetros |
| Fuentes | Origen, fecha y versión |
| Datos de entrada | Información utilizada |
| Resultados intermedios | Productos de procesamiento |
| Resultados finales | Mapas, matrices y reportes |
| Registro de ejecución | Operaciones y estados |
| Incidencias | Errores y advertencias |
| Respaldos | Copias recuperables |

### Requisitos de integridad

- Evitar sobrescrituras accidentales.
- Mantener identificadores consistentes.
- Verificar la existencia de archivos.
- Registrar versiones cuando corresponda.
- Facilitar respaldos y recuperación.
- Detectar estados incompletos o corruptos.

---

## 16. Auditoría y trazabilidad

La trazabilidad debe operar transversalmente sobre los componentes del sistema.

### Información mínima de auditoría

| Campo | Descripción |
|---|---|
| ID de estudio | Identificador del análisis |
| Fecha y hora | Momento de ejecución |
| Fuente | Procedencia de la información |
| Versión de datos | Identificación de la versión utilizada |
| Módulo | Componente que ejecutó la operación |
| Procedimiento | Operación realizada |
| Parámetros | Valores empleados |
| Resultado | Producto generado |
| Estado | Exitoso, parcial o fallido |
| Observaciones | Advertencias y limitaciones |

### Propósito

Permitir reconstruir el proceso seguido para producir un resultado y facilitar la identificación de diferencias entre ejecuciones.

---

## 17. Generación de productos

SIT-VEA contempla diferentes tipos de productos.

| Producto | Formato o presentación prevista | Utilidad |
|---|---|---|
| Capas geoespaciales | GeoPackage | Consulta y procesamiento |
| Mapas | Visualización cartográfica | Interpretación territorial |
| Matrices | Tablas estructuradas | Análisis de resultados |
| Informes | PDF | Documentación de estudios |
| Registros de ejecución | Archivos o registros estructurados | Auditoría |
| Reportes de calidad | Tablas o informes | Identificación de limitaciones |

### Visor cartográfico

Se contempla un visor interactivo que permita presentar información territorial y utilizar servicios cartográficos, incluida la posibilidad de visualizar imágenes satelitales mediante **Esri World Imagery**, sujeto a disponibilidad y condiciones de uso del servicio.

### Informes

Los informes deberán procurar incorporar:

- Identificación del estudio.
- Descripción del territorio.
- Fuentes de información.
- Metodologías utilizadas.
- Parámetros relevantes.
- Resultados.
- Mapas y elementos cartográficos.
- Limitaciones e incertidumbres.

---

## 18. Reproducibilidad

La reproducibilidad constituye un requisito transversal de SIT-VEA.

### Condiciones necesarias

1. Identificar los datos utilizados.
2. Conservar versiones y configuraciones.
3. Registrar parámetros.
4. Documentar procedimientos.
5. Controlar fuentes de variabilidad.
6. Ejecutar pruebas comparativas.
7. Definir tolerancias cuando existan operaciones numéricas.
8. Registrar las diferencias detectadas.

### Prueba propuesta

**Escenario A:** crear un estudio nuevo con un conjunto determinado de datos y parámetros.

**Escenario B:** recuperar ese mismo estudio y ejecutar nuevamente los procedimientos equivalentes.

**Resultado esperado:** obtener productos equivalentes, dentro de las tolerancias definidas, sin diferencias atribuibles a rutas de procesamiento inconsistentes.

La prueba deberá documentar tanto los resultados satisfactorios como las discrepancias.

---

## 19. Pruebas de arquitectura

| ID | Prueba propuesta | Resultado esperado |
|---|---|---|
| PA-01 | Crear estudio nuevo | Estudio identificable y recuperable |
| PA-02 | Recuperar estudio | Configuración restaurada |
| PA-03 | Comparar flujos | Procesamiento equivalente |
| PA-04 | Validar datos espaciales | Errores identificados |
| PA-05 | Exportar GeoPackage | Archivo íntegro y legible |
| PA-06 | Ejecutar módulos | Estados y resultados documentados |
| PA-07 | Generar mapa | Representación espacial verificable |
| PA-08 | Generar informe | Documento con información pertinente |
| PA-09 | Restaurar respaldo | Recuperación comprobable |
| PA-10 | Repetir procesamiento | Resultados reproducibles |

Estas pruebas representan criterios propuestos. Su ejecución y resultado deberán registrarse en la documentación de avances.

---

## 20. Estado de implementación y verificación

La siguiente tabla diferencia los objetivos de arquitectura de la evidencia que debe recopilarse.

| Componente | Arquitectura objetivo | Evidencia requerida | Estado documental |
|---|---|---|---|
| Gestión de estudios | Flujos nuevo y recuperado | Pruebas funcionales | Pendiente de verificación |
| Motor común | Procesamiento unificado | Revisión de código y pruebas | Pendiente de verificación |
| Ingesta de datos | Manual, automática y mixta | Pruebas de entradas | Pendiente de verificación |
| Calidad de datos | Validaciones y advertencias | Reportes de calidad | Pendiente de verificación |
| Motor geoespacial | Procesamiento y exportación | Archivos y pruebas | Pendiente de verificación |
| EIA | Integración metodológica | Código y revisión científica | Pendiente de verificación |
| VEA | Integración metodológica | Código y revisión científica | Pendiente de verificación |
| Pérdidas y daños | Procesamiento especializado | Código y revisión científica | Pendiente de verificación |
| Biodiversidad | Integración de datos e indicadores | Pruebas y revisión | Pendiente de verificación |
| Vulnerabilidad climática | Procesamiento de indicadores | Pruebas y revisión | Pendiente de verificación |
| Trazabilidad | Registro de operaciones | Bitácoras verificables | Pendiente de verificación |
| Visor cartográfico | Visualización interactiva | Prueba de interfaz | Pendiente de verificación |
| Informes PDF | Generación de reportes | Archivos de muestra | Pendiente de verificación |

**Nota:** "Pendiente de verificación" significa que esta página no incorpora todavía evidencia suficiente para confirmar el estado del componente. No significa necesariamente que el componente no exista o no funcione.

---

## 21. Riesgos de arquitectura

| Riesgo | Consecuencia | Medida prevista |
|---|---|---|
| Duplicación de procesamiento | Resultados inconsistentes | Motor común |
| Dependencias rígidas del territorio | Baja escalabilidad | Configuración territorial |
| Datos de baja calidad | Resultados poco confiables | Validaciones y reportes |
| Falta de trazabilidad | Dificultad de auditoría | Registro transversal |
| Módulos excesivamente acoplados | Dificultad de mantenimiento | Interfaces y responsabilidades definidas |
| Fallas de persistencia | Pérdida de estudios | Respaldos y recuperación |
| Resultados no reproducibles | Limitaciones científicas | Pruebas comparativas |
| Integración científica incorrecta | Conclusiones cuestionables | Revisión especializada |

---

## 22. Plan de verificación de arquitectura

La revisión de la arquitectura deberá avanzar mediante las siguientes actividades:

| Etapa | Actividad | Producto |
|---|---|---|
| 1 | Identificar componentes reales del repositorio | Inventario técnico |
| 2 | Revisar dependencias y flujos | Mapa de arquitectura implementada |
| 3 | Comparar implementación con diseño objetivo | Matriz de brechas |
| 4 | Ejecutar pruebas prioritarias | Evidencias de funcionamiento |
| 5 | Registrar fallas y limitaciones | Informe de hallazgos |
| 6 | Priorizar correcciones | Plan de mejoras |
| 7 | Actualizar documentación | Arquitectura verificada |

Este proceso permitirá sustituir progresivamente las descripciones previstas por información confirmada del sistema.

---

## 23. Conclusiones

La arquitectura objetivo de SIT-VEA propone integrar la gestión de estudios, el procesamiento geoespacial, los módulos científicos y la generación de productos mediante responsabilidades claramente diferenciadas.

El motor común de procesamiento constituye el eje de integración del sistema y una condición importante para su reproducibilidad.

La trazabilidad, la calidad de datos y la persistencia deben funcionar como capacidades transversales, no como tareas aisladas al final del procesamiento.

La revisión del código existente y las pruebas técnicas permitirán determinar qué componentes cumplen actualmente esta arquitectura, cuáles requieren ajustes y cuáles corresponden a desarrollos futuros.

**La arquitectura documentada constituye una referencia de diseño y deberá actualizarse conforme se verifique la implementación real.**

---

## 🔗 Navegación

🏠 [Inicio](Home) · 🧩 [Alcance y EDT](Alcance-del-Proyecto) · 📅 [Cronograma](Cronograma-del-Proyecto) · ⚠️ [Riesgos](Matriz-de-Riesgos) · 🔬 [Metodologías Científicas](Metodologias-Cientificas) · 🗺️ [Validación Territorial](Validacion-Territorial) · 📈 [Avances](Avances-del-Proyecto)

---

*SIT-VEA — Documentación académica y técnica del proyecto.*
