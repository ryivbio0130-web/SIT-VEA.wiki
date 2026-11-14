<html>
<body>
<!--StartFragment--><h1><span>Ejecución Proyecto — Semana 2</span></h1><p><strong><span>Proyecto:</span></strong><span> SIT-VEA — Sistema de Inteligencia Territorial para la Valoración y Evaluación Ambiental</span><br><strong><span>Periodo:</span></strong><span> 2 al 8 de noviembre de 2026</span><br><strong><span>Fase:</span></strong><span> Ejecución académica</span><br><strong><span>Actividades programadas:</span></strong><span> A04, A05 y A06</span><br><strong><span>Paquetes EDT:</span></strong><span> 3.1, 3.2 y 3.3</span><br><strong><span>Hito:</span></strong><span> H02 — Flujos de estudio revisados</span><br><strong><span>Versión alcanzada:</span></strong><span> SIT-VEA 1.4.0</span></p><h2><span>1. Cumplimiento del cronograma</span></h2><p><span>Durante la segunda semana se avanzó en la integración funcional y arquitectónica del motor SIT-VEA, tomando como referencia los requerimientos establecidos durante el diagnóstico de la Semana 1.</span></p><p><span>El trabajo se concentró en corregir la separación existente entre los procedimientos para iniciar un estudio nuevo y continuar uno previamente desarrollado. Esta condición representaba una limitación de la arquitectura, debido a que ambos procedimientos podían seguir rutas diferentes de procesamiento.</span></p><p><span>Como resultado, se implementó un núcleo común de ejecución mediante la función </span><code><span>motor.ejecutar</span></code><span>, permitiendo que la creación y recuperación de estudios compartieran los mismos procedimientos científicos y geoespaciales. Las diferencias entre ambas modalidades quedaron asociadas principalmente a la creación, recuperación y actualización del estado del proyecto.</span></p><p><span>Paralelamente, se incorporaron mecanismos de conservación de fuentes, gestión de respaldos, actualización selectiva de resultados, selección modular de procedimientos y fortalecimiento de la ingesta automática.</span></p><h3><span>Actividades programadas y ejecutadas</span></h3>
Código | Actividad | Ejecución realizada | Estado
-- | -- | -- | --
A04 | Verificación de estudios nuevos | Implementación y pruebas del inicio de estudios mediante el motor común, con selección de procedimientos y diagnóstico de entradas. | Completada
A05 | Verificación de estudios existentes | Pruebas de recuperación, restauración de respaldos, conservación de fuentes y continuación de estudios. | Completada
A06 | Verificación del motor común | Unificación del procesamiento y pruebas de equivalencia entre estudios nuevos, continuados y restaurados. | Completada

