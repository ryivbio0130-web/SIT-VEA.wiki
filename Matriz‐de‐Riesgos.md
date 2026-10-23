
# ⚠️ Matriz de Riesgos del Proyecto SIT-VEA

### Sistema de Inteligencia Territorial para la Valoración y Evaluación Ambiental

**Fase 2 · Planeación y gestión de riesgos**

---

## 1. Presentación

La gestión de riesgos de SIT-VEA tiene como propósito identificar, analizar y establecer respuestas frente a situaciones que puedan afectar el cumplimiento de los objetivos, el cronograma, el presupuesto, la calidad técnica y el rigor científico del proyecto.

SIT-VEA integra componentes de desarrollo de software, procesamiento geoespacial y metodologías de evaluación ambiental, valoración económica, pérdidas y daños, biodiversidad y vulnerabilidad climática.

Esta integración presenta desafíos particulares relacionados con la calidad de los datos, la consistencia de los métodos, la interoperabilidad, la reproducibilidad y la disponibilidad de recursos.

La presente matriz constituye una **evaluación preliminar de riesgos**, elaborada para orientar la planificación. Los niveles asignados deberán revisarse a partir de pruebas, auditorías y evidencia de ejecución.

---

## 2. Objetivo

Identificar, evaluar, priorizar y gestionar los riesgos que puedan afectar el desarrollo y consolidación de SIT-VEA, mediante medidas de prevención, mitigación, contingencia y seguimiento.

### Objetivos específicos

1. Reconocer riesgos técnicos, científicos, financieros, operativos y territoriales.
2. Estimar la probabilidad y el impacto de cada riesgo.
3. Establecer prioridades de atención.
4. Definir medidas preventivas y respuestas de contingencia.
5. Identificar responsables de seguimiento.
6. Documentar los riesgos materializados y las acciones implementadas.

---

## 3. Metodología de evaluación

Se adopta una metodología cualitativa y semicuantitativa basada en dos variables:

- **Probabilidad (P):** posibilidad estimada de ocurrencia del riesgo.
- **Impacto (I):** gravedad estimada de sus consecuencias para el proyecto.

Cada variable se valora en una escala de 1 a 5.

El nivel de riesgo se calcula mediante:

**Nivel de riesgo = Probabilidad × Impacto**

### 3.1 Escala de probabilidad

| Valor | Nivel | Descripción |
|---|---|---|
| 1 | Muy baja | Ocurrencia excepcional o poco esperada |
| 2 | Baja | Podría presentarse en circunstancias específicas |
| 3 | Media | Existe una posibilidad relevante de ocurrencia |
| 4 | Alta | Es probable que ocurra durante la ejecución |
| 5 | Muy alta | Se considera altamente probable |

### 3.2 Escala de impacto

| Valor | Nivel | Descripción |
|---|---|---|
| 1 | Insignificante | Afectación mínima, sin cambios importantes |
| 2 | Menor | Requiere ajustes limitados |
| 3 | Moderado | Afecta actividades, tiempos o calidad de algunos productos |
| 4 | Alto | Compromete entregables importantes |
| 5 | Crítico | Puede impedir objetivos esenciales o invalidar resultados |

### 3.3 Clasificación del riesgo

| Puntuación | Clasificación | Prioridad |
|---|---|---|
| 1–4 | 🟢 Bajo | Seguimiento rutinario |
| 5–9 | 🟡 Moderado | Medidas preventivas |
| 10–16 | 🟠 Alto | Gestión prioritaria |
| 17–25 | 🔴 Crítico | Atención inmediata y seguimiento reforzado |

Los rangos constituyen criterios internos de gestión y no una certificación de seguridad o calidad.

---

## 4. Matriz general de riesgos

