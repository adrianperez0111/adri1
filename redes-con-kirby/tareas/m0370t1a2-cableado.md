# 🙈 M0370T1A2-cableado

**Aula - cableado UTP \[2p]**

1. **Analiza el cableado del aula:**
   1. **¿Que tipo de cable de red se esta utilizando?**
      1. Se usa cable UTP
   2. **¿Que caracteristicas tiene el cable?**
      1. Este cable está formado por 4 pares de hilos trenzados. Al estar trenzados, ayudan a reducir las interferencias electromagnéticas. No dispone de protección o blindaje adicional y destaca por ser un cable bastante flexible.
   3. **¿Que tipo de cable le acompaña?**
      1.  Junto al cable de red también se encuentra el cableado de alimentación eléctrica. El cable de comunicaciones es de categoría 6 (Cat 6), tipo UTP y utiliza conductores de 23 AWG, con un diámetro aproximado de 0,57 mm.

          Además, es un cable LSOH, lo que significa que está fabricado con materiales libres de halógenos y que generan poco humo en caso de incendio. Está compuesto por 4 pares de cables. Por otro lado, el cable verde corresponde al cableado eléctrico.
   4. **Investiga las normativas para cableado de comunicacion y de alimentacion. ¿Cumple con las normativas? Argumenta.**
      1.  El cableado de comunicaciones sigue normas como la TIA/EIA-568, que establece los requisitos y características que debe tener un sistema de cableado estructurado de telecomunicaciones.

          La norma TIA/EIA-568-B.2-1 está relacionada específicamente con el cableado de pares trenzados y define aspectos como sus componentes, características de transmisión y métodos de comprobación.

          Por tanto, el cableado observado cumple con los requisitos habituales de un sistema de cableado estructurado, ya que utiliza cables adecuados para la transmisión de datos y se encuentra acompañado por el cableado eléctrico necesario para alimentar los equipos.
   5. **En que casos utilizamos cable cruzando y en cuales directo ¿Actualmente podemos utilizar indistintamente un tipo de cable u otro? Argumenta.**
      1. Cable directo: Se emplea para conectar entre sí dispositivos de distinto tipo.
      2. Cable cruzado: Se utiliza cuando queremos conectar directamente dos equipos del mismo tipo.
      3. Actualmente, en la mayoría de los casos se pueden usar ambos tipos de cable sin problema, ya que muchos dispositivos modernos incorporan la función Auto-MDI/MDIX, que detecta automáticamente el tipo de conexión necesaria.
2. **Especifica la velocidad maxima de transmision que soportan los diferentes tipos de cables de par trenzado.**
   1. Cat 3: Puede transmitir hasta 10 Mbps y trabaja con una frecuencia de hasta 16 MHz.
   2. Cat 5: Alcanza velocidades de hasta 100 Mbps y tiene un ancho de banda de 100 MHz.
   3. Cat 5e: Soporta hasta 1 Gbps (1000 Mbps) y dispone de un ancho de banda de 100 MHz.
   4. Cat 6: Puede llegar a 1 Gbps de forma habitual y hasta 10 Gbps en distancias inferiores a unos 55 metros. Su ancho de banda es de 250 MHz.
   5. Cat 6a: Permite alcanzar 10 Gbps en distancias de hasta 100 metros y trabaja con una frecuencia de 500 MHz.
   6. Cat 7 / Cat 8: Pueden ofrecer velocidades de entre 10 y 40 Gbps, por lo que se utilizan sobre todo en redes de alto rendimiento y centros de datos. Sus frecuencias van aproximadamente de 600 MHz a 2000 MHz.
3. **Especiica el uso de cada uno de los 8 pines que componen el cable trenzado ¿cuantos se utilizan para transmision?**
   1. Pin 1: Se emplea para enviar la señal positiva de transmisión de datos (TX+).
   2. Pin 2: Se utiliza para la señal negativa de transmisión (TX-).
   3. Pin 3: Corresponde a la señal positiva de recepción de datos (RX+).
   4. Pin 4: En redes Ethernet de 10/100 Mbps no se utiliza para datos. Puede aprovecharse en otras funciones, como alimentación mediante PoE.
   5. Pin 5: Al igual que el anterior, normalmente queda libre para datos en Fast Ethernet y puede utilizarse para otros servicios.
   6. Pin 6: Se encarga de la señal negativa de recepción (RX-).
   7. Pin 7: No transporta datos en redes de 10/100 Mbps, aunque puede formar parte de sistemas de alimentación PoE.
   8. Pin 8: Tiene una función similar al pin 7 y puede utilizarse para alimentación en determinadas instalaciones.
   9. En redes 10/100 Mbps solamente se utilizan 4 de los 8 pines para transportar datos: dos para enviar información y dos para recibirla. En cambio, en Gigabit Ethernet (1000 Mbps) se utilizan los 8 pines, ya que los cuatro pares del cable participan en la comunicación de forma bidireccional.
