# Introducción
Los mockups son un modelo de la interfaz gráfica que da a conocer el diseño de las pantallas de la aplicación. En estos, se puede mostrar como los usuarios proceden entre pantallas mostrando la respuesta del sistema que se espera programar. Para ello, se empleó la herramienta de Framer X que basa sus diseños en React.js. <br>
Secuencia de activities: https://rb.gy/dr63od
# Interfaz de Consumidor
Según es requerido por el cliente, la aplicación ha de encontrarse disponible para cualquier boliviano o boliviana que disponga de un dispositivo Android con acceso a internet para descargas desde la PlayStore.
## Activities
### ➣ Splash Screen
> _acceso Directo_

![11](https://user-images.githubusercontent.com/49009615/99662317-d898cc80-2a43-11eb-9b68-cfba269439fc.png)
### ➣ Menú Principal de Consumidor
> _SplashScreen -> Menú_

![12](https://user-images.githubusercontent.com/49009615/99662325-da629000-2a43-11eb-865b-3036e44eb035.png)
### ➣ Registro para Realizar un Reclamo
> _SplashScreen -> Menú -> Click en Reclamos_

![13](https://user-images.githubusercontent.com/49009615/99662327-dafb2680-2a43-11eb-8d13-e976f13a7b3d.png)
### ➣ Descripción del Reclamo
> _SplashScreen -> Menú -> Reclamos -> Click en Siguiente_

![14](https://user-images.githubusercontent.com/49009615/99662329-dafb2680-2a43-11eb-8122-d0eec3c4c0e4.png)
### ➣ Productos del Subsido
> _SplashScreen -> Menú -> Click en Subsidio_

![15](https://user-images.githubusercontent.com/49009615/99662331-db93bd00-2a43-11eb-8e37-fda53b2bb65c.png)
### ➣ Información de Contacto
> _SplashScreen -> Menú -> Click en Contacto_

![16](https://user-images.githubusercontent.com/49009615/99662333-dc2c5380-2a43-11eb-87bb-35f17bb77886.png)
### ➣ Información de Normativa
> _SplashScreen -> Menú -> Click en Normativa_

![17](https://user-images.githubusercontent.com/49009615/99662334-dc2c5380-2a43-11eb-9a5e-6b3ecead7f48.png)
### ➣ Descripción de Normativas
> _SplashScreen -> Menú -> Normativa -> Click en cualquier Normativa_

![18](https://user-images.githubusercontent.com/49009615/99662335-dcc4ea00-2a43-11eb-96cc-f7af05f0e112.png)
### ➣ Configuraciones
> _SplashScreen -> Menú -> Click en Tuerca_

![19](https://user-images.githubusercontent.com/49009615/99662338-dcc4ea00-2a43-11eb-969e-96c4db6705f8.png)
### ➣ Historial de Reclamos del Consumidor
> _SplashScreen -> Menú -> Configuraciones -> Click en Historial de Reclamos_

![110](https://user-images.githubusercontent.com/49009615/99662356-e0587100-2a43-11eb-9e55-64688fdc136b.png)

# Interfaz de Funcionario de Atención al Cliente
Tal y como se requiere por el cliente, para el manejo de la aplicación es imprescindible una interfaz gráfica de fácil acceso para los funcionarios del Viceministerio de Defensa de los Derechos del Usuario y Consumidor. 
## Activities
### ➣ Acceder a Cuenta como Funcionario
> _SplashScreen -> Menú -> Configuraciones -> Click en Admin_

![21](https://user-images.githubusercontent.com/49009615/99662339-dd5d8080-2a43-11eb-8d0b-81d5f8135a68.png)
### ➣ Menú Principal como Funcionario
> _SplashScreen -> Menú -> Configuraciones -> Registro de Admin -> Click en Acceder_

![22](https://user-images.githubusercontent.com/49009615/99662341-dd5d8080-2a43-11eb-8d17-f390757d3aac.png)
### ➣ Lista de Reclamos de Usuarios
> _SplashScreen -> Menú -> Configuraciones -> Registro de Admin -> Menú Administración -> Click en Ver Reclamos_

![23](https://user-images.githubusercontent.com/49009615/99662342-ddf61700-2a43-11eb-9493-d356308d91dc.png)
### ➣ Información del Reclamo
> _SplashScreen -> Menú -> Configuraciones -> Registro de Admin -> Menú Administración -> Reclamos -> Click en Un Reclamo_

![24](https://user-images.githubusercontent.com/49009615/99662345-ddf61700-2a43-11eb-9eb0-2e8dab824bcf.png)
### ➣ Atención del Reclamo
> _SplashScreen -> Menú -> Configuraciones -> Registro de Admin -> Menú Administración -> Reclamos -> Reclamo -> Click en Atender_

![25](https://user-images.githubusercontent.com/49009615/99662347-de8ead80-2a43-11eb-8e66-5ce369852b98.png)
### ➣ Añadir un Producto al Subsido
> _SplashScreen -> Menú -> Configuraciones -> Registro de Admin -> Menú Administración -> Click en Añadir Producto Subsidio_

![26](https://user-images.githubusercontent.com/49009615/99662350-df274400-2a43-11eb-8b4f-51b2a80dc666.png)
### ➣ Listado de Productos del Subsidio
> _SplashScreen -> Menú -> Configuraciones -> Registro de Admin -> Menú Administración -> Click en Modificar Producto Subsidio_

![27](https://user-images.githubusercontent.com/49009615/99662352-dfbfda80-2a43-11eb-876e-cdf9e7760a0e.png)
### ➣ Modificar o Borrar un Producto del Subsidio
> _SplashScreen -> Menú -> Configuraciones -> Registro de Admin -> Menú Administración -> Modificar Producto Subsidio -> Click en un Producto_

![28](https://user-images.githubusercontent.com/49009615/99662353-dfbfda80-2a43-11eb-9ede-d19f6fc100ce.png)

# Apoyo en Front-End
Gracias a la Barra de Navegación de Android, la interfaz del proyecto no precisa de tener un botón para retornar a la pantalla anterior; es decir, la programación debe orientarse a conectar dicha barra con el programa. Asimismo, cabe resaltar que al finalizar muchas acciones tanto en el modo consumidor como funcionario, se espera que el usuario sea notificado por el proceso y retorne a su respectivo Menú. Sin embargo, es claro que existen otros contextos en los que el actuador será redirigido a la pantalla anterior por el mismo sistema. Dichas aclaraciones toman incapie al probar el flujo de activies en Framer ya que la plataforma de diseño que al no contar con la Navigation Bar, retorna a una pantalla que permita seguir experimentando con el flujo. Por otra parte, la aplicación cuenta con botones que redirigen la atención fuera de la plataforma; esto se lo puede ver mayormente en las pantallas de contacto que abren interfaces de llamadas, mapas, correos y web independientes al programa, por ello, dentro del flujo presentado por Framer, estas se encuentran limitadas.



 