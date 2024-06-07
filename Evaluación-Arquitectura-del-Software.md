**1. Concerns importantes del cliente**
**Optimización del Proceso de Selección de Talleristas e Insumos**

**Impacto en Atributos de Calidad**: Eficiencia y usabilidad.
Explicación: El cliente necesita un sistema que permita consultar talleristas ideales e insumos necesarios para talleres de manera eficiente. Esto impacta directamente la eficiencia del sistema, ya que se debe proporcionar una lista de opciones relevantes de manera rápida y precisa.
Decisiones de Arquitectura: La arquitectura debe incluir un motor de búsqueda optimizado.

**Facilitación del Contacto entre Talleristas y Ejecutivos**

Impacto en Atributos de Calidad: Comunicación y colaboración.
Explicación: La solución debe permitir que los talleristas y los ejecutivos puedan intercambiar ideas y organizar los talleres de forma eficiente. Esto requiere un sistema de mensajería robusto y una interfaz de usuario intuitiva.
Decisiones de Arquitectura: Se necesita integrar funcionalidades de mensajería en tiempo real y notificaciones dentro del sistema. Además, la interfaz de usuario debe ser diseñada de manera que facilite la comunicación y colaboración entre las partes involucradas.

**Registro Histórico de Consultas y Gestiones**

Impacto en Atributos de Calidad: Mantenibilidad y trazabilidad.
Explicación: Es crucial para el cliente poder registrar y mantener un historial de todas las consultas y gestiones realizadas. Esto afecta la capacidad de mantenimiento y seguimiento del sistema.
Decisiones de Arquitectura: La solución debe incluir un módulo de registro de las actividades y transacciones realizadas. Esto implica decisiones sobre el almacenamiento de datos, seguridad y acceso controlado a la información.


**2. Análisis de cómo el diseño aborda los requisitos derivados de los concerns**

**Optimización del Proceso de Selección:** El diseño actual incluye un motor de búsqueda optimizado, esto es googlesearch, el cual recibe un prompt que fue previamente filtrado por la API de OpenAI para poder agilizar la busqueda y por ende su eficiencia y su rango de busqueda. Esto tambien se ve reflejado en el hecho de que se deja toda la operacion en el backend y desde el frontend solo se realizan los endpoints de la API. 

**Facilitación del Contacto:** La solución incorpora funcionalidades de mensajería en tiempo real. Ahora bien, esto es meramente un prototipo de lo que se tiene pensado, puesto que la idea final es que sea implementado dentro de la interfaz de usuario y que si bien es probable que sea via correo, que no sea en la ventana de correo si no que se pueda realizar desde la aplicacion pero nuevamente, la implementacion actual es una primera version de esto

**Registro Histórico:** Se cuenta con un módulo de registro de historicos aunque funciona en tiempo de ejecucion. No se tiene una conexion directa a un servidor de base de datos pues no ha sido solicitado y escapa a lo presente en el curso pero obviamente que a futuro se deberia implementar, al igual que algun sistema de seguridad para el acceso a este.

**3. Trade-offs necesarios y potenciales riesgos asociados**

Trade-off entre Eficiencia y Complejidad: Implementar algoritmos de búsqueda avanzados puede aumentar la complejidad del sistema. Se debe encontrar un equilibrio entre la velocidad de respuesta y la facilidad de mantenimiento.

Riesgo: Mayor complejidad puede llevar a un aumento en los costos de mantenimiento y posibles errores en el sistema.

Trade-off entre Usabilidad y Funcionalidad: Mejorar la interfaz de usuario puede requerir simplificar ciertas funcionalidades o bien agregar mas funcionalidades. Se debe asegurar que la simplificación o implementaciones no reduzca la utilidad del sistema.

Riesgo: Cambios en la interfaz pueden no ser bien recibidos por todos los usuarios, lo que podría requerir un período de adaptación y capacitación adicional.

Trade-off entre Seguridad y Accesibilidad: Asegurar el acceso controlado y la protección de datos históricos puede limitar la facilidad con la que los usuarios acceden a la información. Se debe asegurar que las medidas de seguridad no afecten negativamente la usabilidad.

Riesgo: Medidas de seguridad muy estrictas pueden dificultar el acceso legítimo y necesario a la información, afectando la eficiencia operativa.