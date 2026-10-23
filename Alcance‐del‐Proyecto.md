
# 🧩 Alcance del Proyecto y Estructura de Desglose del Trabajo (EDT)

### SIT-VEA — Sistema de Inteligencia Territorial para la Valoración y Evaluación Ambiental

**Fase 2 · Planeación del proyecto**

---

## 1. Presentación

El alcance de SIT-VEA define los resultados, funcionalidades, actividades y límites previstos para el desarrollo de un prototipo de inteligencia territorial orientado a la evaluación y valoración ambiental.

El proyecto integra componentes de procesamiento geoespacial, evaluación de impactos ambientales, valoración económica ambiental, análisis de pérdidas y daños, biodiversidad y vulnerabilidad climática.

Dada su complejidad técnica y científica, la ejecución se organiza en dos etapas:

1. **Etapa académica:** del 26 de octubre al 19 de diciembre de 2026.
2. **Consolidación posterior proyectada:** del 20 de diciembre de 2026 al 30 de abril de 2027.

La primera etapa se concentra en demostrar, documentar y evaluar las funcionalidades prioritarias del prototipo. La segunda contempla actividades adicionales de fortalecimiento técnico y validación científica, sujetas a disponibilidad de recursos.

---

## 2. Objetivo del alcance

Definir y organizar los trabajos necesarios para desarrollar, integrar, probar y documentar un prototipo de SIT-VEA, estableciendo los entregables, requisitos, restricciones, exclusiones y criterios de aceptación correspondientes a la etapa académica y a la consolidación posterior.

---

## 3. Descripción del producto

SIT-VEA se concibe como una herramienta informática de inteligencia territorial que permita organizar información ambiental y ejecutar procesos de análisis geoespacial y científico mediante una arquitectura integrada.

El sistema busca articular:

- Gestión de estudios territoriales.
- Ingesta y procesamiento de información.
- Evaluación de impacto ambiental (EIA).
- Valoración económica ambiental (VEA).
- Análisis de pérdidas y daños.
- Información sobre biodiversidad y ecosistemas.
- Análisis de vulnerabilidad climática.
- Producción de cartografía, matrices e informes.
- Auditoría y trazabilidad de los procedimientos.

### Principio arquitectónico central

**Iniciar un estudio nuevo y continuar uno existente deben utilizar el mismo motor científico y geoespacial.**

Las diferencias entre ambas modalidades deben limitarse a la creación o recuperación del estado del estudio, sin generar metodologías de análisis independientes.

---

## 4. Alcance funcional previsto

| Código | Componente | Funcionalidad prevista |
|---|---|---|
| RF-01 | Gestión de estudios | Crear un estudio territorial nuevo |
| RF-02 | Gestión de estudios | Recuperar y continuar un estudio existente |
| RF-03 | Arquitectura | Utilizar un motor común de procesamiento |
| RF-04 | Ingesta de información | Incorporar datos mediante modalidades manual, automática o mixta |
| RF-05 | Calidad de datos | Identificar registros inválidos, vacíos e inconsistencias |
| RF-06 | Procesamiento geoespacial | Ejecutar operaciones espaciales y producir capas geográficas |
| RF-07 | Evaluación de impacto ambiental | Integrar procedimientos de identificación y análisis de impactos |
| RF-08 | Valoración económica ambiental | Incorporar servicios ecosistémicos, métodos y parámetros económicos |
| RF-09 | Pérdidas y daños | Apoyar la caracterización y análisis de afectaciones |
| RF-10 | Biodiversidad | Integrar información de especies, registros y ecosistemas |
| RF-11 | Vulnerabilidad climática | Incorporar indicadores de amenazas, exposición y vulnerabilidad |
| RF-12 | Trazabilidad | Registrar fuentes, parámetros, transformaciones y resultados |
| RF-13 | Diagnóstico de información | Identificar insuficiencias y generar orientaciones o plantillas |
| RF-14 | Productos geoespaciales | Generar archivos GeoPackage y cartografía |
| RF-15 | Visualización | Presentar información en un visor territorial interactivo |
| RF-16 | Informes | Generar reportes con resultados y elementos cartográficos |
| RF-17 | Recuperación | Conservar respaldos y permitir continuar el trabajo |
| RF-18 | Pruebas | Registrar resultados, errores y evidencias de verificación |