| ID | Categoría | Riesgo identificado | P | I | P × I | Nivel |
|---|---|---|---:|---:|---:|---|
| R-01 | Técnico | Fallas en la integración del motor común de estudios | 4 | 5 | 20 | 🔴 Crítico |
| R-02 | Técnico | Errores en procesamiento geoespacial | 4 | 4 | 16 | 🟠 Alto |
| R-03 | Datos | Información territorial incompleta o inconsistente | 4 | 4 | 16 | 🟠 Alto |
| R-04 | Científico | Métodos implementados sin validación especializada suficiente | 4 | 5 | 20 | 🔴 Crítico |
| R-05 | Científico | Supuestos o parámetros económicos inadecuados | 3 | 5 | 15 | 🟠 Alto |
| R-06 | Científico | Interpretación incorrecta de pérdidas y daños | 3 | 5 | 15 | 🟠 Alto |
| R-07 | Datos | Sesgos o problemas de calidad en datos de biodiversidad y clima | 4 | 4 | 16 | 🟠 Alto |
| R-08 | Operativo | Retrasos por concentración de actividades en una persona | 4 | 4 | 16 | 🟠 Alto |
| R-09 | Cronograma | Incumplimiento de la fecha académica | 3 | 5 | 15 | 🟠 Alto |
| R-10 | Financiero | Falta de financiación para consolidación posterior | 4 | 4 | 16 | 🟠 Alto |
| R-11 | Tecnológico | Dependencia de herramientas o servicios externos | 3 | 3 | 9 | 🟡 Moderado |
| R-12 | Seguridad | Pérdida o corrupción de datos y estudios | 3 | 5 | 15 | 🟠 Alto |
| R-13 | Calidad | Resultados no reproducibles | 4 | 5 | 20 | 🔴 Crítico |
| R-14 | Usabilidad | Dificultades de uso e interpretación | 3 | 3 | 9 | 🟡 Moderado |
| R-15 | Territorial | Aplicación de métodos sin suficiente contextualización | 3 | 5 | 15 | 🟠 Alto |
| R-16 | Documentación | Evidencias técnicas y metodológicas insuficientes | 4 | 4 | 16 | 🟠 Alto |
| R-17 | Geoespacial | Problemas de rendimiento con grandes volúmenes de datos | 4 | 3 | 12 | 🟠 Alto |
| R-18 | Gestión | Cambios de alcance sin control | 4 | 4 | 16 | 🟠 Alto |
| R-19 | Información | Restricciones de licencia, uso o acceso a fuentes | 3 | 4 | 12 | 🟠 Alto |
| R-20 | Comunicación | Presentación de resultados preliminares como definitivos | 3 | 5 | 15 | 🟠 Alto |

> **Importante:** Las puntuaciones son valoraciones iniciales de planificación. No corresponden a frecuencias observadas ni a resultados de una auditoría de riesgos.

---

## 5. Mapa de calor de riesgos

La siguiente matriz representa la distribución de los riesgos según su probabilidad e impacto.

| Probabilidad ↓ / Impacto → | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| **5 — Muy alta** | 🟡 5 | 🟠 10 | 🟠 15 | 🔴 20 | 🔴 25 |
| **4 — Alta** | 🟢 4 | 🟡 8 | 🟠 12 | 🟠 16 | 🔴 20 |
| **3 — Media** | 🟢 3 | 🟡 6 | 🟡 9 | 🟠 12 | 🟠 15 |
| **2 — Baja** | 🟢 2 | 🟢 4 | 🟡 6 | 🟡 8 | 🟠 10 |
| **1 — Muy baja** | 🟢 1 | 🟢 2 | 🟢 3 | 🟢 4 | 🟡 5 |

**Lectura:** cada celda muestra el producto P × I y su clasificación. El mapa utiliza las categorías definidas en la sección 3.3.

### Distribución inicial

| Nivel | Número de riesgos |
|---|---:|
| 🔴 Crítico | 3 |
| 🟠 Alto | 15 |
| 🟡 Moderado | 2 |
| 🟢 Bajo | 0 |
| **Total** | **20** |

Esta distribución evidencia la necesidad de concentrar el seguimiento en la integración técnica, la validación científica, la reproducibilidad y la gestión del alcance.

---

## 6. Riesgos prioritarios

### R-01. Fallas en la integración del motor común

**Descripción:** Los flujos para iniciar y continuar estudios podrían ejecutar procedimientos diferentes, generar inconsistencias o dificultar el mantenimiento.

**Consecuencia:** Resultados divergentes, errores de recuperación y mayor complejidad técnica.

**Medidas preventivas:**

- Revisar la arquitectura del procesamiento.
- Centralizar los procedimientos científicos y geoespaciales.
- Ejecutar pruebas de ambos flujos.
- Comparar resultados con datos y parámetros equivalentes.

**Plan de contingencia:** Priorizar la estabilización de un flujo funcional y documentar explícitamente las limitaciones del otro, sin presentar equivalencia no demostrada.

### R-04. Métodos sin validación científica suficiente

**Descripción:** La implementación informática de una metodología puede no garantizar su correcta aplicación científica.

**Consecuencia:** Resultados técnicamente generados, pero metodológicamente cuestionables.

**Medidas preventivas:**

- Documentar referencias y fundamentos.
- Registrar parámetros y supuestos.
- Separar pruebas funcionales de validación científica.
- Planificar revisión especializada independiente.

**Plan de contingencia:** Identificar los resultados como preliminares y restringir las afirmaciones de validez hasta completar las revisiones correspondientes.

### R-13. Resultados no reproducibles

**Descripción:** La ejecución de un mismo estudio podría producir resultados diferentes sin una causa documentada.

**Consecuencia:** Pérdida de confiabilidad, dificultades de auditoría y limitaciones de uso científico.

