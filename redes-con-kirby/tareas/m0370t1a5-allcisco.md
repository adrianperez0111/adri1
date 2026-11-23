# 🥸 M0370T1A5-allCisco

<figure><img src="../../.gitbook/assets/image (5).png" alt=""><figcaption></figcaption></figure>

### 1. Incidencias tenidas durante el proceso de configuración

Durante la práctica tuve varios problemas con las conexiones entre los routers porque faltaban algunas rutas para que los paquetes pudieran llegar a su destino y volver. Lo solucioné añadiendo rutas estáticas y también configuré RIP versión 2.

Otro problema fue que el servidor de casa tenía una IP automática 169.254.x.x porque no estaba recibiendo una dirección por DHCP. Lo solucioné poniéndole una IP fija, 192.168.0.102.

También tuve problemas para acceder a la web desde la empresa. Configuré el Port Forwarding y tuve que añadir una ruta de retorno en Router0 hacia la red de la empresa.

Al final conseguí acceder a la web tanto por la IP como por el dominio www.casa.es.

<figure><img src="../../.gitbook/assets/04_Incidencia_servidor_APIPA.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/03_Rutas_Router0.png" alt=""><figcaption></figcaption></figure>

### 2. ¿Por qué no podemos acceder a la web del servidor de casa desde el ISP o la empresa? ¿Qué tenemos que configurar para poder hacerlo?

Porque el servidor de casa tiene una IP privada, 192.168.0.102, y está detrás del router doméstico. Desde fuera no podemos acceder directamente a esa dirección.

Para solucionarlo configuré el **Port Forwarding** en el router de casa, redirigiendo el puerto TCP 80 hacia 192.168.0.102.

Así, cuando desde la empresa entramos a http://13.0.0.2, el router manda la petición al servidor de casa y podemos ver su página web. También necesitamos tener las rutas bien configuradas para que la respuesta pueda volver.

<figure><img src="../../.gitbook/assets/07_Port_Forwarding.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/08_Web_casa_desde_empresa_IP.png" alt=""><figcaption></figcaption></figure>

### 3. ¿Cómo o qué detalle nos indica la conexión del router del proveedor de servicios con el home router de casa?

La conexión se hace desde Router1, que simula el proveedor de Internet, hasta el puerto Internet o WAN del router de casa.

Esto nos indica que estamos conectando dos redes diferentes. La parte WAN utiliza la red 13.0.0.0/8, mientras que dentro de casa utilizamos 192.168.0.0/24.

El router doméstico utiliza NAT para que los dispositivos de casa puedan comunicarse con las redes exteriores usando su IP WAN.

### 4. ¿Cómo se lleva a cabo internamente la resolución del dominio y la descarga del HTML desde la perspectiva del cliente (navegador) y del DNS?

Cuando escribimos www.casa.es en el navegador, el ordenador necesita averiguar a qué dirección IP corresponde ese nombre.

Para ello pregunta al servidor DNS 8.8.8.8, que busca el dominio en sus registros y devuelve la IP 13.0.0.2.

Después el navegador se conecta a esa dirección mediante HTTP, utilizando el puerto TCP 80.

El router de casa recibe la petición y la redirige al servidor 192.168.0.102 gracias al Port Forwarding.

Por último, el servidor envía el archivo HTML y el navegador lo interpreta para mostrar la página web.

<figure><img src="../../.gitbook/assets/09_Web_casa_desde_empresa_DNS.png" alt=""><figcaption></figcaption></figure>



### 5. Cambia los DNS de los servidores y haz que todos apunten al server de Google 8.8.8.8

He cambiado la configuración DNS de los servidores para que todos utilicen la dirección 8.8.8.8.

También configuré un registro en el servidor DNS de Google que relaciona el dominio www.casa.es con la dirección 13.0.0.2.

Para comprobarlo entramos desde el PC de la empresa a http://www.casa.es y conseguimos abrir la página web correctamente.

#### a. ¿Cómo se lleva a cabo la resolución del dominio a nivel del DNS?

El DNS funciona como una especie de agenda donde se relacionan los nombres de las páginas con sus direcciones IP.

Cuando el ordenador pregunta por www.casa.es, el servidor DNS 8.8.8.8 busca el registro de tipo A que hemos configurado y devuelve la dirección 13.0.0.2.

De esta manera podemos utilizar el nombre de la página sin tener que recordar su dirección IP.

En nuestro caso no necesita consultar otros servidores porque ya tiene el registro guardado.

<figure><img src="../../.gitbook/assets/servidor_google_dns.png" alt=""><figcaption></figcaption></figure>

