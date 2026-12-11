## 1. Resguardo y Restauración de Base de Datos

Lo que comprendí sobre este tema es que se trata de tener un plan de emergencia para nuestra información. El resguardo consiste en exportar y guardar una copia exacta de todos los datos que tenemos almacenados en un servidor o dispositivo externo. Esto es vital porque la tecnología falla: un servidor se puede caer, puede entrar un virus o alguien puede ejecutar un comando equivocado y borrar registros importantes. Tener ese respaldo nos da la tranquilidad de que nuestra información está a salvo fuera de peligro.

Por su parte, la restauración es el proceso inverso: tomar ese archivo de respaldo que guardamos previamente y volver a cargarlo en el sistema cuando ocurre una falla grave. De esta manera, podemos regresar la base de datos al estado exacto en el que estaba antes del incidente, evitando tener que empezar desde cero y logrando que la aplicación o el sitio web vuelvan a estar operativos en el menor tiempo posible.

## 2. Seguridad en CMS

Respecto a la seguridad en los gestores de contenido (CMS), entendí que aunque estas plataformas nos facilitan mucho la vida para crear y administrar sitios web rápidamente, también tienen riesgos importantes. Al ser sistemas de código abierto o muy utilizados a nivel mundial, los atacantes constantemente buscan vulnerabilidades en su estructura o en los complementos de terceros para intentar tomar el control de los sitios, robar bases de datos o redirigir a los usuarios a páginas maliciosas.

Para evitar estos problemas, es fundamental aplicar varias capas de protección y no confiarse de la configuración que viene por defecto. Esto incluye actualizar periódicamente el núcleo del CMS y sus extensiones, limitar los intentos de inicio de sesión para frenar ataques de fuerza bruta, utilizar certificados SSL y asignar roles específicos a cada usuario para que nadie tenga más privilegios de los que realmente necesita en su trabajo diario.

## 3. Tablas y Llaves Foráneas

En este último tema aprendí cómo se estructura y se conecta la información dentro de una base de datos relacional para que funcione de manera eficiente. Las tablas actúan como contenedores independientes donde agrupamos datos de un mismo tipo mediante filas y columnas; por ejemplo, en una tienda virtual tendríamos una tabla exclusiva para los clientes y otra distinta para los pedidos que realizan, logrando así que todo esté bien clasificado.

Las llaves foráneas son el mecanismo que permite relacionar esas tablas entre sí sin necesidad de repetir información innecesariamente. En lugar de volver a escribir todos los datos del cliente cada vez que hace una compra, simplemente colocamos su código identificador en la tabla de pedidos. Así se crea un vínculo directo que garantiza la integridad de los datos, facilita las consultas y evita que queden registros huérfanos o inconsistentes en el sistema.