**Medidas preventivas:**

- Registrar versiones de datos.
- Conservar parámetros y configuraciones.
- Documentar transformaciones.
- Incorporar pruebas de regresión.
- Comparar ejecuciones equivalentes.

**Plan de contingencia:** Aislar los procesos que generan diferencias, conservar evidencias y suspender afirmaciones de reproducibilidad hasta resolverlas.

---

## 7. Plan de respuesta y mitigación

| ID | Estrategia | Acción preventiva principal | Respuesta si ocurre |
|---|---|---|---|
| R-01 | Mitigar | Integrar motor común y probar flujos | Priorizar estabilización |
| R-02 | Mitigar | Validar geometrías y operaciones | Corregir y reprocesar |
| R-03 | Mitigar | Auditoría de calidad de datos | Documentar vacíos y limitar análisis |
| R-04 | Mitigar | Documentar métodos y solicitar revisión | Clasificar resultados como preliminares |
| R-05 | Mitigar | Revisar parámetros y supuestos VEA | Corregir estimaciones |
| R-06 | Mitigar | Revisar marco conceptual | Ajustar o retirar conclusiones |
| R-07 | Mitigar | Verificar fuentes e indicadores | Excluir registros inadecuados |
| R-08 | Mitigar | Priorizar tareas y entregables | Reprogramar actividades no críticas |
| R-09 | Mitigar | Seguimiento semanal de hitos | Reducir alcance no esencial |
| R-10 | Mitigar | Explorar financiación y alianzas | Ejecutar por fases |
| R-11 | Mitigar | Documentar dependencias y alternativas | Sustituir servicio cuando sea viable |
| R-12 | Mitigar | Respaldos y pruebas de restauración | Recuperar versión verificada |
| R-13 | Mitigar | Pruebas de reproducibilidad | Aislar y corregir procesos |
| R-14 | Mitigar | Pruebas de usuario | Simplificar flujos y mejorar documentación |
| R-15 | Mitigar | Verificar pertinencia territorial | Limitar interpretaciones |
| R-16 | Mitigar | Documentación continua | Recuperar evidencias disponibles |
| R-17 | Mitigar | Pruebas de rendimiento | Optimizar o segmentar procesamiento |
| R-18 | Evitar / mitigar | Control formal de cambios | Repriorizar alcance |
| R-19 | Mitigar | Revisar licencias y condiciones | Reemplazar o retirar fuentes |
| R-20 | Evitar | Advertencias y estado de validación | Rectificar comunicaciones |

---

## 8. Responsables del seguimiento

La responsabilidad general de la gestión de riesgos corresponde al responsable del proyecto.

Los especialistas externos podrán apoyar el análisis de riesgos específicos cuando se confirme su participación.

| Categoría | Responsable de seguimiento | Apoyo potencial |
|---|---|---|
| Técnicos y arquitectura | Responsable del proyecto | Auditor de software y SIG |
| Científicos | Responsable del proyecto | Especialistas por disciplina |
| Geoespaciales y datos | Responsable del proyecto | Especialista SIG |
| Cronograma y alcance | Responsable del proyecto | Tutor académico |
| Financieros | Responsable del proyecto | Aliados o financiadores potenciales |
| Territoriales | Responsable del proyecto | Actores territoriales pertinentes |
| Documentación | Responsable del proyecto | Revisión académica |

La inclusión de apoyos potenciales no constituye asignación contractual de responsabilidades.

---

## 9. Indicadores de seguimiento

| Indicador | Forma de medición | Utilidad |
|---|---|---|
| Riesgos identificados | Conteo de riesgos registrados | Cobertura del análisis |
| Riesgos críticos abiertos | Conteo de riesgos críticos no controlados | Priorización |
| Acciones preventivas ejecutadas | Acciones realizadas / acciones previstas | Seguimiento de mitigación |
| Incidencias materializadas | Conteo y descripción | Evaluación de ocurrencia |
| Riesgos reevaluados | Riesgos revisados / riesgos identificados | Actualización |
| Pruebas satisfactorias | Pruebas superadas / pruebas ejecutadas | Evidencia de control técnico |
| Hallazgos metodológicos pendientes | Conteo por componente | Seguimiento científico |

Los indicadores se calcularán cuando existan registros reales de ejecución.

---

## 10. Periodicidad de revisión

### Etapa académica

**26 de octubre al 19 de diciembre de 2026**

Se propone una revisión semanal de:

- Riesgos críticos.
- Incidencias técnicas.
- Cumplimiento de hitos.
- Cambios de alcance.
- Necesidades de contingencia.

### Consolidación posterior

**20 de diciembre de 2026 al 30 de abril de 2027**

Se propone una revisión mensual, complementada con evaluaciones específicas después de auditorías, pruebas y revisiones científicas.

