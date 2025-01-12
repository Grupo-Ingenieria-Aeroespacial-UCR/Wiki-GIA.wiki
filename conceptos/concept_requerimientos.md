## Requerimientos en Ingeniería

Los requerimientos en ingeniería son declaraciones que especifican lo que un sistema debe hacer y las restricciones bajo las cuales debe operar. Son fundamentales en el desarrollo de proyectos, ya que guían el diseño, implementación y verificación del sistema. Un requerimiento bien redactado es específico, medible, alcanzable, relevante y trazable.

### Redacción de Requerimientos

Al redactar requerimientos, es esencial seguir un enfoque sistemático y estructurado. El estándar [IEEE 1233-1996](https://ieeexplore.ieee.org/document/502838) proporciona una guía para desarrollar especificaciones de requerimientos del sistema. Algunos de los principios clave incluyen:

1. **Claridad y Precisión**: Los requerimientos deben ser claros y precisos, evitando ambigüedades. El lenguaje debe ser directo y comprensible para todos los participantes del proyecto.

2. **Consistencia**: Los requerimientos no deben contradecirse entre sí. Es importante mantener la consistencia en el uso de términos y definiciones a lo largo del documento.

3. **Completitud**: Deben cubrir todos los aspectos necesarios del sistema, incluyendo funcionalidad, rendimiento, interfaces y restricciones.

4. **Verificabilidad**: Cada requerimiento debe ser formulado de tal manera que pueda ser verificado a través de pruebas, inspecciones o análisis.

5. **Trazabilidad**: Es crucial que los requerimientos puedan ser rastreados a través del ciclo de vida del proyecto, desde su origen hasta su implementación y verificación.
---
### Diferencias entre Requerimientos de Misión, Stakeholders, Sistema y Subsistema

En el contexto de proyectos aeroespaciales, es fundamental entender las diferencias entre los varios tipos de requerimientos, ya que cada uno juega un papel crucial en el éxito del proyecto.

#### Requerimientos de Misión
Los requerimientos de misión describen los objetivos generales del proyecto aeroespacial. Incluyen el propósito del proyecto, metas a largo plazo, y el impacto esperado. Estos requerimientos establecen el marco general dentro del cual se desarrollará el sistema.

#### Requerimientos de Stakeholders
Los requerimientos de stakeholders se refieren a las expectativas y necesidades de todas las partes interesadas en el proyecto, como clientes, usuarios finales, reguladores y el equipo de desarrollo. Estos requerimientos aseguran que el sistema cumplirá con las expectativas y restricciones impuestas por quienes tienen un interés en el proyecto.

#### Requerimientos de Sistema
Los requerimientos de sistema especifican las funciones, desempeño y restricciones que debe cumplir el sistema completo. Están basados en los requerimientos de misión y stakeholders, y proporcionan una descripción detallada de cómo el sistema debe operar para cumplir con los objetivos del proyecto.

#### Requerimientos de Subsistema
Los requerimientos de subsistema son más detallados y se centran en componentes individuales dentro del sistema. Cada subsistema, como la propulsión, navegación o comunicación, tiene sus propios requerimientos específicos que deben alinearse con los requerimientos del sistema para asegurar la cohesión y funcionalidad del proyecto completo.

---

### Partes de un Requerimiento

Un requerimiento bien estructurado debe contener la siguiente información:

#### ID
Un identificador único para el requerimiento, que permita hacer referencia a él de manera clara y concisa.

#### Descripción
Una descripción clara y concisa del requerimiento, que especifique lo que se requiere y por qué.

#### Categoría
La categoría a la que pertenece el requerimiento, como por ejemplo "funcionalidad", "rendimiento", "seguridad", etc.

#### Prioridad
La prioridad del requerimiento, que puede ser "alta", "media" o "baja", dependiendo de su importancia en el proyecto.

#### Estado
El estado actual del requerimiento, que puede ser "pendiente", "en progreso", "completado" o "rechazado".

#### Rastreo
La trazabilidad del requerimiento, que permite rastrear el origen y la evolución del requerimiento a lo largo del proyecto.

#### Ejemplo de requerimiento:

| ID | Descripcion | Categoría | Prioridad | Estado | Rastreo |
| --- | --- | --- | --- | --- | --- |
| ESP-001 | La nave espacial debe tener una masa máxima de 1000 kg | Rendimiento | Alta | Pendiente | Sistema de propulsión |

---


### Ejemplos de redaccion de requerimientos

#### Requerimientos de Misión

| ID      | Descripcion                                                                        | Categoría  | Prioridad | Estado    | Rastreo                  |
|---------|------------------------------------------------------------------------------------|------------|-----------|-----------|--------------------------|
| MIS-001 | La misión debe alcanzar una órbita baja terrestre en un plazo de 6 meses           | Misión     | Alta      | Pendiente | Requerimientos de sistema |


#### Requerimientos de Stakeholders


| ID      | Descripcion                                                                                   | Categoría   | Prioridad | Estado    | Rastreo                  |
|---------|-----------------------------------------------------------------------------------------------|-------------|-----------|-----------|--------------------------|
| STK-001 | El proyecto debe ser completado antes de Q2 de 2027                                             | Plazo       | Alta      | Pendiente | Requerimientos de sistema |
| STK-002 | El presupuesto no debe exceder los $10,000                                                      | Presupuesto | Alta      | Pendiente | Requerimientos de sistema |

#### Requerimientos de Sistema

| ID      | Descripcion                                                                        | Categoría  | Prioridad | Estado    | Rastreo                  |
|---------|------------------------------------------------------------------------------------|------------|-----------|-----------|--------------------------|
| SYS-001 | El sistema debe ser capaz de transmitir telemetría a la estación de control en tierra | Comunicación | Alta      | Pendiente | Requerimientos de subsistema |



#### Requerimientos de Subsistema

| ID      | Descripcion                                                                        | Categoría  | Prioridad | Estado    | Rastreo                  |
|---------|------------------------------------------------------------------------------------|------------|-----------|-----------|--------------------------|
| SUB-001 | El subsistema de telecomunicaciones debe tener una potencia de transmisión de 6W   | Comunicación | Alta      | Pendiente | Requerimientos de sistema |