<p><span>Los registros de pruebas fueron generados durante la semana y se conservan como evidencia técnica del avance. La presente página constituye su sistematización para el seguimiento académico.</span></p><h3><span>Balance semanal</span></h3><p><span>Durante la Semana 2 se alcanzó un avance significativo en la integración arquitectónica de SIT-VEA, mediante la implementación y verificación de un núcleo común de procesamiento para estudios nuevos, continuados y restaurados.</span></p><p><span>Se incorporaron capacidades adicionales de selección modular, gestión de información, recuperación de respaldos, diagnóstico técnico y adquisición automática de fuentes externas.</span></p><p><span>La evolución hasta la versión 1.4.0 permitió alcanzar 89 pruebas automatizadas aprobadas, sin fallos registrados en la batería final.</span></p><p><strong><span>Cumplimiento semanal:</span></strong><span> 100 % de las actividades A04, A05 y A06.</span></p><p><strong><span>Hito H02:</span></strong><span> cumplido mediante evidencia de pruebas de ambos flujos.</span></p><p><strong><span>Desviación del cronograma:</span></strong><span> sin retrasos identificados en las actividades previstas.</span></p><p><strong><span>Aspectos pendientes:</span></strong><span> validación ampliada de los mecanismos de ingesta, revisión geoespacial de productos, pruebas integrales en Google Colab y fortalecimiento de las estructuras definitivas de información.</span></p><p><strong><span>Continuidad:</span></strong><span> durante la Semana 3, del 9 al 15 de noviembre, se abordarán las actividades A07, A08 y A09, correspondientes a las pruebas de ingesta y calidad de datos, procesamiento geoespacial y revisión de productos y respaldos.</span></p><div><hr></div><h3><span>Referencias internas del proyecto</span></h3><ul><li><p><a href="https://github.com/ryivbio0130-web/SIT-VEA/wiki/Ejecucion-Semana-1"><span>Ejecución — Semana 1</span></a></p></li><li><p><a href="https://github.com/ryivbio0130-web/SIT-VEA/wiki/Cronograma-del-Proyecto"><span>Cronograma del Proyecto</span></a></p></li><li><p><a href="https://github.com/ryivbio0130-web/SIT-VEA/wiki/Alcance-del-Proyecto"><span>Alcance del Proyecto</span></a></p></li><li><p><a href="https://github.com/ryivbio0130-web/SIT-VEA/wiki/Matriz-de-Riesgos"><span>Matriz de Riesgos</span></a></p></li><li><p><a href="https://github.com/ryivbio0130-web/SIT-VEA/wiki/Arquitectura-del-Sistema"><span>Arquitectura del Sistema</span></a></p></li><li><p><a href="https://github.com/ryivbio0130-web/SIT-VEA/wiki/Avances-del-Proyecto"><span>Avances del Proyecto</span></a></p></li></ul><!--EndFragment-->
</body>
</html># Ejecución Proyecto — Semana 2

**Proyecto:** SIT-VEA — Sistema de Inteligencia Territorial para la Valoración y Evaluación Ambiental  
**Periodo:** 2 al 8 de noviembre de 2026  
**Fase:** Ejecución académica  
**Actividades programadas:** A04, A05 y A06  
**Paquetes EDT:** 3.1, 3.2 y 3.3  
**Hito:** H02 — Flujos de estudio revisados  
**Versión alcanzada:** SIT-VEA 1.4.0

## 1. Cumplimiento del cronograma

Durante la segunda semana se avanzó en la integración funcional y arquitectónica del motor SIT-VEA, tomando como referencia los requerimientos establecidos durante el diagnóstico de la Semana 1.

El trabajo se concentró en corregir la separación existente entre los procedimientos para iniciar un estudio nuevo y continuar uno previamente desarrollado. Esta condición representaba una limitación de la arquitectura, debido a que ambos procedimientos podían seguir rutas diferentes de procesamiento.

Como resultado, se implementó un núcleo común de ejecución mediante la función `motor.ejecutar`, permitiendo que la creación y recuperación de estudios compartieran los mismos procedimientos científicos y geoespaciales. Las diferencias entre ambas modalidades quedaron asociadas principalmente a la creación, recuperación y actualización del estado del proyecto.

Paralelamente, se incorporaron mecanismos de conservación de fuentes, gestión de respaldos, actualización selectiva de resultados, selección modular de procedimientos y fortalecimiento de la ingesta automática.

### Actividades programadas y ejecutadas

| Código | Actividad | Ejecución realizada | Estado |
|---|---|---|---|
| A04 | Verificación de estudios nuevos | Implementación y pruebas del inicio de estudios mediante el motor común, con selección de procedimientos y diagnóstico de entradas. | Completada |
| A05 | Verificación de estudios existentes | Pruebas de recuperación, restauración de respaldos, conservación de fuentes y continuación de estudios. | Completada |
| A06 | Verificación del motor común | Unificación del procesamiento y pruebas de equivalencia entre estudios nuevos, continuados y restaurados. | Completada |

### Evolución técnica de las versiones

Durante la semana se desarrollaron cuatro versiones sucesivas del motor integrado:

| Versión | Fecha | Avance principal | Pruebas aprobadas |
|---|---|---|---:|
| 1.1.0 | 4 de noviembre | Contratos de entrada, diagnósticos verificables, recuperación y motor común. | 44 |
| 1.2.0 | 4 de noviembre | Selección explícita de procedimientos y conservación de la selección al continuar estudios. | 60 |
| 1.3.0 | 5 de noviembre | Complementos EIA, sensibilidad de relaciones y entradas mediante DataFrames. | 72 |
| 1.4.0 | 5 de noviembre | Ampliación de la ingesta automática, conectores, auditoría y recuperación sin conexión. | 89 |

Los resultados corresponden a pruebas automatizadas registradas para cada versión. Las cifras son acumuladas dentro de la evolución de las baterías de prueba y no representan estudios territoriales independientes.

### Principales funcionalidades incorporadas

**Motor común de procesamiento.** Se sustituyó la bifurcación entre procedimientos de ejecución por una función canónica. El sistema permite crear, continuar y restaurar estudios manteniendo un procesamiento común.

**Gestión y recuperación del estado.** Se incorporaron mecanismos de respaldo portable, conservación de fuentes, caché con controles de integridad, registro de versiones y actualización selectiva de módulos.

**Selección modular de servicios.** Se habilitó la selección individual de procedimientos EIA, VEA, pérdidas y daños, clima, población y comparación temporal. También se incorporó un diagnóstico de posibilidades para identificar procedimientos disponibles y requisitos pendientes.

**Contratos de información.** Se fortalecieron las plantillas, esquemas de validación y diagnósticos de entrada, incluyendo identificación de fuentes faltantes, incompatibilidades y condiciones necesarias para ejecutar determinados análisis.

**Ingesta automática.** La versión 1.4 incorporó doce conectores de datos y documentos, con identificación de cobertura territorial, periodos, límites de consulta y disponibilidad de información. Se contemplaron mecanismos de caché y recuperación sin red.

**Integración de productos.** Se conservaron las capacidades de generación de matrices, GeoPackage, informes PDF, visor, auditorías, plantillas y respaldos, incorporando registros adicionales de procedencia y adquisición.

### Cumplimiento semanal

**Avance planificado:** verificación de los dos flujos de gestión de estudios y del motor común.

**Avance ejecutado:** implementación y verificación automatizada de ambos flujos mediante una arquitectura compartida.

**Cumplimiento de las actividades A04, A05 y A06: 100 %.**

**Desviación del cronograma:** no se identificaron retrasos en las tres actividades programadas.

**Hito H02:** cumplido, sustentado en los registros de pruebas del motor integrado.

El porcentaje expresa el cumplimiento de las actividades de la semana. No significa que todos los módulos de SIT-VEA hayan alcanzado madurez científica, operativa o comercial.

## 2. Control de calidad

Durante la segunda semana se realizaron verificaciones automatizadas para comprobar el funcionamiento del motor integrado, la consistencia de los procedimientos y la conservación de información durante la recuperación de estudios.

Las pruebas se desarrollaron progresivamente hasta alcanzar 89 casos aprobados y cero fallos en la versión 1.4.0.

### Resultados de verificación

| Criterio de calidad | Verificación realizada | Resultado |
|---|---|---|
| Integración arquitectónica | Inicio y continuación mediante una misma función de ejecución. | Verificado mediante pruebas automatizadas. |
| Equivalencia de resultados | Comparación de matrices, geometrías y resultados con entradas equivalentes. | Equivalencia verificada en los casos de prueba. |
| Recuperación | Restauración de respaldos y continuación de estudios. | Pruebas aprobadas. |
| Integridad de información | Conservación de identificadores, geometrías originales, fuentes y parámetros. | Controles automatizados aprobados. |
| Selección modular | Ejecución exclusiva de procedimientos seleccionados y modificación de la selección. | Pruebas aprobadas. |
| Actualización selectiva | Reutilización de resultados válidos y recálculo de componentes modificados. | Pruebas aprobadas. |
| Diagnóstico de entradas | Identificación de datos faltantes, incompatibilidades y estados no estimables. | Pruebas aprobadas. |
| Ingesta automática | Consultas, paginación, caché, fallos de red y recuperación de originales. | Pruebas automatizadas y consultas reales documentadas. |

