# Indicadores del proyecto

| Miembro                                                              | Horas | Commits | LoC        | Test | Issues | Incremento               |
| -------------------------------------------------------------------- | ----- | ------- | ---------- | ---- | ------ | ------------------------ |
| [Álvarez Caro, Pablo](https://github.com/Pabalvcar)                  | 60    | 19      | 431+ 194-  | 6    | 5      | Login con redes sociales |
| [Marín Gómez, Pablo](https://github.com/TheNeoStormZ)                | 60    | 37      | 1313+ 149- | 6    | 7      | Traducción español       |
| [Migueles Domínguez, Francisco Javier](https://github.com/Framigdom) | 60    | 24      | 864+ 172-  | 6    | 9      | Traducción inglés, interfaz traducible |
| [Ruiz Gil, Diego](https://github.com/DiegoRuizGil)                   | 60    | 14      | 593+ 193-  | 6    | 5      | Exportación Census       |
| [Zamora Fernández, David](https://github.com/Dr-Vell)                | 60    | 20      | 476+ 175-  | 6    | 5      | Visualizado de gráficas  |

# Integración con otros equipos

- [decide-part-villanueva-de-trabuco-2](https://github.com/Villanueva-del-Trabuco-EGC/decide-part-2): Los dos grupos tienen sus repositorios correspondientes villanueva del trabuco 1 y 2 donde desarrollaran las funcionalidades dentro de sus repositorios por ramas y luego subirán dichos cambios a los repositorios ya comentados y al repositorio general villanueva del trabuco. Los miembros del equipo trabajaremos en ramas individuales donde desarrollarán las tareas que se han asignado.

# Descripción del sistema

Decide está compuesto por diferentes subsistemas que son más o menos independientes entre sí y que se interconectan implementando una API concreta.

Cada subsistema se encarga de una tarea concreta en el sistema de voto. Puede haber tareas que impliquen modificaciones en más de un subsistema, por lo que habrá que coordinar el desarrollo para que puedan comunicarse entre sí.

## Autenticación

Autenticación de votantes. En una votación debemos autenticar a los votantes y asegurarnos de que no se vota más de una vez o de que el votatne puede votar en esa votación. Para ello debemos autenticar a la persona y esta autenticación ha de ser segura, de tal forma que se reduzca la posibilidad de fraude, suplantación de identidad, etc.

Posibles formas de autenticación: * Usuario / Contraseña * Enlace único por correo electrónico * Enlace único por SMS o sistema de mensajería (whatsapp, telegram, etc) * Certificado FNMT * Redes sociales (twitter, facebook, google)

## Censo

Una parte impmortante de una votación es el censo, que es el grupo de personas que pueden votar en una votación. Gestoniar el censo es una tarea importante a la hora de definir una votación y de controlar quién ha votado y quién no.

El censo está relacionado con la autenticación, pero no es lo mismo, el censo es la autorización para votar en una votación en concreto, es decir, puede estar autorizado a entrar en el sistema a través de la autenticación, pero puede que no tengas autorización para votar en una determinada votación.

## Votaciones

Una votación puede definir una o varias preguntas, con diferente número de opciones y diferentes configuraciones. Puede ser voto simple, ordenación de una lista de opciones, elección múltiple, etc.

## Cabina de votación

Interfaz para votar. Este subsistema se encarga de mostrar la interfaz de voto de una votación en concreto, perimtiendo al votante votar de la forma más sencilla posible.

## Alamcenamiento de votos (cifrados)

Los votos se almacenan cifrados en una base de datos, donde tenemos la relación directa de votante y voto. No se puede saber la intención de voto porque el voto estará cifrado en la base de datos, pero sí tendremos la información de quién ha votado y quién no.

## Recuento / MixNet

Susbsistema que se encarga de la parte criptográfica de una votación. La mixnet es una red de ordenadores que generarán una clave compartida para cifrar los votos. De esta manera sólo se podrá descifrar un voto cuando todas las autoridades se pongan de acuerdo, a la hora de hacer el recuento.

En el proceso de recuento se desliga el votante del voto, cada autoridad aplicará un paso de barajado de votos, antes de descifrar su parte, de tal forma que cuando se obtenga el listado de votos en claro, no habrá forma de saber qué ha votado cada usuario.

## Post-procesado

Una vez realizado el recuento, tenemos una lista de números, este subsistema de encarga de traducir esa lista de números a un resultado coherente con el tipo de votación.

Por ejemplo, si es una votación de tipo simple, simplemente habrá que contar el número de veces que aparece cada opción y se dará como ganadora la opción con más opciones.

Este subsistema también es el encargado de aplicar diferentes reglas a los resultados, por ejemplo, aplicar reglas de paridad, ley d'Hondt, etc.

## Visualización de resultados

Este subsistema es el encargado de coger los datos obtenidos tras el post procesado y pintarlos de una manera gráfica y entendible, generando gráficas y tablas.

También se encargará de generar los diferentes informes necesarios de estos resultados, ya sea en formato web, pdf, texto planto, etc.

## Cambios realizados

- Registro con redes sociales
- Interfaz traducible
- Traducción al español y al inglés
- Exportación del censo de una votación
- Representación gráfica de los resultados obtenidos de una votación

# Visión global del proceso de desarrollo

# Entorno de desarrollo

El equipo usará las siguientes herramientas para desarrollar el proyecto:

Microsoft Visual Studio Code (v1.73 o superior)
* Python 3.8
* Firefox 105
* Chrome 107
* Django 2.0.12
* Bootstrap 4

En conjunto a estas herramientas, se hará uso de las siguientes extensiones del IDE utilizado:
Soporte de Python en VSCode (Pylance)
* Live Share
* Spanish Language Pack for Visual Studio Code

El framework Django, al cual desde ahora nos referiremos como Framework, será utilizado como la base del proyecto, administrando los modelos, las vistas y los controladores del proyecto. A este le asistirá Bootstrap, otro framework orientado a facilitar un desarrollo más ágil de las vistas, proporcionando un modelo básico de vista con características iniciales como la adaptación de la vista en función del dispositivo.

La aplicación Visual Studio Code, a la cual nos referiremos como IDE, nos permitirá escribir el código de la aplicación, asistiendo en la tarea con sus extensiones mencionadas anteriormente. Para poder programar, será necesario un intérprete o compilador. En este proyecto se hará uso de Python.

Tanto Firefox como Chrome se utilizarán para comprobar que la plataforma web funciona de la forma que se espera, haciendo uso si fuera necesario de sus relativas herramientas de desarrollo, incluidas por defecto.

_**Intalación del entorno:**_

Linux:

Para instalar VSCode en Ubuntu Linux se deben seguir los siguientes pasos:

 1) Dirijase a [https://code.visualstudio.com/download](https://code.visualstudio.com/download)
 2) Descarge el archivo .deb para la arquitectura de su sistema (normalmente suele ser x64, x86_64 o amd64)
 
 3) Abra una terminal en la carpeta donde haya descargado el fichero y ejecute:
 
 sudo apt install ./<file>.deb
 
 Donde <file> se sustituye por el nombre del archivo
 
 Para instalar las extensiones de VSCode, simplemente se dirige dentro de VSCode a la tienda de extensiones y se busca por su nombre
 
**Instalación de decide**
 
 1) Clone el repositorio
 2) Instale python3.8 con: 
 sudo apt update && sudo apt upgrade -y
 sudo add-apt-repository ppa:deadsnakes/ppa -y
 sudo apt update
sudo apt install python3.8 python3.8-dev python3.8-venv python3-pip postgresql libpq-dev -y

3) Instale chromium con su driver para los tests
sudo apt install chromium-browser chromium-chromedriver

4) Cree un entorno virtual e instale las dependencias de decide
python3.8 -m venv pyEnv
source pyEnv/bin/activate
cd decide
python3.8 -m pip install -r requirements.txt

