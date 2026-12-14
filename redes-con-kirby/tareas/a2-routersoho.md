# 👩‍👩‍👦 A2 - RouterSOHO

| Módulo                                                                                                                                                                                                                                                                                                             | 0370 - Redes                      | M0370T2A1 |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------- | --------- |
| Ciclo                                                                                                                                                                                                                                                                                                              | ASIX                              |           |
| Nombre alumno                                                                                                                                                                                                                                                                                                      | Paula, Adrián y Sheila            |           |
| RA3. Administra commutadors establint opcions de configuració per a la seva integració a la xarxa.RA4. Administra les funcions bàsiques d’un encaminador (router) establint opcions de configuració per a la seva integració a la xarxa.RA5. Configura xarxes locals virtuals identificant-ne el camp d’aplicació. |                                   |           |
| DEDICACIÓN                                                                                                                                                                                                                                                                                                         | 2 horas                           |           |
| REFERENCIA                                                                                                                                                                                                                                                                                                         | Recursos de campus y bibliografía |           |
| Actividad                                                                                                                                                                                                                                                                                                          | En parejas                        |           |
| Entrega                                                                                                                                                                                                                                                                                                            | PPT + Informe en Gitbook          |           |

**Objetivo**

Configurar un router físico:

* Abrir puertos.
* Habilitar accesos utilizando las MAC de los dispositivos.
* Aplicar seguridad en la Wifi.
* Configurar el DNS y el DHCP – si quiero modificar el DNS y que sea 1.1.1.1 qué hago?

**Entrega**

Se revisa la parte práctica en clase.

**Parte Práctica \[5p]**

#### Configura el router que te brindamos de manera que proporcione conexión a la red a dos PC y dos móviles. Para ello:

**Configuración general \[1p]:**

1. Investiga cuál es el servidor de DNS de la red del centro. Configúra en el router el servidor DNS 1.1.1.1 o el 8.8.8.8.

Una vez dentro de la configuración del router, comprobamos los datos de conexión a la red del centro. Después, accedimos al apartado de configuración del servidor DHCP y pusimos como DNS primario el 8.8.8.8, que pertenece a Google, y como DNS secundario el 1.1.1.1, que pertenece a Cloudflare.

1. Configura el servicio de DHCP para proporcionar direcciones IP a los equipos que están conectados al router. ¿Si tengo que modificar la IP de la LAN qué hacemos?

Habilitamos el servidor DHCP para que los dispositivos que se conectaran al router recibieran una dirección IP automáticamente, sin tener que configurarla manualmente en cada dispositivo.

La configuración que utilizamos fue la siguiente:

| **Configuración**       | **Valor**               |
| ----------------------- | ----------------------- |
| Dirección IP del router | 192.168.1.1             |
| Máscara de subred       | 255.255.255.0           |
| Primera IP del DHCP     | 192.168.1.100           |
| Última IP del DHCP      | 192.168.1.199           |
| Tiempo de concesión     | 1440 minutos (24 horas) |
| Puerta de enlace        | 192.168.1.1             |
| DNS primario            | 8.8.8.8                 |
| DNS secundario          | 1.1.1.1                 |

Si queremos modificar la IP de la LAN, tenemos que entrar en la configuración de red del router, cambiar su dirección IP y adaptar el rango del DHCP a la nueva red. Una vez guardados los cambios, tendremos que acceder al router utilizando la nueva dirección IP.

<img src="../../.gitbook/assets/Pasted image 2026-12-14 11.19.29.png" alt="" height="619" width="602">

**WIFI \[1p]**:

1. **Red de invitado**: Investiga si el router dispone de 2.4GHz y 5GHz. De ser así, configura dos redes:
2. el acceso a invitado por la 2.4GHz
3. el acceso a la red por la 5GHz

Comprobamos que el modelo de router que nos dieron solamente dispone de la frecuencia de 2.4 GHz, por lo que no pudimos crear una red de 5 GHz.

Lo que hicimos fue utilizar la opción Multi-SSID, que nos permite tener varias redes inalámbricas utilizando el mismo router.

Configuramos una red llamada patata informatica y una red de invitados llamada patata informatica 2.4g. También dejamos deshabilitada la opción que permite a los invitados acceder a nuestra red local, para que estuvieran separados del resto de los dispositivos.

1. Aplica una contraseña segura para acceder a la red Wifi.

Entramos en el apartado de ajustes inalámbricos y configuramos la seguridad de la red utilizando WPA2-PSK con encriptación AES.

La contraseña que utilizamos durante la práctica fue admin1234. De esta manera, los dispositivos necesitaban introducir una contraseña para conectarse a nuestra red.

Aunque para la práctica utilizamos esa contraseña, en una situación real sería recomendable utilizar una más larga y difícil de adivinar.

1. Prueba a deshabilitar el acceso a la red wifi a uno de los PC según la MAC del mismo.