### 6. Analiza la siguiente situación: Imagina que al escenario que hemos configurado LAN-WAN-HOMELAN añadimos una sucursal de la empresa (LAN) y queremos que utilice la misma dirección IP de red: 192.168.1.0/24. Dicha sucursal está también conectada al ISP.

#### a. ¿Podemos utilizar la misma dirección IP de red en la sucursal nueva y en la red de la empresa? Ten en cuenta lo que sucede en la realidad y lo que tenemos configurado en Cisco.

En la realidad sí se pueden utilizar las mismas direcciones IP privadas en redes diferentes, siempre que estén separadas, como ocurre en muchas casas.

El problema aparece si queremos comunicar directamente esas dos redes mediante routers, porque ambas tendrían la misma dirección 192.168.1.0/24 y sería difícil saber a cuál enviar los paquetes.

En nuestro ejercicio de Cisco, con el enrutamiento que hemos configurado, tendríamos problemas porque las redes se solaparían.

La solución más sencilla sería utilizar otra red para la sucursal, por ejemplo 192.168.2.0/24. También existen soluciones utilizando NAT, pero son más complicadas.

### 7. En relación a los puertos lógicos:

#### a. ¿Cómo se clasifican dichos puertos y por qué (su uso)?

Los puertos lógicos sirven para identificar a qué programa o servicio van dirigidos los datos dentro de un dispositivo.

Se clasifican en tres grupos:

* **Puertos bien conocidos (0–1023):** se utilizan para servicios habituales, como HTTP, FTP o DNS.
* **Puertos registrados (1024–49151):** se utilizan para otras aplicaciones y servicios, como MySQL.
* **Puertos dinámicos o privados (49152–65535):** se utilizan normalmente para conexiones temporales que crean los dispositivos.

Esta clasificación ayuda a organizar las comunicaciones y a identificar los diferentes servicios de la red.

### 8. Dime los puertos que se utilizan para los siguientes servicios y qué hacen cada uno de ellos:

**d. FTP — TCP 20 y 21**

Sirve para transferir archivos entre dispositivos. El puerto 21 se utiliza para controlar la conexión y el 20 se utiliza para los datos en el modo activo tradicional.

**e. SSH — TCP 22**

Permite conectarnos y controlar otro equipo de forma remota y segura, porque la comunicación va cifrada.

**f. DNS — UDP y TCP 53**

Se utiliza para traducir nombres de dominio, como www.casa.es, a direcciones IP. Normalmente utiliza UDP, aunque también puede utilizar TCP.

**g. HTML — HTTP TCP 80 / HTTPS TCP 443**

Se utiliza para acceder a páginas web. HTTP utiliza el puerto 80 y HTTPS el 443, que permite una comunicación cifrada. HTML es el lenguaje con el que se crea el contenido de la página.

**h. MySQL — TCP 3306**

Se utiliza para conectarse a una base de datos MySQL y poder consultar, guardar o modificar información.

**i. Portainer — TCP 9443 y 9000**

Es una herramienta que permite administrar contenedores Docker desde una página web. El puerto 9443 se utiliza para HTTPS y el 9000 para el acceso HTTP tradicional.

**j. SMTP — TCP 25, 587 y 465**

Sirve para enviar correos electrónicos. El 25 se utiliza principalmente entre servidores y el 587 para enviar correos desde clientes. El 465 se utiliza con TLS implícito.

**k. POP3 — TCP 110 y 995**

Sirve para descargar los correos electrónicos desde un servidor. El puerto 995 utiliza una conexión cifrada.

**l. IMAP — TCP 143 y 993**

Permite consultar y sincronizar el correo electrónico sin tener que descargarlo todo. El puerto 993 utiliza una conexión cifrada.

**m. DHCP — UDP 67 y 68**

Sirve para asignar automáticamente las direcciones IP, la máscara de red, la puerta de enlace y el DNS a los dispositivos.

**n. VNC — TCP 5900**

Permite controlar otro ordenador a distancia viendo su escritorio, como si estuviéramos delante de él.

**o. LDAP — TCP/UDP 389 y TCP 636**

Se utiliza para consultar información de usuarios y grupos en un servicio de directorio. El puerto 636 se usa normalmente para conexiones cifradas mediante LDAPS.

**p. OpenVPN — UDP 1194**

Sirve para crear conexiones VPN seguras, permitiendo conectarnos a una red privada a través de Internet.

**q. WireGuard — UDP 51820**

También se utiliza para crear VPN seguras. Es una alternativa más moderna y sencilla de configurar. El puerto 51820 es el predeterminado habitual.

**r. NTP — UDP 123**

Sirve para sincronizar la fecha y la hora de los ordenadores y otros dispositivos de la red.
