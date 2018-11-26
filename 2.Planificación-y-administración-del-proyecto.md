Estructura Raid 5
	La estructura utilizada para almacenar datos es Raid 5 el cual consiste en crear de 3 a 4 discos donde se guardaran los binarios de los archivos, estos se descomponen en archivos binarios con bits de paridad en cada uno para así si algún disco se daña los otros hagan XOR entre ellos y vuelvan a crear el disco dañado, luego cuando se quiera crear de nuevo el archivo una función unirá a lo binarios. En nuestro caso, por ciertos problemas encontrados, los cuales no se pudieron solucionar, el Raid se implementa en 3 discos.

Servidor y controlador
	Para esta parte se creará una conexión entre un servidor que actúa como controlador de los discos que a su vez se va conectar a los discos de Raid a manera de base de datos NoSQL y una vez tenga estos archivos en su nube los enviará al cliente para que este los una y pueda reproducir el video a modo de Streaming, además, el servidor se encargará de configurar la metadata que el usuario quiera subir para cada uno de sus videos.

Interfaz y Streaming
	La interfaz es sencilla solo cuenta con botones para elegir el video, reproducirlo, adelantarlo o retrasarlo y detenerlo, también como se mencionó anteriormente se reproduce con streaming.