5) Cree la DB y configurela
sudo su - postgres -c /etc/init.d/postgresql restart
sudo su - postgres -c psql -c "create user decide with password 'decide'"
sudo su - postgres psql -c "create database decide owner decide"

cd decide
cp local_settings.gactions.py local_settings.py

python3.8 ./manage.py migrate

Finalmente cree un superusuario en decide
python3.8 ./manage.py createsuperuser

# Ejercicio de propuesta de cambios

# Conclusiones y trabajo futuro

En conclusión, este cuatrimestre hemos aprendido la gestión y evaluación de proyectos grandes a pesar de este cambio de horario en comparación al año pasado el cual el cuatrimestre acaba en enero y se podría tener un baremos más de tiempo. 

A continuación, se mencionan los cambios a mejorar y sus respectiva soluciones presentadas:


**DJango 4**

Como cambios futuros, se puede proponer una adaptación por completo del sistema a una versión de Django más reciente, como la versión 4 (a fecha de hoy, diciembre 2022), ya que en versiones futuras de Ubuntu y Python pueden haber más incompatibilidades.


**Despliegue**

También se podría añadir una instancia donde los estudiantes pudieran desplegar decide sin problema, ya que durante este curso (2022/23) no ha habido una alternativa oficial a heroku propuesta por el LSI. Se dijo que los profesores se reunirían para discutirlo, para no tener que hacer uso de alternativas de pago como CleverCloud, pero nunca se transmitió nada a los estudiantes.

Para solucionar esa situación, la ETSII podría alojar servidores de despliegue tal y como se realizó en el curso 2020/21 con los servidores avantasia y warzone en la asignatura Sistemas Operativos, del departamento de Lenguajes y Sistemas Informáticos.


**Problemas con la wiki**

También puede proponerse como cambio, aunque no sea funcional, dejar de usar la wiki para evitar malentendidos y pasarse al servicio de Enseñanza Virtual, el cual, además, ofrece un servicio de notificaciones muy eficiente que avisa a los estudiantes de cada cambio y actualización en la asignatura, en lugar de tener que usar Telegram para estas, ya que obliga a los estudiantes a tener que registrarse en esta para poder tener algunas notificaciones.

Si fuera imposible dejar de usar la wiki, al menos, mantener actualizada la ev con los datos de la wiki. 

Si en cambio fuera un problema de software privativo, podría usarse la plataforma de Moodle tal y como ha usado la asignatura de Inteligencia Artificial, del Dpto. Ciencias de la Computación e Inteligencia Artificial. 

Este software, al igual que Enseñanza Virtual y a diferencia de la Wiki, si ofrece un servicio de notificaciones por varias vías.
