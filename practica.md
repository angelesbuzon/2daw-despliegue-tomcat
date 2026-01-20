# Práctica Tema 3 - Tomcat
2DAW - Despliegue de Aplicaciones Web - M.ª Ángeles Buzón Campaña

## 00. Preparación

```bash
## Levantar Docker. -d hace que se ejecute en segundo plano y podamos hacer otras cosas en la misma terminal, --build lo reconstruye desde cero cero
sudo docker compose up

## Antes de cambiar cosas en el servidor, apagarlo (y cuando acabemos volver a levantarlo)
sudo docker compose down
``` 

## 01. Creación de docker-compose
Intento levantar el contenedor en `proyecto/src/main` y parece crearse bien.

![alt text](img/01_terminal1.png)
![alt text](img/01_terminal2.png)

## 02. Generación de certificados
Intento generar los certificados con el mismo comando que en una práctica anterior, solo que hay que cambiar un poco la ruta indicada para que no dé error:
```bash
openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout selfsigned.key -out selfsigned.crt -subj "/CN=localhost" -addext "subjectAltName=DNS:localhost,IP:127.0.0.1"
```

La terminal no da error, y se crean los archivos.

![alt text](img/02_terminalcerts.png)
![alt text](img/02_archivoscreados.png)


Luego, para copiar en el contenedor los certificados generados, modifico el .yml con lo siguiente:
```bash
services:
  tomcat:
    image: tomcat:10.1
    container_name: tomcat_t3
    ports:
      - "8080:8080"
      - "8443:8443"
    restart: unless-stopped
    # ESTO:
    volumes:
      - ./certs:/usr/local/tomcat/certs
```

Y consigo levantar el contenedor, y al acceder a `localhost:8080` obtengo el error 404, que según el profesor es normal en este punto porque aún no hemos terminado de configurar cosas.

![alt text](img/02_errorpuerto.png)

Aunque en la ficha ponga lo de comprobar el acceso por `https`, el profesor confirma que en realidad no se puede hacer hasta completar el paso 5.

## 03. Instalación de Maven
Instalo los paquetes a través de la terminal y, al comprobar la instalación con `mvn --version`, todo parece correcto.

![alt text](img/03_maven.png)

## 04. Creación de pom.xml
Creo el archivo `pom.xml` en la raíz de `proyecto` tal como se indica en la ficha.

Tanto mi primera instalación de Maven (paso anterior) como los software `java` y `javac` de mi equipo (imágenes de abajo) usan la versión 10.x de Java:

![alt text](img/04_javajavac.png)

Para seguir la recomendación docente y usar la versión 17, instalo `openjdk-17-jdk`. Si vuelvo a introducir los comandos de versión, se puede ver que ahora se está usando la versión 17.x:

![alt text](img/04_javajavac2.png)

## 05. Creación de server.xml
Como indica la ficha, pruebo el siguiente comando:
```bash
sudo docker cp tomcat_t3:/usr/local/tomcat/conf/server.xml ./server.xml
```

Pero me da el error `Error response from daemon: No such container: tomcat_t3`. El profesor me hace ver que el problema era simplemente que tenía que tener el contenedor levantado :) Entonces ya sí.
![alt text](img/05_copy.png)

En el archivo `src/main/server.xml` creado, descomento el bloque de certificados y lo sustituyo por el indicado en la ficha, cambiando la ruta a la que sería la correspondiente en el contenedor. VSCode me avisa de que tengo que hacer el cambio en el archivo con permisos de admin y me ayuda a hacerlo.

```xml
<Connector port="8443" protocol="org.apache.coyote.http11.Http11NioProtocol"
               maxThreads="150" SSLEnabled="true"
               maxParameterCount="1000"
               >
    <UpgradeProtocol className="org.apache.coyote.http2.Http2Protocol" />
    <SSLHostConfig>
        <Certificate certificateFile="/usr/local/tomcat/certs/selfsigned.crt"​
            certificateKeyFile="/usr/local/tomcat/certs/selfsigned.key"​
            type="RSA" />​
    </SSLHostConfig>
</Connector>
```

[Falta comprobar acceso por HTTPS]