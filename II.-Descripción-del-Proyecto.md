# Introducción
## Información del Cliente
El Ministerio de Justicia y Transparencia Estatal de Bolivia, es una institución gubernamental encargada de promover el ejercicio, la protección, el acceso y la restitución de los Derechos Fundamentales a nivel nacional e internacional. Además, pretende consolidar diferentes sistemas de justicia que generen una equidad de oportunidades mediante el desarrollo de políticas, planes ,programas, protectos y acciones acordes a las necesidades sociales e institucionales. No obstante, otros objetivos específicos se enfocan en el desarrollo de una cultura de consumo responsable que provea productos y servicios que cumplan los estándares de calidad propuestos por el Viceministerio de Defensa de los Derechos del Usuario y Consumidor. Este, busca formar un marco legal capaz de establecer principios, disposiciones generales y procedimientos de atención y gestión de reclamos para vivir bien a partir de una efectiva protección y defensa de las personas, en la práctica de su rol económico y social.

### Misión
Se prentenden desarrollar y ejecutar políticas y normas de manera participativa para promover el acceso a la justicia social, el pluralismo y la transparencia de la gestión pública. Así, se garantiza el pleno ejercicio de los derechos individuales y colectivos de las bolivianas y los bolivianos para vivir bien.
### Visión
Liderar el proceso de revolución de la justicia social, el pluralismo jurídico y la gestión pública transparente; promoviendo el ejercicio de los derechos humanos con equidad e igualdad de oportunidades de las bolivianas y los bolivianos. igualmente se instaura la cultura de transparencia e integridad; con servidores públicos idóneos, éticos, competentes y comprometidos que luchan de manera efectiva contra la corrupción.
# Objetivo del Proyecto
## Desarrollo de una Aplicación Móvil de Atención al Usuario y al Consumidor 
Cuce del proyecto en Sicoes: 16-0030-00-713910-0-E <br>
Enlace de contratación: _shorturl.at/vLPX2_ <br>
Se pretende desarrollar una aplicación de atención al usuario y al consumidor dirigida para que todos los ciudadanos bolivianos en calidad de usuarios y consumidores puedan realizar reclamos y efectivizarlos de manera rápida y directa. Actualmente el Ministerio de Justicia a través del Viceministerio de Defensa de los Derechos del Usuario y Consumidor no llega a los 9 departamentos del Estado Plurinacional de Bolivia, por lo que se espera que con la aplicación, el alcance llegue aciudades intermediarias, provincias y lugares alejados; sentando presencia institucional como Ministerio de Justicia y dando cumplimiento al mandato encomendado por el Decreto Supremo N°29894.
## Adecuaciones 
El objetivo principal del equipo "-> xD (Flecha-xD)", es producir una aplicación móvil para Android de tipo CRM (Administrador de Relaciones con los Clientes) totalmente funcional para el Viceministerio de Defensa de los Derechos del Consumidor. Sin embargo, a diferencia de los solicitado en la documentación, no se plantea el uso de Sistemas Operativos, lenguajes y servidores orientados a plataformas de escritorio. 
# Requerimientos Generales
* Uso de Bases de Datos
* Aplicación Android
* Soporte y Mantenimiento por seis meses
* Acceso como Administrador
* Fácil uso y acceso
* Implementación y funcionalidad
### Back-End
* Javascript
* Firebase
* Java
### Front-End
* HTML5
* Android
* MaterialUI
# Usuarios
* **Administrador de Sistemas.** Poseen permisos de acceso total a la información en la base de datos de manera manual; son los encargados de registrar a los funcionarios del Viceministerio en la Base de Datos para que estos puedan atender los reclamos de los clientes. Este papel, se lo conocerá explicitamente como Administrador de Sistemas a lo largo del proyecto, y es la entidad con menos limitaciones de acceso y control dentro del sistema.

* **Atención al Cliente.** Poseen permisos de acceso total a la información en la base de datos, además de la capacidad de añadir, actualizar, eliminar datos. Asimismo, pueden validar reclamos e interactuar con las personas que lo requieran. Este rol, se lo considerará como el administrador dentro de la aplicación; siendo que es el usuario de la aplicación con mayor permiso y con registro, estando únicamente por debajo del Administrador de Sistemas.

* **Consumidores.** A diferencia de los administradores, sólo pueden acceder a información pública o propia, pero nunca de terceros. Como data propia, manejan su registro de reclamos y los datos solicitados al realizar la denuncia. 

# Base de Datos
## Introducción
Las bases de datos NoSQL o No Relacionales, están diseñadas para modelos de datos específicos con esquemas flexibles y son son ampliamente reconocidas porque su fácil desarrollo y capacidad de rendimiento escalable. Este tipo, no necesita normalizar o separar tablas con restricciones de claves primarias y externas como lo hace una base de datos relacional; sino, almacena la información en documentos JSON. Con ello, cada elemento se almacena como un atributo de un archivo optimizado. En cuanto a la data almacenada, puede variar de tipo clave-valor, gráficos, memoria, búsqueda o, JSONs; manera que FireBase RealTime DataBase implementa. EN este contexto, su uso está altamente recomendado para catálogos, perfiles de usuario, sistemas de administración de contenido, etc. Para el proyecto, se empleará este servicio de FireBase para compilar la aplicación con Android SDK y que todos los clientes compartan una instancia a tiempo real en la base de datos.
## Diagrama de Base de Datos
![dbb](https://user-images.githubusercontent.com/49009615/101075228-7e8a2200-3580-11eb-9719-436dc9a8e647.jpg)
# Diagramas de Secuencia
## Introducción
Los diagramas de secuencia UML son presentaciones bidimesionales que representan al tiempo en relación con los objetos. El tiempo avanza desde la parte superior del diagrama hacia la inferior, exponiendo una serie de mensajes. Mientras que, los objetos, se muestran en un orden irrelevante. Así, se asocia una línea de vida y focos de control que indiquen el itnervalo de tiempo de existencia de los objetos y los periodos de ejecución de una operación. Dicho de otra forma, se compone de cuatro elementos: Objetos, línea de vida, focos de control y mensajes.

## Reclamo de Consumidor
![sec1](https://user-images.githubusercontent.com/49009615/101069532-e6d50580-3578-11eb-98a2-d6bfe9d119c8.jpg)
## Ingreso como Funcionario
![sec2](https://user-images.githubusercontent.com/49009615/101069539-e89ec900-3578-11eb-83f1-2964b756afc0.jpg)
## Actualización de Producto del Subsidio
![sec3](https://user-images.githubusercontent.com/49009615/101069550-eb99b980-3578-11eb-8923-12aa0102b552.jpg)

