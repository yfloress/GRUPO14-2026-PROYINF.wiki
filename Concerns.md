
1- Estabilidad ante cantidad extrema de demandas:
El sistema debe procesar los datos ingresados manualmente para generar una "oferta personalizada" ofreciendo el monto optimo el plazo recomendado y la probabilidad de aprobación (antes de evaluar la solicitud).
Si mucha gente accede a esto en simultaneo el sistema podría sufrir de retrasos e inestabilidad (esto podría ocurrir en ocasiones concretas donde la gente gasta un tanto más, por ejemplo: fiestas patrias, navidad, año nuevo, etc). 
Una posible mejora seria agregar una cola tipo concierto para evitar la inestabilidad en estos casos extremos.

Trade off: Se cambiaria velocidad por disponibilidad/estabilidad del sistema, perdiendo para estos casos específicos la inmediates a cambio de evitar un posible colapso.


2- Seguridad de datos personales:
El sistema captura datos personales, ingresos mensuales y digitaliza documentos confidenciales (Cédula de Identidad, liquidaciones de sueldo, etc). Al cliente le preocupa el riesgo de una pérdida de información o un hackeo a la base de datos. 
Una posible mejora seria la implementación de cifrado de datos y quizá un ingreso con código enviado en el momento. 

Trade off: Se cambiario rendimiento (ya que debería de encriptar y desencriptar a cada rato) por mayor seguridad.


3-Usabilidad del proceso de solicitud:
Para pedir un préstamo el usuario debe pasar por varios pasos: registrarse, ingresar sus datos personales y financieros, completar la evaluación de riesgo (scoring) y concretar la solicitud.
Al cliente le preocupa que un proceso con tantos pasos y formularios se vuelva confuso y   que el usuario se pierda o no sepa cuánto le falta para terminar, lo que puede llevar a que abandone la solicitud a la mitad.
Una posible mejora seria agregar un indicador de progreso (una línea de pasos tipo "paso 2 de 4") que le muestre al usuario en qué etapa va y cuánto le falta, haciendo el flujo más claro y guiado.\

Trade off: Se cambiaria simplicidad de desarrollo por usabilidad, ya que mantener este indicador de progreso obliga a coordinar y sincronizar todos los pasos del flujo entre sí (cada vez que se agregue o cambie un paso hay que actualizarlo), agregando más trabajo de desarrollo a cambio de una experiencia más clara para el usuario.
