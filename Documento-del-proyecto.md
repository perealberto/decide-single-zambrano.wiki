# Apartados del documento
## Indicadores del proyecto
| Miembro del equipo 	      | Horas | Commits | LoC | Tests | Issues | Incrementos                                                                   |
|--------------------------|-------|---------|-----|-------|--------|-------------------------------------------------------------------------------|
| Aroca Páez, Mario        |       |         |     |       |        | Registro de usuarios y  autenticación con Google                            |
| Caballero Muñoz, Enrique |       |         |     |       |        | Agregación de nuevo  tipo de votación                                       |
| Gilabert Prieto, Claudia |       |         |     |       |        | Implementación de  interfaz de usuario y exportación de censos              |
| Perea León, Alberto      |       |         |     |       |        | Implementación de  votaciones de ranking y tests de integración             |
| Roldán Merat, Laura      |       |         |     |       |        | Exportación de censos según votación y pintado de gráficas para resultados |
| TOTAL                    |       |         |     |       |        |                                                                               |
* **Horas**: número de horas empleadas en el proyecto.
* **Commits**: conteo de los commits hechos, sin tener en cuenta los commits previos.
* **LoC**: conteo de las líneas de código producidas por el equipo sin contar las que ya existían o las que se producen al incluir código de terceros.
* **Test**: conteo de los test realizados nuevos, sin contar los que existían previamente.
* **Issues**: Conteo de las issues gestionadas dentro del proyecto.
* **Incremento**: Principal incremento funcional del que se ha hecho cargo el miembro del proyecto.

## Integración con otros equipos
Por consenso del grupo se ha escogido que el proyecto sea de tipo Decide-Single, por tanto, no se ha realizado la integración del proyecto con el de otros equipos de la asignatura.

## Resumen ejecutivo
En general, el equipo se ha centrado en tomar el proyecto que ha recibido y mejorar y expandir las funcionalidades que ya estaban implementadas, para poder mejorar la experiencia de usuario a la hora de utilizar el sistema.
En primer lugar, hemos dedicado esfuerzos a potenciar el sistema de votaciones, introduciendo una variedad de tipos de votación y distintos tipos de preguntas para ofrecer a nuestros usuarios una experiencia más rica y adaptable a sus necesidades específicas. Esta ampliación asegura que la creación de una votación pueda ser más rápida y ahorre tiempo al usuario, al tener tipos predefinidos de votaciones y preguntas.

En paralelo, nos hemos centrado en la mejora estética y funcional de la interfaz gráfica de la aplicación. Se ha procurado que las distintas vistas sean cohesivas las unas con las otras, procurando una experiencia de usuario más consistente y fluida, facilitando el acceso a distintas zonas de la aplicación que antes eran difícilmente accesibles. Además, se ha puesto especial énfasis en la presentación de resultados, integrando gráficas más atractivas y de fácil comprensión para que los usuarios puedan interpretar los datos de forma rápida e intuitiva.

En el ámbito de la gestión de datos, hemos optimizado el proceso de obtención del censo al finalizar cada votación. Este refinamiento nos ha permitido asegurar la precisión y la eficiencia en la recopilación de datos, diferenciando entre una obtención de datos global y otra más específica según votación.

En cuanto a la calidad del código, hemos llevado a cabo una exhaustiva implementación de pruebas para asegurar que la estructura es sólida y perfectamente funcional. Esto se puede traducir en un sistema más estable, resistente a errores y de fácil mantenimiento, garantizando una experiencia más satisfactorias, ausente de fallos.

Finalmente, hemos implementado un sistema de login y registro mediante Google para fortalecer la seguridad y la personalización de la plataforma, haciendo que, de paso, sea más segura y resulte más fácil identificar a los usuarios.

Estos avances, tanto en la ampliación de funcionalidades como en la optimización de las mismas, se alinean con nuestro compromiso de proporcionar una plataforma robusta y amigable para nuestros usuarios, ofreciendo una experiencia más completa y satisfactoria.

## Descripción del sistema


## Visión global del proceso de desarrollo
Para poder explicar el proceso que se sigue para desarrollar un cambio dentro del proyecto, pondremos como ejemplo la funcionalidad de poder exportar el censo en formato csv. En primer lugar, el integrante pensará en el cambio que quiere realizar. A pesar de no ser obligatorio, dada nuestra política de equipo, se recomienda que se abra una discusión o se comunique por algún medio o vía de comunicación, ya sea vía telemática o presencial, en especial si involucra modificar la parte de otro compañero o el cambio incluye alguna novedad de la que los miembros deberían estar informados. 

Una vez se ha comunicado, o no, se procedería a crear una tarea en el panel de proyectos del proyecto dentro de GitHub, siguiendo el esquema que tiene el equipo para crearlas y asignándole las respectivas etiquetas dependiendo de si se va a hacer un test, añadir una funcionalidad u otra cosa y las etiquetas que indican la prioridad y el tamaño de la tarea. La estructura a seguir para crear una tarea sería: "feat/test/docs/fix o hotfix/refactor: Título de la issue". **Feat** se aplica en caso de que se quiera incrementar la funcionalidad, **test** en caso de que se quieran realizar pruebas de algo, **docs** si solamente se quiere agregar documentación, **refactor** si se quiere corregir y mejorar la presentación de un código y **fix** o **hotfix** si se quiere arreglar algo que no funciona como debería. Para la urgencia existen las etiquetas que indican la prioridad de mayor a menor: **Urgent**, **High**, **Medium**, **Low**. Para el tamaño de la funcionalidad, las etiquetas siguientes indican mayor a menor tamaño, dependiendo de cómo de grande o costoso es lo que se quiera hacer: **X-Large**, **Large**, **Medium**, **Small**, **Tiny**.
En nuestro ejemplo, esta issue se denominaría como "feat: Exportar censo a csv", ya que se trata de agregar una funcionalidad nueva y se le agregaría una etiqueta de tamaño "Medium" ya que no es una funcionalidad muy grande y una urgencia "Medium" ya que tampoco es una tarea urgente. 
Luego, el integrante debe poner un comentario haciendo un resumen orientativo de qué trata su tarea o por qué ha decidido abrirla. Se asigna a la persona que se vaya a encargar y se pone la etiqueta de GitHub que más se adecue a la funcionalidad a agregar. En nuestro ejemplo, la tarea se la asignaría, por ejemplo, al usuario "laurolmer", se pondría un mensaje orientativo de por qué se ha abierto la issue y se le pondría la etiqueta de "enhancement", por ejemplo.

El siguiente paso es el de crear una rama respectiva a esa tarea. Como se hace uso de GitFlow como técnica de gestión de ramas y código, la etiqueta debe tener una estructura del estilo "etiqueta/nombreRama", donde la etiqueta puede adquirir los valores **feat**, **hotfix**, **release** o **test**.

## Entorno de desarrollo 


## Ejercicio de propuesta de cambio


## Conclusiones y trabajo futuro