Los riesgos críticos deberán reevaluarse cuando se produzcan cambios relevantes, sin esperar necesariamente al siguiente corte programado.

---

## 11. Registro de materialización de riesgos

Cuando un riesgo ocurra, deberá documentarse como una incidencia o problema efectivo.

| Fecha | ID de riesgo | Evento ocurrido | Consecuencia | Acción implementada | Estado |
|---|---|---|---|---|---|
| Pendiente | Pendiente | Sin eventos registrados en esta matriz inicial | — | — | Por actualizar |

**Diferencia importante:**

- **Riesgo:** evento incierto que podría ocurrir.
- **Incidencia:** problema que ya se ha presentado y requiere gestión.

No se debe registrar como materializado un riesgo únicamente porque tenga una probabilidad alta.

---

## 12. Riesgos residuales

Después de implementar medidas de mitigación, cada riesgo deberá ser reevaluado para determinar su nivel residual.

### Registro sugerido

| ID | Nivel inicial | Medida implementada | Nueva P | Nuevo I | Nivel residual |
|---|---|---|---|---|---|
| R-01 | Crítico | Pendiente | — | — | Por evaluar |
| R-04 | Crítico | Pendiente | — | — | Por evaluar |
| R-13 | Crítico | Pendiente | — | — | Por evaluar |

El riesgo residual no puede considerarse reducido sin evidencia de que las medidas de control fueron implementadas y resultaron efectivas.

---

## 13. Criterios de escalamiento

Un riesgo deberá recibir atención prioritaria cuando:

1. Amenace la entrega académica del 19 de diciembre de 2026.
2. Comprometa la integridad de datos o resultados.
3. Pueda generar conclusiones científicas incorrectas.
4. Afecte significativamente el motor común de procesamiento.
5. Requiera cambios importantes en alcance o presupuesto.
6. Impida la recuperación de estudios.
7. Ponga en riesgo la reproducibilidad.
8. Genere restricciones legales o de uso de información.

Cuando no sea posible resolverlo dentro del calendario académico, deberá registrarse como limitación o pendiente de consolidación.

---

## 14. Relación con los documentos de gestión

La matriz de riesgos se articula con:

| Documento | Relación |
|---|---|
| Acta de Constitución | Identificación inicial de riesgos |
| Análisis de Interesados | Riesgos de participación y expectativas |
| Visión del Proyecto | Riesgos que afectan objetivos estratégicos |
| Alcance y EDT | Riesgos asociados a entregables |
| Cronograma | Riesgos de retrasos y dependencias |
| Presupuesto | Riesgos financieros y contingencias |
| Arquitectura | Riesgos técnicos y de integración |
| Metodologías Científicas | Riesgos de validez y consistencia |
| Validación Territorial | Riesgos de datos y pertinencia |
| Avances del Proyecto | Seguimiento de riesgos e incidencias |

---

## 15. Control de cambios

| Fecha | Cambio | Justificación | Estado |
|---|---|---|---|
| 23/10/2026 | Elaboración de matriz preliminar de 20 riesgos | Establecer criterios de identificación, evaluación y respuesta | Planificado |

La matriz deberá actualizarse a partir de la ejecución efectiva de las actividades y la evidencia disponible.

---

## 16. Conclusiones

El análisis preliminar identifica riesgos relevantes para el desarrollo y consolidación de SIT-VEA, especialmente en tres ámbitos:

1. **Integración técnica:** necesidad de garantizar un motor común para los diferentes flujos de estudio.
2. **Rigor científico:** importancia de distinguir entre implementación funcional y validación metodológica.
3. **Reproducibilidad:** necesidad de registrar datos, parámetros y procedimientos para permitir la verificación de resultados.

También se identifican riesgos relacionados con el cronograma, el presupuesto, la calidad de la información, la documentación y la pertinencia territorial.

La gestión de riesgos deberá mantenerse activa durante todo el proyecto, priorizando las medidas que protejan la integridad de los resultados y el cumplimiento de los entregables académicos.

**La matriz es un instrumento dinámico y deberá ajustarse conforme se disponga de nuevas evidencias.**

---

## 🔗 Navegación

🏠 [Inicio](Home) · 📋 [Acta](Acta-de-Constitucion) · 👥 [Interesados](Analisis-de-Interesados) · 🎯 [Visión](Vision-del-Proyecto) · 🧩 [Alcance y EDT](Alcance-del-Proyecto) · 📅 [Cronograma](Cronograma-del-Proyecto) · 💰 [Presupuesto](Presupuesto-del-Proyecto) · 🏗️ [Arquitectura](Arquitectura-del-Sistema)

---

*SIT-VEA — Documentación académica y técnica del proyecto.*