4. **Realiza una comparativa entre las normas TIA 568A / B y C**
   1. TIA/EIA-568A: Es una de las dos formas principales de ordenar los hilos dentro de un conector RJ45. En este esquema, el par verde ocupa los primeros pines, comenzando por blanco-verde y verde. Se ha utilizado especialmente en determinadas instalaciones residenciales y gubernamentales.
   2. TIA/EIA-568B: Utiliza una distribución diferente de los pares, colocando blanco-naranja y naranja en los pines 1 y 2. Es una de las configuraciones más habituales en instalaciones de redes y cableado estructurado.
   3. TIA-568-C: No es simplemente otro orden de colores como las normas A y B, sino una revisión más moderna del estándar de cableado estructurado. Incluye requisitos relacionados con el rendimiento de los cables, las distancias máximas, la fibra óptica, los conectores y la instalación. Además, sigue contemplando los esquemas de conexión 568A y 568B.
   4. En resumen, 568A y 568B indican principalmente cómo se colocan los hilos en el conector RJ45, mientras que 568-C amplía y actualiza las normas generales que debe cumplir una instalación de telecomunicaciones.



**Fibra optica \[2p]**

**¿Cuales son las ventajas y desventajas de la fibra optica?**

* **Ventajas:**
  * Alta velocidad y gran ancho de banda.
  * Permite transmitir a largas ditancias con poca pérdida.
  * No sufra interferencias electromagneticas.
  * Es ligera y ocupa poco espacioo.
  * No conduce electricidad.
* **Desventajas:**&#x20;
  * Su instalacion puede ser mas cara.
  * Es mas delicada que el cobre.
  * Requiere herramientas y conocimientos especificos para instalarla y repararla.

**¿Como se realiza la transmision de datos en la fibra optica? ¿Cuales son los principios fisicos que los permiten? Argumenta (reflexion de la luz..)**

* Los datos se transmiten mediante pulsos de luz. Un LED o laser convierte los datos en señales luminosas. La luz viaja por el nucleo de la fibra gracias a la reflexion interna total, ya que el revestimiento tiene un inidice de refraccion menor que el nucleo.

**¿Cuales son las principales ventajas de la friba optica en relacion con los cables de cobre? Argumenta.**

*   La fibra optica tiene varias ventajas respecto al cobre:

    * **Mayor velocidad y ancho de banda:** puede transportar una cantidad de informacion mucho mayor.
    * **Mayor distancia:** permite transmitir datos a distancias mas largas con menos perdida de señal.
    * **Menor interferencia:** no se ve afectada por interferencias electromagneticas, a diferencia de los cables de cobre.
    * **Mayor seguridad:** es mas dificil interceptar las señales sin manipular fisicamente la fibra.
    * **Menor peso y tamaño:** los cables de fibra pueden ser mas ligeros y ocupar menos espacio.
    * **No conduce electricidad:** no existe riesgo de que una corriente electrica recorra la fibra.

    Por estas razones, la fibra optica es especialmente util en redes de alta velocidad y en instalaciones donde se necesita transmitir informacaion a grandes distancias.

**¿Que tipos de fibra optica existen?**

* Existen dos tipos principales:
  * **Monomodo:** para largas distancias y altas velocidades.
  * **Multimodo:** para distancias mas cortas.

**¿Cual es la estructura de la fibra optica?**

* Está formada por:
  * **Nucleo:** por donde viaja la luz.
  * **Revestimiento:** mantiene la luz dentro del nucleo.
  * **Recubrimiento:** protege la fibra.
  * **Cubierta exterior:** proporciona proteccion adicional.

**¿En que casos se recomienda el uso de cada tipo?**

