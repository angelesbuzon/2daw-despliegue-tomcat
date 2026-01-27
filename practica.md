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

## 05 y 06. Creación y modificación de server.xml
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
## 07. Lógica e interfaz de calculadora
Basándome en los archivos `.java` y `.jsp` proporcionados por el profesor, añado tres funciones sencillas más a la calculadora. De momento no hago cambios en el `.jsp`.

```java
// CalculadoraServlet.java
double r;
switch (op) {
    case "suma": r = a + b; break;
    case "resta": r = a - b; break;
    case "multiplicacion": r = a * b; break;
    case "division": r = a / b; break;
    case "modulo": r = a % b; break;
    default:
        out.print("{\"ok\":false,\"message\":\"Operación no válida.\"}");
        return;
}
```

## 08. Creación de web.xml y generación del .war
Copio el `web.xml` del profesor. Luego en la terminal me voy a `/proyecto`, donde está el `pom.xml`, y ejecuto `mvn clean package`. Me salen los siguientes errores:

```bash
[INFO] Scanning for projects...
[ERROR] [ERROR] Some problems were encountered while processing the POMs:
[FATAL] Non-parseable POM /home/usua5pc5/ASIGNATURAS/despliegue/2daw-despliegue-tomcat/proyecto/pom.xml: only whitespace content allowed before start tag and not \u200b (position: START_DOCUMENT seen ...- Empaquetar la aplicaci\uf3n como WAR para desplegar en Tomcat\u200b\n-->\u200b... @7:5)  @ line 7, column 5
 @ 
[ERROR] The build could not read 1 project -> [Help 1]
[ERROR]   
[ERROR]   The project  (/home/usua5pc5/ASIGNATURAS/despliegue/2daw-despliegue-tomcat/proyecto/pom.xml) has 1 error
[ERROR]     Non-parseable POM /home/usua5pc5/ASIGNATURAS/despliegue/2daw-despliegue-tomcat/proyecto/pom.xml: only whitespace content allowed before start tag and not \u200b (position: START_DOCUMENT seen ...- Empaquetar la aplicaci\uf3n como WAR para desplegar en Tomcat\u200b\n-->\u200b... @7:5)  @ line 7, column 5 -> [Help 2]
[ERROR] 
[ERROR] To see the full stack trace of the errors, re-run Maven with the -e switch.
[ERROR] Re-run Maven using the -X switch to enable full debug logging.
[ERROR] 
[ERROR] For more information about the errors and possible solutions, please read the following articles:
[ERROR] [Help 1] http://cwiki.apache.org/confluence/display/MAVEN/ProjectBuildingException
[ERROR] [Help 2] http://cwiki.apache.org/confluence/display/MAVEN/ModelParseException
```
Gracias a Google Gemini, descubro que estos errores se deben a caracteres invisibles que se han insertado al copiar directamente del PDF.

Cuando arreglo eso, ya sí intenta compilar. Entonces me sale al final del todo lo siguiente:
```bash
[INFO] Changes detected - recompiling the module!
[INFO] Compiling 1 source file to /home/usua5pc5/ASIGNATURAS/despliegue/2daw-despliegue-tomcat/proyecto/target/classes
[INFO] -------------------------------------------------------------
[ERROR] COMPILATION ERROR : 
[INFO] -------------------------------------------------------------
[ERROR] Source option 5 is no longer supported. Use 7 or later.
[ERROR] Target option 5 is no longer supported. Use 7 or later.
[INFO] 2 errors 
[INFO] -------------------------------------------------------------
[INFO] ------------------------------------------------------------------------
[INFO] BUILD FAILURE
[INFO] ------------------------------------------------------------------------
[INFO] Total time:  13.790 s
[INFO] Finished at: 2026-01-27T12:51:42+01:00
[INFO] ------------------------------------------------------------------------
[ERROR] Failed to execute goal org.apache.maven.plugins:maven-compiler-plugin:3.1:compile (default-compile) on project calculadora: Compilation failure: Compilation failure: 
[ERROR] Source option 5 is no longer supported. Use 7 or later.
[ERROR] Target option 5 is no longer supported. Use 7 or later.
[ERROR] -> [Help 1]
[ERROR] 
[ERROR] To see the full stack trace of the errors, re-run Maven with the -e switch.
[ERROR] Re-run Maven using the -X switch to enable full debug logging.
[ERROR] 
[ERROR] For more information about the errors and possible solutions, please read the following articles:
[ERROR] [Help 1] http://cwiki.apache.org/confluence/display/MAVEN/MojoFailureException
```
También gracias a Gemini, acabo descubriendo que las etiquetas `<properties>` no estaban correctamente definidas en el `pom.xml`. Pongo lo siguiente:
```xml
<properties>
    <maven.compiler.source>17</maven.compiler.source>
    <maven.compiler.target>17</maven.compiler.target>
    <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
</properties>
```

Y entonces ya sí se compila en la terminal:
```bash
[INFO] Packaging webapp
[INFO] Assembling webapp [calculadora] in [/home/usua5pc5/ASIGNATURAS/despliegue/2daw-despliegue-tomcat/proyecto/target/calculadora]
[INFO] Processing war project
[INFO] Copying webapp resources [/home/usua5pc5/ASIGNATURAS/despliegue/2daw-despliegue-tomcat/proyecto/src/main/webapp]
[INFO] Building war: /home/usua5pc5/ASIGNATURAS/despliegue/2daw-despliegue-tomcat/proyecto/target/calculadora.war
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time:  10.268 s
[INFO] Finished at: 2026-01-27T13:00:33+01:00
[INFO] ------------------------------------------------------------------------
```

Y se ha creado la carpeta `target` con sus archivos:

![alt text](img/8_carpetatarget.png)

--

[Falta comprobar acceso por HTTPS al final del paso 8, fijarme en proyecto del profe en Discord]


## 09. Creación de roles
Añado `tomcat-users.xml`.