## 1. Concerns Importantes del Cliente

### Optimización del Proceso de Selección de Talleristas e Insumos

- **Impacto en Atributos de Calidad**: Eficiencia y usabilidad.
  - **Explicación**: El cliente necesita un sistema que permita consultar talleristas e insumos necesarios para talleres de manera eficiente. Esto impacta directamente la eficiencia del sistema, ya que se debe proporcionar una lista de opciones relevantes de manera rápida y precisa.
  - **Decisiones de Arquitectura**: La arquitectura debe incluir un motor de búsqueda optimizado.

### Facilitación del Contacto entre Talleristas y Ejecutivos

- **Impacto en Atributos de Calidad**: Comunicación y colaboración.
  - **Explicación**: La solución debe permitir que los talleristas y los ejecutivos puedan intercambiar ideas y organizar los talleres de forma eficiente. Esto requiere un sistema de mensajería robusto y una interfaz de usuario intuitiva.
  - **Decisiones de Arquitectura**: Se necesita integrar funcionalidades de mensajería en tiempo real y notificaciones dentro del sistema. Además, la interfaz de usuario debe ser diseñada para facilitar la comunicación y colaboración entre las partes involucradas.

### Registro Histórico de Consultas y Gestiones

- **Impacto en Atributos de Calidad**: Mantenibilidad y trazabilidad.
  - **Explicación**: Es crucial para el cliente poder registrar y mantener un historial de todas las consultas y gestiones realizadas. Esto afecta la capacidad de mantenimiento y seguimiento del sistema.
  - **Decisiones de Arquitectura**: La solución debe incluir un módulo de registro de las actividades y transacciones realizadas. Esto implica decisiones sobre el almacenamiento de datos, seguridad y acceso controlado a la información.

## 2. Análisis de Cómo el Diseño Aborda los Requisitos Derivados de los Concerns

### Optimización del Proceso de Selección

El diseño actual incluye un motor de búsqueda optimizado, Google Search, que recibe un prompt filtrado por la API de OpenAI para agilizar la búsqueda y mejorar su eficiencia y alcance. La operación se gestiona en el backend, mientras que el frontend realiza las solicitudes a la API.

### Facilitación del Contacto

La solución incorpora funcionalidades de mensajería en tiempo real. Esta es una versión prototipo, con la idea final de implementar esta funcionalidad directamente en la interfaz de usuario. A largo plazo, aunque la mensajería podría utilizar el correo electrónico, se busca que se realice dentro de la aplicación para mejorar la usabilidad.

### Registro Histórico

Actualmente, se cuenta con un módulo de registro de históricos que funciona en tiempo de ejecución. No se tiene una conexión directa a un servidor de base de datos, ya que no ha sido solicitado y está fuera del alcance del curso actual. Sin embargo, en el futuro se debería implementar esta conexión junto con un sistema de seguridad para el acceso a los datos.

## 3. Trade-offs Necesarios y Potenciales Riesgos Asociados

### Trade-off entre Eficiencia y Complejidad

- **Descripción**: Implementar algoritmos de búsqueda avanzados puede aumentar la complejidad del sistema. Es crucial encontrar un equilibrio entre la velocidad de respuesta y la facilidad de mantenimiento.
- **Riesgo**: Mayor complejidad puede llevar a un aumento en los costos de mantenimiento y posibles errores en el sistema.

### Trade-off entre Usabilidad y Funcionalidad

- **Descripción**: Mejorar la interfaz de usuario puede requerir simplificar ciertas funcionalidades o añadir nuevas. Se debe asegurar que estas modificaciones no reduzcan la utilidad del sistema.
- **Riesgo**: Cambios en la interfaz pueden no ser bien recibidos por todos los usuarios, lo que podría requerir un período de adaptación y capacitación adicional.

### Trade-off entre Seguridad y Accesibilidad

- **Descripción**: Asegurar el acceso controlado y la protección de datos históricos puede limitar la facilidad con la que los usuarios acceden a la información. Es necesario garantizar que las medidas de seguridad no afecten negativamente la usabilidad.
- **Riesgo**: Medidas de seguridad muy estrictas pueden dificultar el acceso legítimo y necesario a la información, afectando la eficiencia operativa.