> **Nota:** La tabla define requisitos previstos. Su inclusión no significa que cada funcionalidad esté completamente implementada o científicamente validada.

---

## 5. Requisitos no funcionales

| Código | Requisito | Descripción |
|---|---|---|
| RNF-01 | Reproducibilidad | Posibilidad de repetir análisis con los mismos datos y parámetros |
| RNF-02 | Trazabilidad | Registro de fuentes, procesos, versiones y decisiones |
| RNF-03 | Integridad | Protección de datos y resultados frente a pérdidas o alteraciones |
| RNF-04 | Escalabilidad | Capacidad de adaptación a diferentes territorios |
| RNF-05 | Mantenibilidad | Organización modular y documentación del código |
| RNF-06 | Interoperabilidad | Uso de formatos geoespaciales y estructuras documentadas |
| RNF-07 | Rendimiento | Procesamiento razonable de conjuntos de datos territoriales |
| RNF-08 | Usabilidad | Flujos comprensibles para los usuarios previstos |
| RNF-09 | Transparencia científica | Identificación de supuestos, incertidumbres y limitaciones |
| RNF-10 | Recuperabilidad | Posibilidad de respaldar y restaurar estudios |
| RNF-11 | Calidad cartográfica | Mapas con referencias, leyendas y metadatos pertinentes |
| RNF-12 | Verificabilidad | Evidencias que permitan comprobar el comportamiento del sistema |

---

## 6. Alcance de la etapa académica

**Periodo: 26 de octubre al 19 de diciembre de 2026.**

La etapa académica comprende actividades de revisión, integración, pruebas y documentación del prototipo.

### 6.1 Actividades incluidas

- Revisar el estado de desarrollo del sistema.
- Identificar requisitos funcionales y no funcionales prioritarios.
- Revisar la arquitectura y las dependencias técnicas.
- Verificar los flujos de creación y recuperación de estudios.
- Probar el procesamiento geoespacial y los controles de calidad.
- Examinar la integración de los módulos científicos.
- Ejecutar pruebas demostrativas con información territorial de Casanare.
- Registrar errores, limitaciones y funcionalidades pendientes.
- Documentar resultados técnicos y metodológicos.
- Preparar la presentación e informe académico.
- Formular un plan de continuidad.

### 6.2 Entregables académicos

| Código | Entregable | Evidencia esperada |
|---|---|---|
| EA-01 | Diagnóstico del prototipo | Informe de estado y requisitos |
| EA-02 | Arquitectura documentada | Descripción de componentes y flujos |
| EA-03 | Gestión de estudios revisada | Evidencias de creación y recuperación |
| EA-04 | Procesamiento geoespacial probado | Registros de pruebas y productos |
| EA-05 | Estado de módulos científicos | Matriz de integración y limitaciones |
| EA-06 | Caso demostrativo de Casanare | Archivos, mapas y resultados disponibles |
| EA-07 | Registro de calidad | Errores, vacíos y observaciones |
| EA-08 | Documentación del proyecto | Wiki y documentos técnicos |
| EA-09 | Informe académico | Resultados, cumplimiento y pendientes |
| EA-10 | Plan de continuidad | Actividades y necesidades posteriores |

---

## 7. Consolidación técnica y científica posterior

**Periodo proyectado: 20 de diciembre de 2026 al 30 de abril de 2027.**

Esta etapa contempla actividades adicionales para fortalecer el sistema y revisar su consistencia científica.

### Actividades proyectadas

| Área | Trabajo previsto |
|---|---|
| Arquitectura | Optimización, mantenimiento y consolidación del motor común |
| EIA | Revisión especializada de metodologías de evaluación de impactos |
| VEA | Revisión de clasificación de servicios ecosistémicos y métodos de valoración |
| Pérdidas y daños | Revisión conceptual, metodológica y de tratamiento de incertidumbre |
| Biodiversidad | Verificación de datos, indicadores y procedimientos |
| Vulnerabilidad climática | Revisión de variables, indicadores y métodos |
| Procesamiento geoespacial | Pruebas de rendimiento, calidad y reproducibilidad |
| Territorios adicionales | Evaluación de adaptabilidad del sistema |
| Documentación | Consolidación de manuales y evidencias |