* **Monomodo:** redes de larga distancia, operadores y conexiones entre ciudades.
* **Multimodo:** edificios, empresas y centros de datos donde las distancias son menores.

**¿Cuales serian las limitaciones a la hora de implementar y mantener redes de fibra optica?**

* Mayor coste de instalacion.
* Es mas delicada y puede dañarse al doblarla demasiado.
* Requiere herramientas y personal especializado.
* Los conectores deben mantenerse limpios.
* Las reparaciones pueden ser mas complicadas que en el cobre.

**Cableado estructurado \[2p]**

1. **¿Que es cableado troncal y cual es la funcion principal en una infraestructura de red?**

* El cableado troncal o backbone es la parte de la red que conecta los principales elementos de una infraestructura, como los armarios de telecomunicaciones y la sala de equipos. Su funcion es transportar datos entre las diferentes zonas o plantas del edificio.

1. **¿Cuales son las diferencias entre cableado troncal de cobre y cableado troncal de fibra? ¿En que casos se debe elegir una u o otra?**

* **Cobre:** es mas economico y sencillo de instalar, pero tiene mas limitaciones de distancia y puedde sufrir interferencias electromagneticas.
* **Fibra optica:** ofrece mayor velocidad, distancia y ancho de banda y no sufra interferencias electromagneticas, aunque es mas cara y delicada.

1. **Revisa la webgrafia que te adjunto y explica la estructura del cableado estructurado atendiendo a:**
   1. **Cableado vertical:** conecta los diferentes armarios de telecomunicaciones y salas de equipos del edificio, normalmente se utiliza fibra optica.
   2. **Sala central de equipamiento:** contiene los equipos principales de la red, como servidores, routers y switches.
   3. **Armario de telecomunicaciones:** contiene los switches, paneles de parcheo y otros elementos que conectan la red de una planta o zona.
   4. **Areas de trabajo:** son los lugares donde estan los usuarios y sus dispositivos, como ordenadores, impresoras o telefonos.
   5. **Toma del edificio:** es el punto de conexion, normalmente una toma RJ45, donde se conecta el dispositivo del usuario a la red.



**Investiga herramientas de diseño de redes \[1p]**

**Investiga las herramientas existentes en el mercado para diseñar una red. Rellena la siguiente tabla con tres opciones:**

* **Herramienta**
* **Caracteristias**
* **Gratis / Pago**

| Herramienta                   | Características                                                                                                                                                                                                     | Gratis / Pago                                                                 |
| ----------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| **Cisco Packet Tracer**       | Permite diseñar y simular redes mediante una interfaz gráfica. Se pueden crear topologías, configurar routers, switches y otros dispositivos de red, y comprobar cómo funciona la red sin utilizar equipos físicos. | **Gratis**                                                                    |
| **GNS3**                      | Permite diseñar, simular y emular redes. Se pueden crear topologías virtuales y configurar diferentes dispositivos de red. Es compatible con equipos y sistemas de diferentes fabricantes.                          | **Gratis**                                                                    |
| **Cisco Modeling Labs (CML)** | Permite crear y probar redes virtuales mediante dispositivos de Cisco. Se utiliza para diseñar topologías, realizar configuraciones y comprobar el funcionamiento de una red antes de implementarla físicamente.    | **Pago**, aunque dispone de opciones o ediciones con acceso limitado/gratuito |



**Tu casa \[2p]**

