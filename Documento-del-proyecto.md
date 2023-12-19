# Apartados del documento
## Indicadores del proyecto
| Miembro del equipo 	   | Horas | Commits | LoC | Tests | Issues | Incrementos                                                                   |
|--------------------------|-------|---------|-----|-------|--------|------------------------------------|
| Aroca Páez, Mario        |44:42:14|  29  |1627 |  16   |16 (3 not planned)| Registro de usuarios y autenticación con Google   |
| Caballero Muñoz, Enrique |44:52:51|  18  | 562 |  22   |8 (1 not planned)| Implementación de tipo de votación "sí/no", homepage y panel de administración para manejar votaciones, preguntas y censo  |
| Gilabert Prieto, Claudia |32:48:12|  42  | 334 |   7   |16 (3 not planned)| Implementación de interfaz de usuario y exportación de censos    |
| Perea León, Alberto      |29:43:39|  38  | 918 |   10  |16 (2 not planned)| Implementación de votaciones de ranking  |
| Roldán Merat, Laura      |29:31:28|  43  | 289 |   7   |18 (3 not planned)| Exportación de censos según votación, pintado de gráficas para resultados y documentación |
| TOTAL                    |181:38:24| 176 | 3730|   62  | 55 (7 not planned)|                            |

Evidencias de tiempo invertido:
![image](https://github.com/3ralon/decide-single-zambrano/assets/73184962/e1885a54-6d79-4145-a27f-9b30dc16dccb)

Evidencias de líneas de código y commits:
![image](https://github.com/3ralon/decide-single-zambrano/assets/73184962/a8d77058-1f1e-4a6e-84eb-88bb1efbd4d5)

Evidencias de issues: Mirar la sección de GitHub de _Issues_ o _Projects_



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
Para explicar el sistema desarrollado desde el punto de vista funcional, se realizará un estudio de cada módulo que haya sido modificado en el proyecto, mencionando cómo se cohesiona e integra con otros módulos. Si un módulo no ha sido manipulado por el equipo, se indicará expresamente. Al final del apartado, se reserva una sección para enumerar los cambios realizados

1. Authentication.
Se ha añadido la posibilidad de que los usuarios registrados inicien sesión. Para su implementación, se ha creado un formulario, en forms.py, para que el usuario agregue sus datos y realizar el inicio de sesión con su cuenta previamente registrada, que, luego, es utilizado en views.py para controlar ciertos aspectos de la lógica del código como que el usuario que quiere iniciar sesión existan sus datos en la base de datos previamente. Cabe destacar, que se le permite al usuario iniciar sesión con Google haciendo uso de la plataforma Google Cloud dentro de la aplicación. También, tiene un checkbox de "remember me" para evitar que el mismo tenga que introducir sus credenciales cada vez que accede al servicio web. De forma adicional, también se han agregado cambios para poder registrarse en la aplicación, cosa que esta antes no permitía ya que solo los administradores podían registrar usuarios en la aplicación. Estas funcionalidades están integradas con todos los módulos principales ya que se puede acceder a ella en todo momento en la página ya que se sitúa en el home. A pesar de tener implementado Google para registrarse, no está integrado con el módulo de Voting debido a problemas técnicos.

2. Booth.
Se intentó realizar una modificación en este módulo con el propósito de permitir que los usuarios que se registren en la aplicación a través de Google pudieran participar en la votación. Sin embargo, se optó por abandonar este ajuste debido a la considerable complejidad que implicaba, considerando los recursos limitados de una sola persona. La decisión se basó en la necesidad de priorizar otras tareas para garantizar la funcionalidad del proyecto y el cumplimiento de los requisitos establecidos. Luego, se descubrió que no se hacía una comprobación del censo antes de permitir al usuario votar. Por tanto, se modificó _booth/views.py_ para que hiciese check de esta característica. No hizo falta hacer ninguna integración con el resto de módulos.

3.  Census.
De este módulo, se ha modificado principalmente las vistas para hacer que los usuarios que sean superuser o staff tengan acceso tanto a una exportación del censo completo, como a una exportación del censo de alguna votación en específico, ambas en formato csv. Para llevarlo a cabo, se ha creado un método get y post dentro de views.py por el que se accede a una vista vista creada, "export_csv.html", que posee 2 botones, uno de ellos para obtener el censo completo y un input que, indicándole la id de la votación que se quiere agregar, devuelve un csv del censo para esa votación. Para que la funcionalidad esté unida al resto del frontend que se ha realizado, desde la página base se añade un botón para que se pueda acceder a la misma.

4. Visualizer.
Para este módulo, se ha modificado principalmente la vista "visualizer.html" con la finalidad de poder mostrar 2 tipos de gráficas para mostrar de una forma más dinámica y bonita los resultados de las votaciones realizadas, siempre y cuando estas no sean de tipo ranking. Se ha aprovechado, por tanto, la integración con el módulo Voting para la obtención de los resultados de las votaciones sí/no tras su post procesado. 

5. Voting.
Los principales cambios en este módulo son: _votación sí/no_, en la que sólo tienes que plantear el enunciado porque las opciones de respuesta (sí/no) se generan automáticamente; _votación en ranking_, en la que creas varias opciones que los votantes ordenarán por preferencia posteriormente; _panel de administración_ bien cohesionado para integrar los distintos incrementos del proyecto en un mismo punto y poder manejar preguntas, votaciones y censo. Para implementar estas funcionalidades se han modificado los modelos _Question_ (agregándole el atributo enumerado _question_type_) y _Voting_ (modificando su método _do_postproc_ de votos) del archivo _voting/model.py_. Además, para la construcción del _panel de administración_ se han modificado y agregado controladores en el archivo _voting/views.py_, cubriendo los casos de uso de los nuevos tipos de votación y de las vistas del panel que conectan los diferentes módulos. Luego, en cuanto a la integración, se ha modificado el módulo _booth_, también se ha integrado con Census ya que los usuarios pueden añadirse para votar en estos dos tipos nuevos de votos. En concreto, la funcionalidad en javascript de la plantilla _booth/templates/booth.html_ para que pueda procesar y validar votaciones de tipo ranking.

Los incrementos que se le han realizado al proyecto son:
1. Inicio de sesión normal o por Google.
2. Registro de usuarios.
3. Agregación del tipo de votación de preguntas sí/no.
4. Implementado un nuevo tipo de votación por ranking.
5. Exportación del censo de todas las votaciones y de votaciones específicas en formato csv.
6. Pintado de gráficas para la obtención de los resultados de votaciones de sí/no y normales.
7. Creación de una página de inicio bien cohesionada que integra las distintas partes del proyecto.
8. Panel de administración propio para manejar votaciones, preguntas y censo.
 
## Visión global del proceso de desarrollo
Para poder explicar el proceso que se sigue para desarrollar un cambio dentro del proyecto, pondremos como ejemplo la adición de pruebas unitarias de las votaciones de sí/no. 

Para ello, en primer lugar, se debe avisar al resto del equipo de que se va a implementar el cambio mencionado previamente, ya sea por algún medio de comunicación específico, en persona o presencial, aunque lo ideal es que se mencione por el apartado Discusiones de _GitHub_. 

Tras haberlo realizado, deberá crear una issue respectiva, asociándole etiquetas necesarias, miembros y un comentario explicatorio. Un ejemplo de issue sería: "test: votaciones sí/no". Tras su creación, se pasará a crear la rama siguiendo la estructura _GitFlow_, por ejemplo, desde la terminal mediante el comando _Git_ `git checkout -b test/VotacionesSiNo`. 

Tras ello, utilizando la IDE _Visual Studio Code_, ya que es el entorno elegido por consenso por el grupo, el integrante al que se le ha asignado la tarea debe efectuar los cambios en él. Una vez terminados y verificado que los cambios funcionan, se actualizan los cambios del repositorio local al remoto como se especificará más abajo y se realizará una pull request desde, en este caso, test/VotacionesSiNo a develop para actualizar la rama. Esa pull request debe ser rigurosamente revisada por mínimo 2 integrantes y la integración que se tiene con _Codacy_ debe dar el visto bueno para que esta sea aceptada y se haga merge. Todo esto debe de estar registrado utilizando la herramienta _Clockify_.

Tras finalizar el cambio, la issue y la rama se cierran y se revisa el apartado Actions de _GitHub_ por si apareciese algún fallo que hiciera repetir todo el proceso. 

Cuando se acumulan suficientes incrementos en la rama develop, se hace un volcado a la rama master, que derivará en la generación de una release  siguiendo el versionado semántico.

## Entorno de desarrollo 
Para llevar a cabo el proyecto, por consenso y comodidad, el equipo determinó que se iba a utilizar _Visual Studio Code_ como entorno de desarrollo. La versión que se está utilizando es la 1.85.0. Esto se decidió debido a que el equipo ha trabajado anteriormente con esta IDE, aprovechando también que tiene una versión gratuita bastante eficiente. Como lenguaje de programación se utiliza _Python_, específicamente la versión 3.10.12 y _JavaScript_ para alguna operación dinámica relacionada con el frontend. Para poder programar de mejor forma, algunos integrantes han instalado plugins de _Visual Studio Code_ como, _Black Formatter_ que asegura que salten advertencias o arregle partes del código para que este se mantenga lo más sano posible, siguiendo la guía de _PEP 8_, _Django_ y _Django Template Support_ que agregan snippets de _Django_ para facilitar el relleno de estilos en general.

Para poder tener el sistema funcionando en un dispositivo en **local**, se deben seguir los siguientes pasos:

1. Instalación de dependencias (en la cmd): 
```
sudo apt update
sudo apt install python3.10 python3.10-dev python3.10-venv python3-pip
sudo apt install postgresql libpq-dev
sudo apt install git
```

2. Declaración del entorno virtual de Python (en la cmd):
```
python3.10 -m venv egcenv
source egcenv/bin/activate 
```

3. Clonar el repositorio (en la cmd):
```
git clone https://github.com/3ralon/decide-single-zambrano/
```

4. Descargar dependencias de la aplicación (en la cmd dentro del directorio decide-single-zambrano):
```
pip install -r requirements.txt
pip install pynose
```

5. Declaración de un usuario y la base de datos asociada a ese usuario:
```
sudo su - postgres
psql -c "create user decideuser with password 'decideuserpass123'"
psql -c "create database decidedb owner decideuser"
exit
```

6. Generación del archivo local_settings.py:
```
cp local_settings.example.py local_settings.py
gedit local_settings.py
```

Dentro del local_settings.py: 

```
ALLOWED_HOSTS = ["*"]

# Modules in use, commented modules that you won't use
MODULES = [
    'authentication',
    'base',
    'booth',
    'census',
    'mixnet',
    'postproc',
    'store',
    'visualizer',
    'voting',
]

BASEURL = 'http://localhost:8000'

APIS = {
    'authentication': BASEURL,
    'base': BASEURL,
    'booth': BASEURL,
    'census': BASEURL,
    'mixnet': BASEURL,
    'postproc': BASEURL,
    'store': BASEURL,
    'visualizer': BASEURL,
    'voting': BASEURL,
}

DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': 'decidedb',
        'USER': 'decideuser',
        'PASSWORD': 'decideuserpass123',
        'HOST': 'localhost',
        'PORT': '5432',
    }
}

# number of bits for the key, all auths should use the same number of bits
KEYBITS = 256
```

7. Se crea un superuser para gestionar la aplicación (dentro del directorio decide-single-zambrano/decide):
```
./manage.py createsuperuser
Username: admin
Email: 
Password: admin
Password: admin
```

8. Se hacen las migraciones y ya se podría correr la aplicación:
```
./manage.py migrate
./manage.py runserver
```

Para lanzar la aplicación con _Docker_ se debe ejecutar la siguiente línea de comando en la cmd dentro del directorio decide-single-zambrano/decide/docker:
1. Crear y lanzar un contenedor _Docker_:
```
docker-compose up -d
```

2. Parar el contenedor:
```
docker-compose down
```

Para ejecutar la aplicación en render simplemente hace falta acceder al siguiente enlace: https://decide-bdqo.onrender.com

Para que las funcionalidades relacionadas con Google funcione en local es necesario crear un nuevo proyecto dentro de Google Clout Platform console: https://console.cloud.google.com/?hl=es
Una vez creado dentro del proyecto se debe acceder a Apis y Servicios y Credenciales


![imagen](https://github.com/3ralon/decide-single-zambrano/assets/73229438/6c03e350-7a5e-4161-b5b3-f7385190cce6)

Ahí se elige el proyecto creado y se añade la dirección host/authentication/google/login/callback/ en el caso del puerto 8000 sería:


![imagen](https://github.com/3ralon/decide-single-zambrano/assets/73229438/e6391906-8acf-4222-ab44-a7d502848382)

Una vez configurado eso se selecciona a la derecha Secreto del cliente y Descargar JSON.
Tras esos pasos se seguirá esta guía para preparar la base de datos y el proyecto: https://github.com/3ralon/decide-single-zambrano/discussions/103

Esto solo es necesario en local ya que si se accede al proyecto de render todo esto ya estará configurado por el equipo

## Ejercicio de propuesta de cambio
Para explicar con detenimiento cómo se realiza todo el proceso de evolución y gestión de la configuración, se propone como cambio ejemplo la funcionalidad de poder exportar el censo en formato csv. 

1. En primer lugar, el integrante pensará en el cambio que quiere realizar. A pesar de no ser obligatorio, dada nuestra política de equipo, se recomienda que se abra una discusión o se comunique por algún medio o vía de comunicación, ya sea vía telemática o presencial, en especial si involucra modificar la parte de otro compañero o el cambio incluye alguna novedad de la que los miembros deberían estar informados. 

2. Una vez se ha comunicado, o no, se procedería a crear una tarea en el panel de proyectos del proyecto dentro de _GitHub_, siguiendo el esquema que tiene el equipo para crearlas y asignándole las respectivas etiquetas dependiendo de si se va a hacer un test, añadir una funcionalidad u otra cosa y las etiquetas que indican la prioridad y el tamaño de la tarea. La estructura a seguir para crear una tarea sería: "feat/test/docs/fix o hotfix/refactor: Título de la issue". **Feat** se aplica en caso de que se quiera incrementar la funcionalidad, **test** en caso de que se quieran realizar pruebas de algo, **docs** si solamente se quiere agregar documentación, **refactor** si se quiere corregir y mejorar la presentación de un código y **fix** o **hotfix** si se quiere arreglar algo que no funciona como debería. Para la urgencia existen las etiquetas que indican la prioridad de mayor a menor: **Urgent**, **High**, **Medium**, **Low**. Para el tamaño de la funcionalidad, las etiquetas siguientes indican mayor a menor tamaño, dependiendo de cómo de grande o costoso es lo que se quiera hacer: **X-Large**, **Large**, **Medium**, **Small**, **Tiny**.
En nuestro ejemplo, esta issue se denominaría como "feat: Exportar censo a csv", ya que se trata de agregar una funcionalidad nueva y se le agregaría una etiqueta de tamaño "Medium" ya que no es una funcionalidad muy grande y una urgencia "Medium" ya que tampoco es una tarea urgente. 
Luego, el integrante debe poner un comentario haciendo un resumen orientativo de qué trata su tarea o por qué ha decidido abrirla. Se asigna a la persona que se vaya a encargar y se pone la etiqueta de GitHub que más se adecue a la funcionalidad a agregar. En nuestro ejemplo, la tarea se la asignaría, por ejemplo, al usuario "laurolmer", se pondría un mensaje orientativo de por qué se ha abierto la issue y se le pondría la etiqueta de "enhancement", por ejemplo.

3. El siguiente paso es el de crear una rama respectiva a esa tarea. Como se hace uso de _GitFlow_ como técnica de gestión de ramas y código, la etiqueta debe tener una estructura del estilo "etiqueta/NombreRama", donde la etiqueta puede adquirir los valores **feat**, **hotfix**, **release** o **test**. Este paso lo puede hacer tanto desde el mismo _GitHub_, creando la rama directamente, por ejemplo a la rama de nuestro ejemplo se la llamaría "feat/CensusExportationToCSV", o, bajo una terminal que apunta al directorio del proyecto ejecutando los comandos `git checkout -b feat/CensusExportationToCSV`.

4. Después de la creación de la rama, la persona encargada de hacer el cambio debe abrir su entorno de desarrollo, que sería _Visual Studio Code_, ya que es el que usa todo el equipo por consenso y asegurarse de que está situado en la rama correspondiente. Con el comando `git checkout -b feat/CensusExportationToCSV` ya debería estar situado en la rama y, si se creó la rama desde GitHub debe ejecutar los comandos `git pull` y `git checkout feat/CensusExportationToCSV`. A continuación, se dispondrá a programar la parte que se le ha asignado al usuario. Al realizar esta tarea, el usuario debe haber iniciado _Clockify_ para poder medir cuánto tiempo va a tardar en realizar la tarea. Al nombre de ese registro se le podría poner "Realizando la exportación del censo.".

5. Una vez el desarrollador se haya asegurado de que ha terminado el cambio (debe haberlo probado previamente en la misma aplicación) y que se encuentra en una versión estable y funcional, (a excepción de que no sepa cómo solucionar algo) podrá pasar a subir sus cambios. La forma de proceder es abriendo una terminar desde la IDE y ejecutando los siguientes comandos en orden:

   `git add /views.py` o `git add .` -> Para añadir 1 archivo específico que esté en stage o añadir todos los archivos modificados de golpe.

   `git commit` -> Para confirmar los cambios realizados en el área de ensayo utilizando la plantilla específica que posee el grupo.

   `git push` -> Para subir los cambios del repositorio local del usuario al repositorio remoto en _GitHub_.

   La plantilla del commit tiene la siguiente estructura:
   ```
   tipo: asunto #id

   cuerpo

   ### tipo
   # feat (nueva funcionalidad)
   # fix (corrección de bugs)
   # research (incorporación de código experimental, puede ser no funcional)
   # refactor (refactorización de código)
   # docs (actualización de documentación)
   # test (incorporación o modificación de tests)
   # conf (modificación de archivos de configuración)

   ### asunto
   # Consiste en una breve descripción del problema que se ha tratado y que debe de comenzar con un verbo en participio. 
   # Se referenciará la issue correspondiente (en caso de existir) tal que: `#<ID_issue>`

   ### cuerpo (opcional)
   # Se utilizará en caso de que el asunto no sea suficientemente descriptivo.
   ```

6. Para terminar, el encargado del cambio debe ir a _GitHub_ nuevamente y abrir una "Pull Request", "Feat/CensusExportationToCSV" por ejemplo, que apunte desde la rama creada feat/CensusExportationToCSV hacia develop. En ella, deberá poner un comentario explicando los cambios realizados, por ejemplo: "Agregada un método que extraiga el csv dados todos los datos del censo y su respectivo html para obtener esos datos". Se asignará a revisores, lo incluirá dentro del proyecto del equipo, se la asignará a sí mismo y debe asociarla a la issue creada. Una vez la genere, debe esperar, primeramente, a que la integración que se tiene con _Codacy_ para el proyecto, dé el visto bueno de que el código se encuentra en buen estado, para más tarde, esperar las revisiones de los otros compañeros. 
Si algún miembro ha solicitado cambios, no se podrá hacer merge de la misma y se deberá resolver el fallo repitiendo todo el proceso desde el paso 3, en caso de que los cambios sean grandes, creando esta vez una rama fix. Si los cambios son pequeños, se pueden resolver dentro de la misma rama, repitiendo el proceso desde el paso 4.
Si por el contrario hay 2 vistos buenos como mínimo, se podrá hacer merge de la pull request.

7. Tras haber sido aceptada, se debe revisar el apartado _Actions_ de _GitHub_ para comprobar que todo está en orden y devuelve un check en verde. Si no lo devolviera, se debe analizar el código de nuevo y si el error es esencial, se repite todo el proceso desde el paso 1.

8. Tras comprobar que todo está en orden, si no se ha cerrado automáticamente la issue junto con la pull request, se debe cerrar manualmente. El resultado es que aparezca la rama "feat: Exportar censo a csv" en la columna Done del proyecto. Por otro lado, la rama se deberá cerrar para que el repositorio quede más limpio.

9. Una vez se acumulen suficientes cambios en la rama develop y el equipo se haya asegurado de que la rama se encuentra totalmente actualizada y exenta de fallos, se hará un volcado del contenido de la misma hacia la rama master del proyecto mediante una pull request. Para ello se deberá repetir desde el paso 7.

10. Tras tener la rama principal master actualizada, el equipo realizará una release del proyecto, aplicando el versionado semántico. 
   ```
   Dado un número de versión MAYOR.MENOR.PARCHE, se incrementa:

   La versión MAYOR cuando realizas un cambio incompatible en la aplicación,
   La versión MENOR cuando añades funcionalidad compatible con versiones anteriores, y
   La versión PARCHE cuando reparas errores compatibles con versiones anteriores.
   Hay disponibles etiquetas para prelanzamiento y metadata de compilación como extensiones al formato MAYOR.MENOR.PARCHE.
   ```

**Nota**: En caso de que se realice una issue y la persona que tiene esa issue asociada no es capaz de solucionar el problema y los compañeros tampoco, esa issue se cierra automáticamente y se marca como "Not planned" dentro del tablero del proyecto.

## Conclusiones y trabajo futuro
En general, el equipo ha sabido a llevar bien un proyecto en el que se tenía que comprender el trabajo realizado previamente por otro equipo y aplicarle mejoras y cambios, aprendiendo con ello a que no siempre uno va a tener que realizar un proyecto desde cero, sino que a veces se dan casos como este. Por otro lado, se ha intentado, automatizar los procesos al máximo posible y llevar un control de la gestión código fuente y de la integración continua por medio de herramientas como Codacy, plantillas, GitFlow, Linter, entre otras, aprendiendo que es esencial el control de esos aspectos dentro de un proyecto, sobre todo que se realice desde un inicio debido a que resulta mucho menos caótico entender qué incrementos realiza cada usuario dentro del código, dónde los ha hecho y de qué manera los ha hecho, también, permite gestionar de manera más eficiente las incidencias, ya que, al estar etiquetadas, se puede saber cuáles priorizar y cuáles no, adicionalmente, al cohesionar bien las issues con los commits y las pull requests, en caso de haber un fallo o de tener dudas sobre una implementación, es mucho más fácil identificar la zona afectada. Cabe destacar, que el hecho de automatizar la mayoría de cosas supone un ahorro de tiempo increíble para el equipo, principalmente, para aquellas tareas que sean tan repetitivas y que tengan un patrón claro como puede ser la creación de issues. Por otro lado, se ha descubierto que el uso de herramientas externas como Codacy o Linter puede ayudar enormemente para comprobar qué partes del código no cumplen con estándares o buenas prácticas de la programación, pudiendo afectar incluso en el rendimiento de la misma. Por último, destacar que se han realizado bastantes pruebas para verificar el correcto funcionamiento de los nuevos incrementos realizados a la aplicación.

En conclusión, el equipo considera que ha hecho un trabajo más que decente para la realización de este sistema, teniendo en cuenta factores como que nunca antes los miembros habían implementado estos tipos de herramientas o automatizaciones y que los miembros no se conocían entre ellos. Sin embargo, hay ciertos aspectos que se deberían de mejorar para el siguiente proyecto por parte de todos los miembros. 
En primer lugar, algunas automatizaciones no se realizaron hasta más de la mitad del proyecto incluso casi al final del mismo (como la de las issues), ocasionando que algunos miembros cometieran errores, por ejemplo, a la hora de aplicar plantillas. Asimismo, si bien la comunicación fue buena, esta podría haber sido mejor, por ejemplo usándose más el canal de Discussions para que todos los miembros estuvieran al tanto y evitar confusiones o realizando reuniones semanales de revisión de tareas. Para la próxima, el equipo también debería seguir más firmemente la estructura de GitFlow, ya que la nomenclatura de las ramas no ha sido fiel a ella en muchas ocasiones. Otro problema a destacar es que, si bien se han hecho una gran variedad de tests, no se han implementado pruebas de carga, por falta de tiempo principalmente, pero podría haber sido interesante implementar algunas. Por último, para la siguiente vez, se intentará que los miembros que hayan hecho una funcionalidad específica, no sean los que hagan las pruebas de esa misma funcionalidad, sino que sea otra persona, con el fin de que se prueben características del código o se implementen mejoras que a lo mejor la primera persona no había tenido en cuenta.

