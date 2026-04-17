Para la estimación de las historias de usuario se adoptó una escala de Story Points basada en la sucesión de Fibonacci (1, 2, 3, 5, 8, 13), ya que con este sistema se puede representar de manera adecuada el carácter creciente de la complejidad de las Hu´s. La asignación se basará en 4 factores:

Complejidad: corresponde al nivel de dificultad técnica asociado a la implementación de la funcionalidad.
Esfuerzo: se refiere a la cantidad de trabajo necesario para completar la historia de usuario.
Riesgo: considera la probabilidad de que surjan problemas durante la implementación, tales como fallos técnicos.
Incertidumbre: representa el grado de desconocimiento respecto a la solución a implementar.

Sobre el sistema de puntos, se consideraron los siguientes rangos según la dificultad de la tarea:

1–2 Story Points: historias de baja complejidad, con esfuerzo reducido, sin riesgos relevantes y con alta claridad en su implementación.

3–5 Story Points: historias de complejidad media, que requieren validaciones o lógica adicional.

8 Story Points: historias de alta complejidad, que involucran múltiples componentes o presentan problemas desconocidos para el equipo.

13 Story Points o más: historias de muy alta complejidad, con riesgos significativos y/o necesidad de investigación o desarrollo no trivial para el equipo.


HU 12 – Recomendación de préstamo (8 SP):
Implica una mayor complejidad debido a la lógica necesaria para determinar un préstamo óptimo, además de un grado relevante de incertidumbre en la definición de los criterios de decisión, además de definir la fórmula con los criterios.

HU 13 – Ingreso de datos manual (3 SP):
Corresponde a una funcionalidad de complejidad baja a media, centrada en formularios y validaciones, con bajo riesgo técnico.

HU 14 – Verificación automática de archivos (13 SP):
Presenta la mayor complejidad, ya que involucra validación de documentos y extracción automática de información, lo que implica un alto esfuerzo, riesgo técnico y posibles desafíos en la implementación, además que errores en la implementación podría llevar a grandes perdidas para la institución bancaria.

HU 15 – Recomendación del mayor préstamo posible (5 SP):
Presenta una complejidad media, ya que la lógica se centra en calcular la capacidad máxima de endeudamiento del cliente en base a sus datos. A diferencia de la recomendación óptima, esta funcionalidad reduce la incertidumbre al enfocarse en un criterio máximo, eliminando la complejidad de la definición de fórmulas

HU 16 – Visualización de fecha de caducidad (2 SP):
Presenta baja complejidad y esfuerzo, ya que consiste principalmente en el cálculo y despliegue de información, sin riesgos ni incertidumbre significativa.