1. **Analiza e investiga la instalacion de la red de tu casa**
   1. **¿Que tipo de fibra llega a tu casa monomodo o multimodo? Argumenta.**
      1. **(Lorena)La fibra optica que llega a la vivienda es de tipo monomodo:** la fibra monomodo se utiliza habitualmente en redes de telecomunicaciones y conexiones FTTH porque permite transmitir grandes cantidades de información a largas distancias con bajas pérdidad. La fibra multimodo se utiliza principalmente en distancias mas cortas, por ejemplo en determinadas redes internas de edificios.
      2. (Adrián)A mi casa llega fibra monomodo, porque es la que se utiliza normalmente en conexiones FTTH y GPON para llevar Internet desde la central hasta las viviendas a largas distancias y con poca pérdida de señal.
   2. **Especifica los tipos de cable que intervienen en la configuración.**
      1. (Lorena)En mi vivienda intervienen principalmente dos tipos de cable: fibra optica, que proporciona la conexion a Internet desde el ordernador, y cable Ethernet (RJ45), utilizando para conectar dispositivos en el router mediante cable. Actualmente, mi ordenador esta conectado al router mediante Wi-Fi, por lo que no utiliza cable Ethernet.
      2.  (Adrian)En mi vivienda intervienen principalmente:

          Fibra óptica, que llega hasta el router/ONT.

          Cable Ethernet UTP con conector RJ45, para conectar dispositivos por cable (actualmente no hay nada conectado).

          Cable de alimentación, que suministra corriente al router.
   3. **¿Que tipo de router tienes? Las especificaciones del mismo.**
      1.  **(Lorena)**

          1. **Fabricante:** Technicolor
             1. **Direccion del router (puerta de enlace):** 192.168.0.1
             2. **Red local:** 192.168.0.0/24
             3. **Wi-Fi:** el ordenador esta conectado mediante Wi-Fi
             4. **Bandas:** 2,4 Ghz y 5Ghz (dual band)
             5. **Conexion a internet:** fibra optica
             6. **Tecnologias:** MU-MIMO y ODFMA
          2. (Adrian)
             1. En mi casa tengo un Sagemcom F@ST 5657. Es un router con ONT de fibra GPON integrada, Wi-Fi de 2,4 GHz y 5 GHz, compatible con Wi-Fi 5, dispone de 4 puertos LAN RJ45, conexión para telefonía VoIP y puerto USB.



**Diseña \[2p]**

**Selecciona una de las herramientas gratuitas anteriores y utilizarla para diseñar las redes de casa y del aula. La red del aula no necesita tener los 36 equipos que tenemos. Argumenta tu decision en el uso de esa herramienta en detraimiento de los demas.**

* He seleccionado draw.io (diagrams.net) para diseñar la red de mi casa y la del aula porque es una herramienta gratuita, fácil de utilizar y permite crear diagramas de redes mediante diferentes formas y conectores. Además, permite representar routers, ordenadores, switches y otros dispositivos de forma clara y organizar fácilmente las conexiones. La he elegido frente a otras herramientas porque no requiere instalar programas y permite guardar y modificar los diseños fácilmente.



1. **Escribe la IP de un dispositivo de tu casa, por ejemplo, el movil.**
   1. **IP del dispositivo:** 192.168.0.126
2. **¿Que topologia se implemente en la red, bus, arbol, estrella?..**
   1. La red de mi casa utiliza principalmente una topología en estrella.
3. **¿Que caracteristicas tiene ese tipo de topologia?**
   1. La topología en estrella se caracteriza porque todos los dispositivos están conectados a un dispositivo central, en este caso el router. La comunicación entre los dispositivos pasa por este punto central. Su principal ventaja es que si un dispositivo deja de funcionar, los demás pueden seguir conectados a la red. Como inconveniente, si el dispositivo central falla, se pierde la conexión de toda la red. Además, facilita la administración y ampliación de la red.

### Diseño de la red de casa

<figure><img src="/broken/files/ueUB58Udxzq18UyyKCYT" alt="" width="563"><figcaption></figcaption></figure>

No tengo ningun dispositivo conectado por cable.

### El fabricante y modelo del router

<div><figure><img src="/broken/files/O2yNfXLf68y6p3iOhIKR" alt="" width="563"><figcaption></figcaption></figure> <figure><img src="/broken/files/oTR5CmMktTA7jzzSU0Ga" alt=""><figcaption></figcaption></figure> <figure><img src="/broken/files/e7zH47rTLBKjWKJiNFYl" alt="" width="563"><figcaption></figcaption></figure></div>

Fabricante del router: Sagemcom\
Modelo: F@ST 5657\
Proveedor: Movistar

### IP de un dispositivo de casa

<figure><img src="/broken/files/ijnzODKUcdhj9IEb7Nh6" alt=""><figcaption></figcaption></figure>

La IP privada de mi computador dentro de la red casa es 192.168.1.206. La puerta de enlace, que corresponde al router, es 192.168.1.1.

La IP publica de mi casa es 67.218.250.79

<figure><img src="/broken/files/D7G2YskFiPSxHjzM2WoT" alt=""><figcaption></figcaption></figure>
