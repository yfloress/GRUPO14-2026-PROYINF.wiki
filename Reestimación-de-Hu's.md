Para la reestimación de las historias de usuario se mantuvo la escala de Story Points basada en la sucesión de Fibonacci (1, 2, 3, 5, 8, 13), ya que continúa representando de forma adecuada el carácter creciente de la complejidad de las HUs. Sin embargo, a partir de la experiencia obtenida durante el desarrollo de los Hitos 3, 4 y 5, se ajustó la interpretación de cada nivel de la escala, permitiendo realizar una estimación más precisa del esfuerzo real requerido por cada funcionalidad.

La asignación de Story Points continúa considerando los siguientes cuatro factores:
Complejidad: corresponde al nivel de dificultad técnica asociado a la implementación de la funcionalidad.
Esfuerzo: se refiere a la cantidad de trabajo necesario para completar la historia de usuario.
Riesgo: considera la probabilidad de que surjan problemas durante la implementación, tales como fallos técnicos o impactos en otras funcionalidades.
Incertidumbre: representa el grado de desconocimiento respecto a la solución a implementar o a los posibles inconvenientes durante el desarrollo.

Sobre el sistema de puntos, se consideraron los siguientes rangos según la dificultad de la tarea:
1–2 Story Points: historias de baja complejidad, con esfuerzo reducido, pocos componentes involucrados y una implementación claramente definida.
3–5 Story Points: historias de complejidad media, que requieren validaciones, integración entre componentes o lógica de negocio sencilla.
8 Story Points: historias de alta complejidad, que involucran múltiples componentes, reglas de negocio relevantes o una mayor incertidumbre durante su implementación.
13 Story Points o más: historias de muy alta complejidad, con riesgos significativos, procesamiento complejo de información o necesidad de investigación y desarrollo no trivial.

HU 12 – Recomendación de préstamo (2 SP): La estimación se considera correcta. Durante su implementación se comprobó que la funcionalidad requería una lógica de negocio relevante pero a la vez bastante simple para determinar la mejor recomendación de préstamo, integrando distintos criterios y validaciones, lo que justificó mantener su estimación original.

HU 13 – Ingreso de datos manual (2 SP): La estimación fue ajustada respecto al Hito 2. Si bien inicialmente se consideró una funcionalidad centrada en formularios y validaciones, durante el desarrollo se incorporaron nuevos campos, como la renta mensual y la antigüedad laboral, además de un mecanismo de expiración automática de los datos por motivos de seguridad. Estos cambios tuvieron una estimación bastante acertada inicialmente con respecto a el esfuerzo y la complejidad de implementación, por lo que la estimación pasó de 3 a 2 Story Points.

HU 14 – Verificación automática de archivos (13 SP): La estimación se mantiene. Continúa siendo la historia de usuario de mayor complejidad debido a que involucra la validación y extracción automática de información desde documentos. Considerando que estos datos serían utilizados para apoyar decisiones relacionadas con préstamos, una implementación con errores podría generar consecuencias importantes para la institución bancaria, aumentando tanto el riesgo como el esfuerzo técnico asociado.

HU 15 – Recomendación del mayor préstamo posible (3 SP): La estimación se disminuye ligeramente. Esta historia no fue implementada debido a que se priorizó el desarrollo de funcionalidades consideradas más relevantes para el proyecto. No obstante, se considera que su complejidad sigue correspondiendo a una historia de nivel medio-bajo, ya que la lógica se centra en calcular la capacidad máxima de endeudamiento del cliente utilizando información ya disponible en el sistema, también tiene una implementación similar y hasta más simple que la HU 12.

HU 16 – Visualización de fecha de caducidad (2 SP): La estimación se mantiene. Continúa considerándose una historia de baja complejidad, ya que consiste principalmente en calcular y mostrar la fecha de expiración de la información almacenada, sin requerir lógica de negocio compleja ni presentar riesgos técnicos relevantes, además la fecha de caducidad fue utilizada en el proyecto, solo faltó que fuera revelada al usuario.