### Verificación de ingesta automática

La versión 1.4 incorporó pruebas de consulta sobre una delimitación geográfica reducida próxima a Yopal, Casanare, con el propósito de comprobar el funcionamiento de los mecanismos de adquisición de información.

Se registró la recuperación de información de ecosistemas y coberturas del IDEAM, clasificaciones CICES, datos municipales del DANE y fuentes de contexto. También se documentaron consultas que no devolvieron información local o cuyos resultados requerían revisión adicional.

Se verificó la restauración de un respaldo y la continuación de un estudio con las conexiones HTTP bloqueadas, conservando resultados equivalentes y reutilizando información previamente adquirida.

Estos ejercicios constituyen pruebas acotadas de funcionamiento y no una evaluación ambiental completa del territorio.

### Limitaciones del control de calidad

Los registros de verificación establecen las siguientes restricciones:

- No se ejecutó una sesión autenticada de Google Colab y Google Drive. El código del notebook fue revisado y probado localmente.
- No se realizó una nueva revisión visual integral del visor en un navegador completo; sus controles se verificaron mediante pruebas automatizadas.
- No se repitió el procesamiento completo del estudio piloto de Casanare con la versión 1.4.
- Las pruebas funcionales no certifican la validez científica, causalidad, representatividad territorial ni transferibilidad económica de los resultados.
- La adquisición automática no garantiza la obtención de todos los datos requeridos para cualquier estudio.

**Resultado del control de calidad:** se dispone de evidencia favorable de integración y funcionamiento del motor común, con limitaciones operativas y científicas expresamente documentadas.

## 3. Comunicación y colaboración

El desarrollo continuó bajo una modalidad de trabajo principalmente individual, con apoyo de herramientas de inteligencia artificial para la revisión de código, estructuración de funcionalidades, identificación de errores y formulación de pruebas.

Durante la semana, la coordinación técnica se concentró en traducir los requerimientos de la fase de diagnóstico en modificaciones verificables del motor.

Se mantuvo la trazabilidad mediante documentación técnica, registros de cambios y archivos de resultados de pruebas correspondientes a las versiones desarrolladas.

### Registro de comunicación y documentación

| Aspecto | Ejecución |
|---|---|
| Responsable | Desarrollo y seguimiento individual del proyecto. |
| Apoyo técnico | Herramientas de inteligencia artificial para integración, revisión y pruebas. |
| Coordinación | Revisión iterativa de requerimientos, funcionalidades y resultados. |
| Documentación | Actualización de `CAMBIOS.md`, guías de entrada, especificaciones y registros de verificación. |
| Evidencias | Registros de pruebas por versión, archivos de configuración, ejemplos y productos de ensayo. |
| Reuniones | No se documentan reuniones formales de equipo durante el periodo. |

La documentación generada permite identificar los cambios introducidos en cada versión y distinguir las funcionalidades verificadas de aquellas que permanecen sujetas a pruebas posteriores.

## 4. Gestión de riesgos

La ejecución de la segunda semana permitió implementar medidas de tratamiento relacionadas con los riesgos identificados durante el diagnóstico inicial.

El seguimiento se realizó utilizando los códigos establecidos en la Matriz de Riesgos del Proyecto, sin crear una clasificación paralela.

### Seguimiento de riesgos priorizados