Estas actividades no se consideran completadas por el solo hecho de estar incluidas en el plan.

---

## 8. Exclusiones del alcance

SIT-VEA no contempla, dentro de su entrega académica:

1. Sustituir estudios ambientales oficiales.
2. Reemplazar procedimientos de licenciamiento ambiental.
3. Certificar científicamente todos los módulos.
4. Garantizar resultados válidos para cualquier territorio sin evaluación de datos.
5. Ejecutar campañas extensivas de trabajo de campo.
6. Implementar una operación institucional permanente.
7. Asegurar la contratación de especialistas independientes.
8. Garantizar financiación para la etapa posterior.
9. Sustituir la interpretación de profesionales especializados.
10. Presentar resultados preliminares como conclusiones científicas definitivas.

---

## 9. Estructura de Desglose del Trabajo (EDT)

La EDT organiza el trabajo en paquetes orientados a entregables verificables.

### Nivel 1 — Proyecto SIT-VEA

| Código EDT | Paquete de trabajo | Resultado principal |
|---|---|---|
| 1.0 | Gestión del proyecto | Planificación, seguimiento y cierre |
| 2.0 | Diagnóstico y arquitectura | Requisitos y arquitectura documentados |
| 3.0 | Gestión y procesamiento de estudios | Flujos integrados y probados |
| 4.0 | Integración científica | Estado funcional y metodológico documentado |
| 5.0 | Validación territorial | Evidencia demostrativa de Casanare |
| 6.0 | Calidad y estabilización | Pruebas, incidencias y correcciones |
| 7.0 | Documentación y entrega académica | Wiki, informe y presentación |
| 8.0 | Consolidación posterior | Fortalecimiento y validación proyectados |

### Nivel 2 — Desglose detallado

| Código EDT | Paquete o actividad | Entregable asociado |
|---|---|---|
| **1.0** | **Gestión del proyecto** | **Documentación de gestión** |
| 1.1 | Acta de Constitución | Acta |
| 1.2 | Identificación de interesados | Matriz de interesados |
| 1.3 | Visión del proyecto | Documento de visión |
| 1.4 | Planificación de alcance, tiempo y costos | Línea base de planificación |
| 1.5 | Identificación y seguimiento de riesgos | Matriz de riesgos |
| **2.0** | **Diagnóstico y arquitectura** | **Diagnóstico técnico** |
| 2.1 | Revisión del prototipo existente | Informe de estado |
| 2.2 | Revisión de requisitos | Matriz de requisitos |
| 2.3 | Análisis de arquitectura | Descripción técnica |
| 2.4 | Identificación de dependencias | Registro de componentes |
| **3.0** | **Gestión y procesamiento de estudios** | **Flujos técnicos revisados** |
| 3.1 | Creación de estudios | Pruebas del flujo nuevo |
| 3.2 | Recuperación de estudios | Pruebas del flujo existente |
| 3.3 | Integración del motor común | Evidencias de procesamiento |
| 3.4 | Ingesta y validación de datos | Registros de calidad |
| 3.5 | Procesamiento geoespacial | Capas y archivos de prueba |
| 3.6 | Exportación y recuperación | Productos y respaldos |
| **4.0** | **Integración científica** | **Matriz de estado metodológico** |
| 4.1 | Evaluación de Impacto Ambiental | Registro de integración EIA |
| 4.2 | Valoración Económica Ambiental | Registro de integración VEA |
| 4.3 | Pérdidas y daños | Registro de integración |
| 4.4 | Biodiversidad | Registro de integración |
| 4.5 | Vulnerabilidad climática | Registro de integración |
| 4.6 | Trazabilidad y auditoría | Registro de fuentes y procesos |
| **5.0** | **Validación territorial** | **Caso demostrativo** |
| 5.1 | Preparación de datos de Casanare | Inventario de información |
| 5.2 | Control de calidad territorial | Registro de calidad |
| 5.3 | Ejecución de pruebas | Evidencias de ejecución |
| 5.4 | Revisión de productos | Mapas, matrices e informes disponibles |
| 5.5 | Registro de limitaciones | Informe de observaciones |
| **6.0** | **Calidad y estabilización** | **Informe de pruebas** |
| 6.1 | Pruebas funcionales | Registro de resultados |
| 6.2 | Pruebas de recuperación | Evidencias de restauración |
| 6.3 | Pruebas de reproducibilidad | Comparación de ejecuciones |
| 6.4 | Corrección de incidencias prioritarias | Registro de correcciones |
| **7.0** | **Documentación y entrega** | **Cierre académico** |
| 7.1 | Actualización de Wiki | Documentación publicada |
| 7.2 | Documentación técnica | Descripción de arquitectura y procesos |
| 7.3 | Informe académico | Informe de resultados |
| 7.4 | Preparación de demostración | Evidencia demostrativa |
| 7.5 | Plan de continuidad | Documento de actividades posteriores |
| **8.0** | **Consolidación posterior** | **Resultados sujetos a ejecución futura** |
| 8.1 | Optimización del motor | Mejoras técnicas |
| 8.2 | Revisión especializada de EIA y VEA | Informes metodológicos |
| 8.3 | Revisión de pérdidas y daños | Informe especializado |
| 8.4 | Revisión de biodiversidad y clima | Informes especializados |
| 8.5 | Pruebas territoriales adicionales | Evidencias comparativas |
| 8.6 | Auditoría integrada | Informe de hallazgos y recomendaciones |