Desde el mapa de red del router pudimos ver los dispositivos que estaban conectados, junto con sus direcciones IP y MAC.

| **Dispositivo**       | **Dirección IP** |
| --------------------- | ---------------- |
| iPhone Paula          | 192.168.1.103    |
| POCO X6 Pro 5G Adrián | 192.168.1.104    |
| Shei                  | 192.168.1.105    |

Para bloquear un dispositivo concreto, podemos entrar en el apartado de control de acceso del router y añadir su dirección MAC a la lista negra. De esta manera, podemos restringir su acceso sin afectar al resto de los dispositivos conectados.

<img src="../../.gitbook/assets/Pasted image 2026-12-14 11.20.28.png" alt="" height="487" width="602">

<img src="../../.gitbook/assets/Pasted image 2026-12-14 11.20.52.png" alt="" height="521" width="602">

**Restringir acceso \[1p]**:

1. Investiga si puedes establecer restricciones de acceso a una web\
   (por ejemplo: [www.amazon.com](http://www.amazon.com/)) a uno de los dispositivos conectados.

Para hacer esto, entramos en la configuración avanzada del router y accedimos al apartado de control parental.

Habilitamos el control parental y la restricción de contenido, seleccionamos la opción de lista negra y añadimos la palabra «amazon» como palabra clave.

Para aplicar esta restricción a un dispositivo concreto, tendríamos que añadirlo utilizando su dirección MAC. Esto nos permite restringir determinadas páginas web sin tener que bloquear completamente el acceso a Internet.

**Apertura del puerto 80 en el firewall del router \[2p]:**

1. Copia el siguiente código html y crea una página web\
   llamada «index.html». O se lo pides a la IA.
2. Modifica el título o title y las etiquetas de título y de párrafopara personalizarlo.
3. Utiliza el XAMPP como servidor web en un PC del aula

Para esta parte de la práctica creamos una página web personalizada llamada Patata Informática, en la que añadimos un mensaje de bienvenida, un botón y nuestros nombres en la parte inferior.

Utilizamos XAMPP para alojar la página web en el ordenador del aula. Para ello, colocamos el archivo index.html dentro de la carpeta htdocs\patataInformatica de XAMPP e iniciamos el servicio Apache, que es el encargado de hacer funcionar nuestro servidor web.

Después, accedimos a la página desde el navegador para comprobar que funcionaba correctamente.

1. Habilita el acceso desde otro equipo (por ejemplo un móvil) a la\
   página creada.

Para comprobar que podíamos acceder a la página desde otro dispositivo, conectamos un móvil a la red Wifi del router.

Una vez conectado, abrimos el navegador del móvil e introdujimos la dirección IP del ordenador donde teníamos funcionando el servidor web:

http://192.168.1.102

Pudimos acceder correctamente a nuestra página web desde el móvil, comprobando así que el servidor funcionaba y que los dispositivos de nuestra red local podían acceder a él.

1. ¿Cómo puedo habilitar puerto para permitir el acceso a la

web desde la WAN?

Para permitir el acceso a nuestra página web desde fuera de la red local, tenemos que configurar la redirección de puertos del router, también conocida como Port Forwarding.

Dentro de la configuración avanzada del router, tendríamos que crear una regla con los siguientes datos:

| **Configuración**         | **Valor**     |
| ------------------------- | ------------- |
| Puerto externo            | 80            |
| Puerto interno            | 80            |
| Dirección IP del servidor | 192.168.1.102 |
| Protocolo                 | TCP           |
| Estado                    | Habilitado    |

De esta manera, cuando alguien intente acceder al puerto 80 de la dirección IP WAN del router, este redirigirá la conexión hacia el ordenador donde tenemos alojada nuestra página web.

También debemos asegurarnos de que el firewall del ordenador permita las conexiones al servidor Apache. Si queremos acceder desde Internet y no solamente desde la red del centro, dependerá también de la configuración de la red del centro.

<img src="../../.gitbook/assets/Pasted image 2026-12-14 11.21.17.png" alt="" height="617" width="284">

**Otros \[2p]:**

1. Investiga, configura y explica otros tipos de configuraciones que\
   podamos realizar en el router.

Firewall

El firewall nos permite controlar las conexiones que entran y salen de nuestra red. Su función principal es proteger los dispositivos conectados al router y evitar conexiones no autorizadas.

Filtrado de servicios

Esta opción permite restringir determinados servicios o conexiones de red. Por ejemplo, podemos bloquear ciertos puertos para evitar que los dispositivos utilicen determinados servicios.

Control de acceso

Nos permite decidir qué dispositivos pueden acceder a la red y cuáles no, utilizando listas blancas o listas negras.

<img src="../../.gitbook/assets/Pasted image 2026-12-14 11.21.44.png" alt="" height="495" width="229">

**Parte teórica \[3p]**

Explicaciones breves en un PPT.

**Extras \[2p]**

Formato, redacción, ortografía