| Código | Riesgo | Tratamiento durante la Semana 2 | Situación al cierre |
|---|---|---|---|
| R-01 | Fallas en la integración del motor común. | Unificación mediante `motor.ejecutar` y pruebas de equivalencia entre flujos. | Medidas implementadas y verificadas en pruebas. |
| R-03 | Información territorial incompleta o inconsistente. | Contratos de entrada, diagnósticos, validaciones y conservación de fuentes. | Riesgo persistente, con mejores mecanismos de identificación. |
| R-04 | Métodos sin validación científica suficiente. | Separación explícita entre verificación funcional y validez científica. | Pendiente de validación especializada. |
| R-11 | Dependencia de herramientas o servicios externos. | Caché, recuperación sin red, registro de fallos y preservación de fuentes. | Medidas de mitigación verificadas parcialmente. |
| R-13 | Resultados no reproducibles. | Conservación de parámetros, respaldos, firmas y pruebas de equivalencia. | Controles funcionales implementados; requiere seguimiento. |
| R-14 | Dificultades de uso e interpretación. | Diagnóstico de posibilidades, plantillas y orientaciones sobre entradas. | Mejoras incorporadas; experiencia completa de usuario pendiente de revisión. |
| R-18 | Cambios de alcance sin control. | Versionamiento y documentación de nuevas funcionalidades. | Requiere seguimiento frente al alcance y cronograma académico. |

### Balance de riesgos

El avance más relevante corresponde al tratamiento de **R-01**, uno de los riesgos críticos del proyecto. La arquitectura común y las pruebas de equivalencia reducen la exposición técnica identificada inicialmente, aunque será necesario mantener verificaciones durante la integración de nuevos componentes.

También se fortalecieron controles asociados con la reproducibilidad y la recuperación de información.

La implementación de mecanismos de adquisición automática contribuye a reducir algunas dependencias operativas, pero no elimina las restricciones de disponibilidad, calidad, cobertura o acceso a las fuentes externas.

Los riesgos científicos permanecen abiertos. La aprobación de pruebas automatizadas no sustituye la validación metodológica independiente.

No se modifican las puntuaciones originales de probabilidad e impacto sin una reevaluación documentada.

## 5. Comparativo plan vs. ejecución

La segunda semana presentó correspondencia entre el cronograma previsto y las actividades desarrolladas, con avances adicionales relacionados con los requerimientos identificados en la Semana 1.

### Comparación de planificación y ejecución

| Componente | Planificado | Ejecutado | Estado |
|---|---|---|---|
| Estudios nuevos | Verificar creación y ejecución de nuevos proyectos. | Inicio mediante motor común y selección de procedimientos. | Cumplido |
| Estudios existentes | Verificar recuperación y continuación. | Recuperación de estado, respaldos y fuentes; pruebas de continuación. | Cumplido |
| Motor común | Comprobar equivalencia entre ambos flujos. | Función canónica y pruebas de resultados equivalentes. | Cumplido |
| Hito H02 | Evidencia de funcionamiento de ambos flujos. | Registros automatizados y documentación de versiones. | Cumplido |
| Diagnóstico de información | Fortalecimiento derivado de la Semana 1. | Plantillas, contratos y diagnósticos verificables. | Avance adicional |
| Selección de servicios | Requerimiento priorizado en la Semana 1. | Selección modular y conservación de configuración. | Avance adicional |
| Ingesta automática | Requerimiento de fortalecimiento. | Doce conectores y pruebas de adquisición. | Avance adicional; validación ampliada pendiente |

### Seguimiento de recursos

Las actividades se desarrollaron principalmente mediante trabajo propio y utilización de herramientas tecnológicas para programación, documentación y verificación.

No se cuenta con un registro consolidado de horas ni con comprobantes de gastos específicos asociados a esta semana. En consecuencia, no se establece una desviación monetaria frente al presupuesto base.

La dedicación del responsable del proyecto deberá considerarse dentro de la valoración de recursos propios prevista en el presupuesto.

### Evidencias técnicas

Los principales soportes de la ejecución se encuentran en el paquete `SIT_VEA_motor_integrado(1).zip`:

| Archivo o directorio | Evidencia |
|---|---|
| `CAMBIOS.md` | Evolución de las versiones 1.1 a 1.4 y modificaciones arquitectónicas. |
| `sitvea/motor.py` | Implementación del núcleo común de procesamiento. |
| `sitvea/seleccion.py` | Selección y control de procedimientos. |
| `sitvea/adquisicion.py` | Mecanismos de adquisición de información. |
| `verificacion/RESULTADOS_VERSION_1_1.md` | Registro de 44 pruebas aprobadas. |
| `verificacion/RESULTADOS_VERSION_1_2.md` | Registro de 60 pruebas aprobadas. |
| `verificacion/RESULTADOS_VERSION_1_3.md` | Registro de 72 pruebas aprobadas. |
| `verificacion/RESULTADOS_VERSION_1_4.md` | Registro de 89 pruebas aprobadas y consultas reales de adquisición. |
| `documentacion/` | Guías, especificaciones y catálogo de fuentes. |

Los registros de pruebas fueron generados durante la semana y se conservan como evidencia técnica del avance. La presente página constituye su sistematización para el seguimiento académico.

### Balance semanal

Durante la Semana 2 se alcanzó un avance significativo en la integración arquitectónica de SIT-VEA, mediante la implementación y verificación de un núcleo común de procesamiento para estudios nuevos, continuados y restaurados.

Se incorporaron capacidades adicionales de selección modular, gestión de información, recuperación de respaldos, diagnóstico técnico y adquisición automática de fuentes externas.

La evolución hasta la versión 1.4.0 permitió alcanzar 89 pruebas automatizadas aprobadas, sin fallos registrados en la batería final.

**Cumplimiento semanal:** 100 % de las actividades A04, A05 y A06.

**Hito H02:** cumplido mediante evidencia de pruebas de ambos flujos.

**Desviación del cronograma:** sin retrasos identificados en las actividades previstas.

**Aspectos pendientes:** validación ampliada de los mecanismos de ingesta, revisión geoespacial de productos, pruebas integrales en Google Colab y fortalecimiento de las estructuras definitivas de información.

**Continuidad:** durante la Semana 3, del 9 al 15 de noviembre, se abordarán las actividades A07, A08 y A09, correspondientes a las pruebas de ingesta y calidad de datos, procesamiento geoespacial y revisión de productos y respaldos.

---

### Referencias internas del proyecto

- [[Ejecución — Semana 1](https://github.com/ryivbio0130-web/SIT-VEA/wiki/Ejecucion-Semana-1)](https://github.com/ryivbio0130-web/SIT-VEA/wiki/Ejecucion-Semana-1)
- [[Cronograma del Proyecto](https://github.com/ryivbio0130-web/SIT-VEA/wiki/Cronograma-del-Proyecto)](https://github.com/ryivbio0130-web/SIT-VEA/wiki/Cronograma-del-Proyecto)
- [[Alcance del Proyecto](https://github.com/ryivbio0130-web/SIT-VEA/wiki/Alcance-del-Proyecto)](https://github.com/ryivbio0130-web/SIT-VEA/wiki/Alcance-del-Proyecto)
- [[Matriz de Riesgos](https://github.com/ryivbio0130-web/SIT-VEA/wiki/Matriz-de-Riesgos)](https://github.com/ryivbio0130-web/SIT-VEA/wiki/Matriz-de-Riesgos)
- [[Arquitectura del Sistema](https://github.com/ryivbio0130-web/SIT-VEA/wiki/Arquitectura-del-Sistema)](https://github.com/ryivbio0130-web/SIT-VEA/wiki/Arquitectura-del-Sistema)
- [[Avances del Proyecto](https://github.com/ryivbio0130-web/SIT-VEA/wiki/Avances-del-Proyecto)](https://github.com/ryivbio0130-web/SIT-VEA/wiki/Avances-del-Proyecto)