---

## 10. Representación jerárquica de la EDT

```text
SIT-VEA
│
├── 1.0 Gestión del proyecto
│   ├── 1.1 Acta de Constitución
│   ├── 1.2 Interesados
│   ├── 1.3 Visión
│   ├── 1.4 Planificación
│   └── 1.5 Riesgos
│
├── 2.0 Diagnóstico y arquitectura
│   ├── 2.1 Revisión del prototipo
│   ├── 2.2 Requisitos
│   ├── 2.3 Arquitectura
│   └── 2.4 Dependencias
│
├── 3.0 Gestión y procesamiento
│   ├── 3.1 Estudios nuevos
│   ├── 3.2 Estudios existentes
│   ├── 3.3 Motor común
│   ├── 3.4 Ingesta y calidad
│   ├── 3.5 Procesamiento geoespacial
│   └── 3.6 Exportación y recuperación
│
├── 4.0 Integración científica
│   ├── 4.1 EIA
│   ├── 4.2 VEA
│   ├── 4.3 Pérdidas y daños
│   ├── 4.4 Biodiversidad
│   ├── 4.5 Vulnerabilidad climática
│   └── 4.6 Trazabilidad
│
├── 5.0 Validación territorial
│   ├── 5.1 Datos Casanare
│   ├── 5.2 Calidad territorial
│   ├── 5.3 Pruebas
│   ├── 5.4 Productos
│   └── 5.5 Limitaciones
│
├── 6.0 Calidad y estabilización
│   ├── 6.1 Pruebas funcionales
│   ├── 6.2 Recuperación
│   ├── 6.3 Reproducibilidad
│   └── 6.4 Correcciones
│
├── 7.0 Documentación y entrega
│   ├── 7.1 Wiki
│   ├── 7.2 Documentación técnica
│   ├── 7.3 Informe académico
│   ├── 7.4 Demostración
│   └── 7.5 Continuidad
│
└── 8.0 Consolidación posterior
    ├── 8.1 Optimización
    ├── 8.2 Revisión EIA y VEA
    ├── 8.3 Pérdidas y daños
    ├── 8.4 Biodiversidad y clima
    ├── 8.5 Otros territorios
    └── 8.6 Auditoría integrada
```

---

## 11. Diccionario de la EDT

El diccionario de la EDT permite definir el contenido, los productos y los criterios de aceptación de los principales paquetes de trabajo.

