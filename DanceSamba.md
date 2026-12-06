# DockerLabs – DanceSamba

> **Nota sobre la elaboración:** He utilizado ChatGPT únicamente para mejorar la maquetación y la presentación de este documento Markdown. Las capturas de pantalla y los textos originales son míos, y la resolución de la práctica la he realizado yo.

## 1. Descarga y despliegue de la máquina

Descargo el ZIP de la máquina desde DockerLabs.

![Descarga de DanceSamba](capturas/pagina-01-captura-01.png)

Descomprimo el archivo, doy permisos de ejecución a `auto_deploy.sh` y ejecuto el script para desplegar la máquina.

![Descompresión y despliegue de la máquina](capturas/pagina-01-captura-02.png)
![Ejecución del script de despliegue](capturas/pagina-01-captura-03.png)

## 2. Reconocimiento de puertos y servicios

Escaneo el equipo con un primer escaneo más sencillo para identificar los puertos abiertos. Después, realizo otro más exhaustivo para obtener información sobre los servicios que se ejecutan en esos puertos.

![Escaneo inicial y detección de servicios](capturas/pagina-02-captura-01.png)
![Escaneo detallado de los servicios](capturas/pagina-02-captura-02.png)

Veo que el equipo tiene un servicio FTP activo, así que pruebo a entrar con el usuario anónimo. Consigo acceder, por lo que descargo el archivo disponible y lo leo desde mi equipo.

![Acceso anónimo al FTP y descarga de nota.txt](capturas/pagina-03-captura-01.png)
![Contenido del archivo nota.txt](capturas/pagina-03-captura-02.png)

## 3. Acceso mediante SMB

Compruebo si la contraseña `donald` sirve para conectarme por SSH con el usuario `macarena`, pero no tengo éxito.

![Intento de conexión SSH con macarena](capturas/pagina-03-captura-03.png)

A continuación, compruebo si las credenciales son válidas para SMB y veo que sí funcionan.

![Validación de las credenciales mediante SMB](capturas/pagina-03-captura-04.png)

Listo los recursos compartidos de `macarena` y veo que la carpeta `macarena` tiene permisos de lectura y escritura.

![Listado de recursos compartidos y permisos](capturas/pagina-03-captura-05.png)

Pruebo a conectarme por SMB con esas credenciales y consigo acceder a lo que parece ser el directorio personal del usuario `macarena`.

![Acceso al recurso compartido de macarena](capturas/pagina-04-captura-01.png)

## 4. Obtención y configuración de una clave SSH

Descargo el archivo `users.txt` y veo que contiene un hash MD5.

![Descarga y contenido de users.txt](capturas/pagina-04-captura-02.png)

Creo una clave SSH para poder subirla al directorio de `macarena` mediante SMB y así conectarme por SSH.

![Generación de la clave SSH](capturas/pagina-04-captura-03.png)

Le cambio el nombre al archivo de clave pública y ajusto sus permisos.

![Cambio de nombre y permisos de la clave](capturas/pagina-04-captura-04.png)

Subo la clave a la carpeta `.ssh` de `macarena`.

![Subida de authorized_keys mediante SMB](capturas/pagina-05-captura-01.png)

Pruebo a acceder mediante SSH y ahora sí consigo entrar.

![Conexión SSH correcta como macarena](capturas/pagina-05-captura-02.png)

## 5. Enumeración y búsqueda de información

Compruebo los usuarios para preparar la escalada de privilegios y veo que sólo aparecen `macarena` y `root`.

![Enumeración de usuarios con shell](capturas/pagina-05-captura-03.png)

Accedo al directorio personal de `macarena` y veo que hay una carpeta llamada `secret` con un hash. El hash está codificado en Base32; lo decodifico y obtengo otro valor en Base64 que contiene una contraseña.

![Localización y decodificación del hash en secret](capturas/pagina-05-captura-04.png)

Pruebo a autenticarme como `root` con esa contraseña, pero no lo consigo.

![Intento fallido de autenticación como root](capturas/pagina-05-captura-05.png)

Al revisar los privilegios de `macarena`, veo que la contraseña obtenida corresponde a ese usuario y que dispone de un privilegio de `sudo`.

![Privilegios sudo del usuario macarena](capturas/pagina-06-captura-01.png)

## 6. Escalada de privilegios y obtención de la flag

Ejecuto `sudo file -f` para consultar el archivo `/opt/password.txt`, al que sólo puede acceder `root`.

![Consulta de /opt/password.txt mediante sudo](capturas/pagina-06-captura-02.png)

Veo que la contraseña es `rooteable2`, así que pruebo a acceder con esas credenciales y consigo entrar como `root`. Voy al directorio personal y, al leer el archivo `true_root.txt`, obtengo la flag de root y doy por terminada la máquina.

![Acceso como root y obtención de la flag](capturas/pagina-06-captura-03.png)

---

**Práctica finalizada.**