| Paquete | Descripción | Producto verificable | Criterio de aceptación |
|---|---|---|---|
| 1.0 Gestión | Organizar y dar seguimiento al proyecto | Documentos de gestión | Información coherente y actualizada |
| 2.0 Diagnóstico | Revisar requisitos y arquitectura | Informe técnico | Hallazgos y prioridades documentados |
| 3.0 Procesamiento | Revisar los flujos del sistema | Evidencias de pruebas | Resultados y limitaciones registrados |
| 4.0 Integración científica | Evaluar la integración de módulos | Matriz de estado | Funcionalidades y pendientes identificados |
| 5.0 Validación territorial | Ejecutar pruebas en Casanare | Productos y registros | Evidencia disponible y verificable |
| 6.0 Calidad | Probar estabilidad y recuperación | Informe de pruebas | Incidencias y resultados documentados |
| 7.0 Entrega académica | Presentar el trabajo desarrollado | Wiki, informe y demostración | Cumplimiento de requisitos académicos |
| 8.0 Consolidación posterior | Fortalecer y validar el sistema | Informes y mejoras futuras | Según criterios que se acuerden para cada actividad |

---

## 12. Hitos del proyecto

| Hito | Fecha planificada | Resultado esperado |
|---|---|---|
| Inicio de la etapa académica | 26/10/2026 | Plan de trabajo definido |
| Diagnóstico y arquitectura | 01/11/2026 | Requisitos y prioridades |
| Revisión del motor común | 08/11/2026 | Flujos de estudio evaluados |
| Pruebas geoespaciales | 15/11/2026 | Evidencias de procesamiento |
| Revisión de módulos científicos | 22/11/2026 | Matriz de integración |
| Pruebas territoriales | 29/11/2026 | Caso Casanare documentado |
| Estabilización | 06/12/2026 | Incidencias prioritarias revisadas |
| Documentación | 13/12/2026 | Informe y Wiki actualizados |
| Entrega académica | 19/12/2026 | Presentación y cierre |
| Consolidación posterior | 30/04/2027 | Meta proyectada de fortalecimiento |

---

## 13. Criterios de aceptación del alcance académico

La entrega académica deberá permitir verificar:

1. **Identificación del prototipo:** versión o estado del sistema presentado.
2. **Arquitectura:** documentación de componentes y dependencias.
3. **Gestión de estudios:** evidencia de pruebas de creación y recuperación.
4. **Procesamiento:** resultados geoespaciales comprobables.
5. **Integración científica:** estado de los módulos y limitaciones registradas.
6. **Caso territorial:** evidencia demostrativa de Casanare.
7. **Calidad:** registro de pruebas, errores y correcciones.
8. **Documentación:** disponibilidad de Wiki e informe académico.
9. **Transparencia:** diferenciación entre funcionalidades operativas, parciales y pendientes.
10. **Continuidad:** plan de trabajo para la consolidación posterior.

**La aceptación académica no implica certificación científica ni autorización para usos regulatorios.**

---

## 14. Control de cambios del alcance

Los cambios deberán registrarse cuando afecten:

- Los requisitos funcionales o no funcionales.
- Los entregables.
- El calendario académico.
- El presupuesto.
- La integración de módulos.
- Los criterios de aceptación.
- Las necesidades de validación.

### Registro de cambios

| Fecha | Cambio | Justificación | Estado |
|---|---|---|---|
| 23/10/2026 | Definición del alcance académico y posterior | Separar entrega de diciembre y consolidación científica | Planificado |

---

## 15. Relación con los demás documentos

El alcance y la EDT constituyen la base para desarrollar:

- El cronograma detallado.
- La estimación presupuestal.
- La matriz de riesgos.
- El seguimiento de avances.
- La verificación de entregables.
- El informe académico de cierre.

La planificación deberá conservar coherencia entre estos documentos.

---

## 🔗 Navegación

🏠 [Inicio](Home) · 📋 [Acta de Constitución](Acta-de-Constitucion) · 👥 [Interesados](Analisis-de-Interesados) · 🎯 [Visión](Vision-del-Proyecto) · 📅 [Cronograma](Cronograma-del-Proyecto) · 💰 [Presupuesto](Presupuesto-del-Proyecto) · ⚠️ [Riesgos](Matriz-de-Riesgos)

---

*SIT-VEA — Documentación académica y técnica del proyecto.*
