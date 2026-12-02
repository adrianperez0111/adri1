---
icon: medal
cover: >-
  https://encrypted-tbn1.gstatic.com/shopping?q=tbn:ANd9GcQjJjhg93LAoF4YiyQMrSm6iJsA7Y1JtJ2RbqcH_fTY0TzwTUNCKI2tkEVZcrn_9h8M3Sh-DZV0Bxfhi1W7uaLRxZYi6yBeXt_WOV2-q2JjIKGi2eJ0BRZANJFAFwhMhW0ZdHDWLJ4&usqp=CAc
coverY: 0
coverHeight: 379
---

# A1 Dispositivos reales - con IA :-(

## ANÁLISIS: SWITCH AVAYA ERS 3526T-PWR+

Inspección física, interfaces, hardware interno, prestaciones e integración de un switch PoE+ de Avaya que abrimos en clase.

**Equipo analizado:** switch Avaya Ethernet Routing Switch 3526T-PWR+

El equipo que nos tocó es un switch gestionable de Avaya, de la serie ERS 3500. Es un switch de acceso con 24 puertos Fast Ethernet que dan corriente por PoE+ y unos pocos puertos Gigabit para conectarlo con el resto de la red. En clase lo abrimos, lo limpiamos y fuimos identificando qué hace cada parte. Los datos de rendimiento los hemos sacado de la ficha técnica y de la guía de instalación oficiales (Avaya y Extreme Networks, que es quien se quedó con esta línea de switches en 2017).

### 1. Inspección física e identificación

| Dato                 | Valor                                                                                                                                                                                                            | De dónde sale             |
| -------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------- |
| Fabricante           | Avaya Inc. (Basking Ridge, NJ, EE. UU.). Fabricado en China                                                                                                                                                      | Etiquetas del equipo      |
| Modelo               | ERS 3526T-PWR+ (en la etiqueta: "ERS3526T-PWR+ No PC")                                                                                                                                                           | Etiqueta trasera          |
| Referencia (P/N)     | AL3500A11-E6. La "A" indica que se vendía sin cable de corriente ("No PC")                                                                                                                                       | Etiqueta trasera          |
| Número de serie      | 13JP465F407J                                                                                                                                                                                                     | Etiqueta trasera          |
| Dirección MAC base   | F8:15:47:70:D4:00                                                                                                                                                                                                | Etiqueta trasera          |
| Fecha de fabricación | 14/11/2013                                                                                                                                                                                                       | Etiqueta trasera          |
| Revisión de hardware | La placa PoE lleva una etiqueta con "REV:01". La de la placa base no se lee bien en nuestras fotos. En la etiqueta trasera aparece también un "13" bajo el código UID, pero no hemos podido confirmar qué indica | Placas internas           |
| Tipo de dispositivo  | Switch Ethernet gestionable de capa 2 con funciones básicas de capa 3 y PoE+                                                                                                                                     | Ficha técnica             |
| Dimensiones          | 1U: 44,5 mm de alto × 440 mm de ancho × 280 mm de fondo                                                                                                                                                          | Guía de instalación       |
| Peso                 | 4,5 kg                                                                                                                                                                                                           | Ficha técnica             |
| Formato              | Rack de 19" (1U). También se puede dejar en una mesa o estante                                                                                                                                                   | Guía de instalación       |
| Alimentación         | 100–240 V AC, 50–60 Hz. Consumo máximo 500 W según la ficha                                                                                                                                                      | Ficha y etiqueta inferior |

<figure><img src="https://2004863791-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FEiQ9NsSL49ELvom2vBQL%2Fuploads%2FhKkjqPDlNtSzmEbRs1hn%2Ffigura-1-etiqueta.jpg?alt=media&#x26;token=15938a24-dfa1-4383-8d58-646c3b1f63ed" alt=""><figcaption></figcaption></figure>

_Figura 1. Etiqueta inferior: modelo, alimentación y certificaciones (CE, FCC clase A, TÜV...)_

#### Estado físico y antigüedad

El switch tiene unos 13 años (es de noviembre de 2013). Por fuera está bien, sin golpes importantes. Por dentro tenía muchísimo polvo, sobre todo en los cuatro ventiladores, en la entrada de corriente y en la fuente. Lo limpiamos con brocha antes de hacer las fotos de detalle. No vimos condensadores hinchados ni componentes quemados. Las manchas negras de la fuente son pegamento de fijación, no quemaduras.

<figure><img src="https://2004863791-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FEiQ9NsSL49ELvom2vBQL%2Fuploads%2FEJvrIzlbb7VbaS5QPPue%2Ffigura-2-antes.jpg?alt=media&#x26;token=c28774fe-ce5f-4cbc-9e52-74976481b15f" alt=""><figcaption></figcaption></figure>

_Figura 2. Interior antes de limpiar: polvo acumulado en ventiladores y fuente_

#### Indicadores LED

Según la guía de instalación, a la izquierda del frontal hay cuatro LED de estado del sistema:

| LED       | Qué indica                                                                                                                                                                                |
| --------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| PWR       | Apagado: sin corriente. Verde fijo: funcionando normal. Verde parpadeando: el sistema se está reiniciando                                                                                 |
| Status    | Verde fijo: todo bien. Ámbar fijo: aviso no crítico. Ámbar parpadeando: ha fallado el autodiagnóstico. Apagado: el equipo no puede trabajar bien (por ejemplo, por exceso de temperatura) |
| Up / Down | LED de los cables de apilamiento. Apagado: no detecta cable. Ámbar: hay cable pero no se ha formado la adyacencia. Verde: hay un vecino en la pila                                        |
| Base      | Apagado: switch independiente o que no es la base. Verde: es la unidad base de la pila. Ámbar: base temporal. Verde parpadeando: error de configuración de la pila                        |

Cada puerto RJ45 y SFP tiene además su LED de enlace y actividad. La guía no detalla los colores de estos LED en texto, así que habría que comprobarlo con el equipo encendido. Los LED de los puertos traseros aparecen como "Down / 27" y "Up / 28".

#### Botones e interruptores

* **Interruptor Unit Select (Base):** está en la parte trasera. Si se desliza a la derecha, el switch es la unidad base (unidad 1) de una pila. A la izquierda es una unidad normal. Por defecto viene como no base.
* **No tiene interruptor de encendido:** se enciende al enchufar el cable de corriente.
* **Botón de reset:** la guía oficial no menciona ninguno y nosotros tampoco lo vimos.
* **Ranura Kensington:** para atarlo con un candado antirrobo.

### 2. Interfaces y conexiones

| Puerto       | Cantidad y posición | Tipo y velocidad                                                                        | Función                                                     |
| ------------ | ------------------- | --------------------------------------------------------------------------------------- | ----------------------------------------------------------- |
| 1–24         | 24, frontal         | RJ45 10/100BASE-TX (Fast Ethernet), PoE/PoE+ (802.3af/at)                               | Acceso: PCs, teléfonos IP, puntos de acceso, cámaras        |
| 25–26        | 2, frontal          | Combo: RJ45 10/100/1000BASE-T o SFP 1000BASE-X (se usa uno u otro, no los dos a la vez) | Uplink Gigabit a otro switch o al router, por cobre o fibra |
| 27–28        | 2, trasera          | SFP. En modo normal van a 1 Gbps full dúplex. En modo pila van a 2,5 Gbps por puerto    | Uplinks extra o apilamiento (cascade up / cascade down)     |
| Consola      | 1, frontal          | RJ45 serie (cable RJ45 a DB-9 o a USB)                                                  | Administración local por CLI                                |
| Alimentación | 1, trasera          | Conector IEC para cable de corriente AC                                                 | Entrada de 100–240 V                                        |

**Velocidades y estándares:** IEEE 802.3 (10BASE-T), 802.3u (100BASE-TX), 802.3ab (1000BASE-T) y 802.3z (1000BASE-X por SFP). Los SFP no vienen incluidos; hay que comprar el módulo según la fibra (multimodo o monomodo) o usar un SFP de cobre.

**PoE:** sí, en los 24 puertos de acceso. Soporta IEEE 802.3af (PoE, hasta 15,4 W) e IEEE 802.3at (PoE+, hasta 30 W por puerto). El presupuesto total es de **370 W**. Eso quiere decir que no se pueden alimentar los 24 puertos a 30 W a la vez: como mucho 12 equipos al máximo, o los 24 si cada uno gasta unos 15 W.

**Puertos SFP+ o USB:** no tiene. Tampoco tiene puerto Ethernet dedicado solo a administración; se gestiona por la consola o por la red, con la IP de gestión dentro de una VLAN.

**Conexión con otros dispositivos:** por los puertos 1–24 conectaríamos equipos finales. Por los 25–26 subiríamos al switch de distribución o al router (con fibra si está lejos). Con los dos puertos traseros se puede apilar hasta 8 switches de la serie 3500 y gestionarlos como si fueran uno.

<figure><img src="https://2004863791-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FEiQ9NsSL49ELvom2vBQL%2Fuploads%2FKfUIMHRgeLGiaBVGM8Ss%2Ffigura-3-trasera.jpg?alt=media&#x26;token=f6dc3818-b69c-47f5-8501-6034a0f99146" alt=""><figcaption></figcaption></figure>

#### Evidencia fotográfica

_Figura 3. Parte trasera: (1) interruptor Unit Select en posición Base, (2) etiqueta con modelo, S/N, MAC y fecha, (3) ranura Kensington, (4) aviso de Avaya sobre el uso de los puertos traseros_

No tenemos foto del frontal por fuera, así que los puertos los hemos señalado sobre la vista interior, donde se ve por qué lado sale cada uno:

<figure><img src="https://2004863791-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FEiQ9NsSL49ELvom2vBQL%2Fuploads%2FNdU6JdvUsPoksEoIjkPn%2Ffigura-4-puertos.jpg?alt=media&#x26;token=ad04c404-847a-497a-92e4-0fe97512aadc" alt=""><figcaption></figcaption></figure>

_Figura 4. Situación de los puertos vista desde dentro: frontal a la derecha, trasera a la izquierda y arriba_

Los RJ45 1–24 están detrás de la tira negra del lado derecho, cada uno con su transformador. La consola y los LED también van en el frontal, en la placa estrecha de la esquina inferior derecha, pero desde dentro no se ven.

### 3. Hardware interno

Abrimos el equipo desenchufado y sin tocar la fuente por dentro, solo para mirar. Dentro hay tres placas: la placa base (lógica de conmutación), una placa hija encima con todo el PoE, y la fuente de alimentación. Además hay una placa estrecha junto al frontal.

<figure><img src="https://2004863791-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FEiQ9NsSL49ELvom2vBQL%2Fuploads%2FxX2HCevPibVxsQwC6dHL%2Ffigura-5-interior.jpg?alt=media&#x26;token=9bedf6a1-9f7d-4a4b-b5d4-0804d4992c03" alt=""><figcaption></figcaption></figure>

_Figura 5. Interior del switch con los componentes numerados (ver tabla)_

| N.º | Componente                                            | Qué hace                                                                                                                                                         |
| --- | ----------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | 4 ventiladores pequeños                               | Sacan el aire caliente por la parte trasera                                                                                                                      |
| 2   | Jaulas SFP traseras (puertos 27–28)                   | Uplinks extra o cables de apilamiento                                                                                                                            |
| 3   | Chip bajo disipador                                   | ASIC de conmutación: es el que reenvía las tramas entre puertos por hardware. No le quitamos el disipador, así que no sabemos el fabricante                      |
| 4   | CPLD Altera MAX II y chips de memoria flash           | La CPLD es lógica programable que controla funciones de la placa. Los chips marcados JS28F512 son memoria flash, donde se guardan el firmware y la configuración |
| 5   | Placa hija PoE                                        | Controladores PoE y transistores MOSFET (los marcados "M4") que dan o cortan la corriente de cada puerto                                                         |
| 6   | Bobina toroidal                                       | Filtra la tensión de -50 V que va a los puertos PoE                                                                                                              |
| 7   | Transformadores Ethernet (LF G2P109NY) y puertos RJ45 | Aíslan eléctricamente cada puerto. Los cables con etiquetas 1F/2F llevan la tensión PoE hasta ellos                                                              |
| 8   | Jaula SFP del frontal                                 | Parte SFP de los puertos combo 25–26                                                                                                                             |
| 9   | Conectores de alimentación                            | Cables de la fuente a la placa: +12 V para la electrónica y -50 V para el PoE                                                                                    |
| 10  | Fuente de alimentación interna                        | Fuente conmutada. En la serigrafía pone 525 W de salida (+12 V y -50 V)                                                                                          |
| 11  | Condensador grande de 400 V                           | Condensador de filtrado tras rectificar la corriente. Puede quedar cargado aunque el equipo esté desenchufado                                                    |
| 12  | Conector de corriente (IEC)                           | Entrada de 230 V, con una ferrita en el cable para reducir interferencias                                                                                        |
| 13  | Filtro EMI y fusible                                  | Bobinas, condensador X2 y fusible F10AH/250V que protegen la entrada                                                                                             |
| 14  | Placa estrecha del frontal                            | Por su posición creemos que es la de los LED; no lo hemos comprobado                                                                                             |

#### Placa base en detalle

<figure><img src="https://2004863791-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FEiQ9NsSL49ELvom2vBQL%2Fuploads%2F85Gx82GVXWCrTr3xVGl7%2Ffigura-6-placabase.jpg?alt=media&#x26;token=ceec83f7-89af-433a-97d5-7898683711db" alt=""><figcaption></figcaption></figure>

_Figura 6. Placa base (zona de proceso y memorias)_

| N.º   | Componente                                                              |
| ----- | ----------------------------------------------------------------------- |
| 1     | CPLD Altera MAX II (lógica programable de control)                      |
| 2 y 3 | Memorias flash marcadas JS28F512: firmware y configuración              |
| 4     | ASIC de conmutación bajo el disipador                                   |
| 5     | Chips junto al ASIC; por posición creemos que son la RAM, sin confirmar |
| 6     | Jaulas SFP traseras (puertos 27–28)                                     |
| 7     | Etiqueta con la MAC de la placa                                         |
| 8     | Conector de alimentación que llega de la fuente                         |
| 9     | Borde de la placa hija PoE, montada encima de la placa base             |
| 10    | Conectores de los ventiladores                                          |

#### Placa PoE en detalle

<figure><img src="https://2004863791-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FEiQ9NsSL49ELvom2vBQL%2Fuploads%2Fi6GQTCgo13kpZOBAJNvW%2Ffigura-7-poe.jpg?alt=media&#x26;token=f9625fb4-98ba-4dc0-aecc-a97c92f1e76c" alt=""><figcaption></figcaption></figure>

_Figura 7. Placa hija PoE y zona de puertos_

| N.º | Componente                                                                      |
| --- | ------------------------------------------------------------------------------- |
| 1   | Transformador Ethernet LF G2P109NY (aislamiento de los puertos)                 |
| 2   | Bloques de conexión de los puertos RJ45, donde llega el cableado PoE            |
| 3   | Columna de transistores MOSFET ("M4"): encienden o cortan el PoE de cada puerto |
| 4   | Controlador PoE (cada uno gestiona un grupo de puertos)                         |
| 5   | Bobina toroidal de filtrado de los -50 V                                        |
| 6   | Conector de alimentación desde la fuente                                        |
| 7   | Optoacopladores: separan eléctricamente la parte PoE de la lógica               |
| 8   | Cables etiquetados 1F/2F que llevan la tensión PoE a los puertos                |

#### CPU, memoria RAM y flash

Según la ficha técnica, el switch tiene una **CPU de 400 MHz, 128 MB de DRAM y 32 MB de flash**. En la placa no hemos podido señalar con seguridad cuál es la CPU: puede ir integrada en el mismo chip que el ASIC de conmutación (el del disipador), que es lo habitual en switches de este tamaño. Los chips de RAM tampoco los identificamos con certeza en las fotos.

#### Fuente de alimentación

<figure><img src="https://2004863791-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FEiQ9NsSL49ELvom2vBQL%2Fuploads%2FBylcTllMQAkVApDS7hYR%2Ffigura-8-fuente.jpg?alt=media&#x26;token=0ba4edd2-58dc-4e52-a55b-26b5719485e7" alt=""><figcaption></figcaption></figure>

_Figura 8. Fuente de alimentación interna_

| N.º | Componente                                                             |
| --- | ---------------------------------------------------------------------- |
| 1   | Condensador de 400 V (no tocar: guarda carga)                          |
| 2   | Transformador principal de la fuente conmutada                         |
| 3   | Transformador auxiliar                                                 |
| 4   | Disipadores de aluminio de los transistores y diodos de potencia       |
| 5   | Bobinas del filtro EMI de entrada                                      |
| 6   | Toma de corriente IEC                                                  |
| 7   | Conectores de salida hacia la placa base (+12 V y -50 V)               |
| 8   | Bobina de filtrado de salida                                           |
| 9   | Placa pequeña DCN-229 con ajustes, montada en vertical sobre la fuente |

La fuente es interna y fija, atornillada al chasis. No es extraíble en caliente ni hay hueco para una segunda. Un detalle curioso: la etiqueta inferior habla de 8 A máximo de entrada, mientras que la ficha técnica dice 5 A a 100 V. No hemos encontrado explicación oficial a la diferencia.

#### Refrigeración, módulos y redundancia

* **Refrigeración:** cuatro ventiladores en la trasera, un disipador sobre el ASIC, varios pequeños en la placa PoE y disipadores grandes de aluminio en la fuente. La guía pide dejar al menos 5 cm libres a cada lado. Trabaja entre 0 y 50 °C.
* **Módulos sustituibles:** solo los transceptores SFP. Ventiladores y fuente no se cambian desde fuera; habría que abrir el equipo.
* **Redundancia:** no hay redundancia física (una sola fuente, sin fuente de respaldo externa según lo que hemos visto). La redundancia se consigue por software y por topología: agregación de enlaces, Spanning Tree y apilamiento (ver apartado 4).

### 4. Prestaciones (datos del fabricante)

| Parámetro              | ERS 3526T-PWR+                                                                                                                                                                                                                                       |
| ---------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Capacidad de switching | 12,8 Gbps                                                                                                                                                                                                                                            |
| Throughput             | El fabricante no lo publica como dato separado. La cifra de 12,8 Gbps coincide con todos los puertos a máxima velocidad en full dúplex (cálculo abajo)                                                                                               |
| Forwarding rate        | 9,5 Mpps (paquetes de 64 bytes)                                                                                                                                                                                                                      |
| Tabla MAC              | Hasta 16.000 direcciones (dato para toda la serie 3500)                                                                                                                                                                                              |
| VLAN                   | 256 VLAN configuradas a la vez. Basadas en puerto, con 802.1Q                                                                                                                                                                                        |
| Routing                | Routing local entre VLAN y rutas estáticas. Hasta 32 interfaces IP y 512 entradas ARP. Routing dinámico (RIP, OSPF): **no aplicable**, no aparece en la documentación                                                                                |
| PoE                    | IEEE 802.3af y 802.3at (PoE+). Presupuesto de 370 W                                                                                                                                                                                                  |
| Gestión                | CLI (consola, Telnet, SSH v1/v2), web EDM por HTTP/HTTPS, SNMP v1/v2c/v3, gestión por IPv4 o IPv6                                                                                                                                                    |
| Seguridad              | 802.1X (varios equipos por puerto, hasta 32), seguridad por MAC (hasta 448 direcciones), DHCP Snooping, Dynamic ARP Inspection, IP Source Guard, BPDU Filtering, autenticación de administradores con RADIUS o TACACS+, 1.024 filtros QoS por switch |
| Redundancia            | Fuente: una sola, **no redundante**. Enlaces: hasta 6 grupos MLT/LACP (802.3ad). Protocolos: STP (802.1D), RSTP (802.1w), MSTP (802.1s, 8 instancias). Apilamiento de hasta 8 unidades                                                               |
| Otros                  | Tramas jumbo de hasta 9.216 bytes. QoS con 4 colas por puerto. LLDP y LLDP-MED                                                                                                                                                                       |

**Comprobación de las cifras.** Si sumamos todos los puertos que pueden ir a la vez: 24 × 100 Mbps + 4 × 1 Gbps = 6,4 Gbps en un sentido. En full dúplex se cuenta el doble: **12,8 Gbps**, que es justo lo que da la ficha. Con el forwarding pasa lo mismo: un puerto de 100 Mbps mueve como mucho 148.810 tramas de 64 bytes por segundo y uno de 1 Gbps, 1.488.095. Así que 24 × 148.810 + 4 × 1.488.095 ≈ **9,5 millones de paquetes por segundo**. Es decir, el switch es _non-blocking_: puede reenviar a velocidad de línea por todos los puertos a la vez.

### 5. Análisis funcional

#### Qué función hace y en qué capa trabaja

Es un switch de acceso: conecta los equipos de los usuarios a la red local y además les da corriente por PoE. Trabaja sobre todo en la **capa 2 (enlace)** del modelo OSI, porque decide por dónde mandar cada trama mirando las direcciones MAC. También tiene algo de **capa 3**: puede enrutar entre sus propias VLAN y usar rutas estáticas, pero no habla protocolos de enrutamiento dinámico. La parte física (capa 1) la cubren los puertos, los transceptores y el PoE.

#### Qué pasa cuando le llega una trama

1. Entra la trama por un puerto. El switch apunta en su tabla MAC la dirección MAC de origen, el puerto y la VLAN. Así va aprendiendo dónde está cada equipo.
2. Mira la MAC de destino. Si la conoce, manda la trama solo por ese puerto (forwarding).
3. Si no la conoce, o si es broadcast (FF:FF:FF:FF:FF:FF), la envía por todos los puertos de esa VLAN menos por el que entró (flooding).
4. Si el destino está en el mismo puerto de origen, la descarta (filtering).
5. Si la trama tiene que ir a otra VLAN y el routing está activado, el switch mira la IP de destino y su tabla de rutas, usa ARP para saber la MAC del siguiente salto y reenvía.
6. Antes de reenviar aplica las reglas que haya: QoS (prioridad en una de las 4 colas), filtros, 802.1X o seguridad de puerto.

Las entradas de la tabla MAC caducan si un equipo deja de enviar tráfico. Todo este proceso lo hace el ASIC por hardware; la CPU solo se ocupa del tráfico de control (STP, LLDP, gestión).

#### Información que usa para decidir

* **Capa 2:** MAC de origen y destino, VLAN (etiqueta 802.1Q) y prioridad 802.1p.
* **Capa 3:** IP de destino, tabla de rutas y tabla ARP. Campo DSCP para QoS.
* **PoE:** la clase que anuncia el dispositivo conectado y el presupuesto de potencia que queda libre.

#### Protocolos que implementa

Ethernet (802.3), VLAN 802.1Q, 802.1p, STP/RSTP/MSTP, LACP 802.3ad, 802.1X, LLDP y LLDP-MED, PoE 802.3af/at, ARP, IGMP, DHCP Snooping, SNMP, SSH, Telnet, HTTP/HTTPS, TFTP para firmware, y RADIUS o TACACS+ para la autenticación.

#### Cómo se administra

Por consola serie (RJ45), por SSH o Telnet a la IP de gestión, por la interfaz web EDM o por SNMP desde un programa de gestión. Si está en una pila, se administra toda la pila desde la IP de la unidad base.

#### Qué pasa si falla

Si se cae el switch, todos los equipos conectados a él se quedan sin red. Los que van por PoE (teléfonos, puntos de acceso, cámaras) además se apagan, porque pierden la corriente. Si falla solo un enlace de subida y hay otro en LACP o con Spanning Tree, el tráfico pasa por el otro en poco tiempo. Si está en una pila y cae una unidad, el resto sigue funcionando y el cable de apilamiento del otro extremo cierra el anillo.

### 6. Configuración y administración

**Estado:** en clase solo abrimos el equipo; no lo conectamos ni lo encendimos. Este apartado describe cómo lo haríamos y qué comandos usaríamos. Los resultados están por completar en la próxima sesión, si la profesora nos da permiso para encenderlo.

#### Acceso

1. Conectar el cable de consola RJ45 al puerto Console y al PC (con adaptador USB si hace falta).
2. Abrir PuTTY en modo Serial con 9600 baudios, 8 bits, sin paridad, 1 bit de parada (los valores habituales en los ERS; hay que confirmarlo).
3. Al arrancar sale el banner de Avaya. Se pulsa Ctrl+Y para entrar y se elige la CLI.
4. Una vez tenga IP de gestión, conectarse por SSH y dejar Telnet y HTTP desactivados.

#### Comandos que usaríamos

```
enable
show sys-info              ! modelo, firmware, tiempo encendido, MAC
show running-config        ! configuración actual
show interfaces            ! estado y velocidad de los puertos
show vlan                  ! VLAN creadas y puertos de cada una
show ip                    ! IP de gestión
show mac-address-table     ! tabla MAC
show arp-table             ! tabla ARP
show ip route              ! tabla de rutas
show poe-main-status       ! presupuesto PoE usado y libre
show poe-port-status       ! consumo PoE por puerto
```

**Sistema operativo:** el firmware propio de la serie ERS 3500. La documentación más reciente que hemos encontrado es la de la versión 5.3.6, de diciembre de 2017, ya publicada por Extreme Networks.

**Usuarios y autenticación:** el equipo trae usuarios locales de solo lectura y de lectura/escritura, y se puede pasar la autenticación a un servidor RADIUS o TACACS+. No incluimos credenciales en este documento.

**Actualizar el firmware:** se descarga la imagen de la web de soporte de Extreme, se pone en un servidor TFTP de la misma red y se carga desde la CLI con el comando de descarga de imagen (`download address <IP del TFTP> image <fichero>`). El switch se reinicia solo con la versión nueva. Antes conviene guardar una copia de la configuración.

### 7. Integración en una infraestructura real

Nuestra propuesta: usarlo como **switch de acceso en una oficina pequeña o una sucursal** de unas 20 personas, con teléfonos IP, un par de puntos de acceso Wi-Fi y alguna cámara.

#### Dónde y con qué (Estructura de red)

* **Ubicación:** en el armario de comunicaciones de la planta, en un rack de 19", con espacio a los lados para que respire y conectado a un SAI.
* **Hacia abajo (puertos 1–24):** PCs, teléfonos IP, puntos de acceso, cámaras e impresoras.
* **Hacia arriba (puerto 25 o 26):** al switch de núcleo o directamente al firewall/router de la oficina. Con fibra y un SFP si el armario está lejos; con cable si está al lado. Si hay dos enlaces, juntarlos con LACP.
* **Si la oficina crece:** apilar otro ERS 3500 por los puertos traseros y gestionarlos como uno.

#### Configuración necesaria

* VLAN separadas: datos, voz, Wi-Fi de invitados, cámaras y gestión.
* Puerto de subida en modo trunk 802.1Q con todas esas VLAN.
* LLDP-MED para que los teléfonos IP se metan solos en la VLAN de voz, y QoS para dar prioridad a la voz.
* Prioridad PoE alta en teléfonos y puntos de acceso, para que sean los últimos en apagarse si no llega el presupuesto.
* Seguridad: 802.1X o seguridad por MAC en los puertos de usuario, DHCP Snooping, BPDU Filtering en los puertos de acceso y puertos sin uso desactivados.
* Gestión solo por SSH y SNMPv3, con NTP y syslog hacia un servidor central.

#### Qué problemas resuelve

Ahorra los inyectores PoE y los enchufes para teléfonos, cámaras y puntos de acceso. Separa el tráfico por VLAN, cosa que un switch doméstico no puede hacer, y permite controlar quién se conecta a cada puerto.

#### Limitaciones

* Los puertos de acceso son de 100 Mbps. Para un PC actual o un punto de acceso Wi-Fi 6 se queda corto.
* Los uplinks son de 1 Gbps; no tiene 10 Gbps.
* Con 370 W solo hay para 12 dispositivos a 30 W a la vez. No soporta PoE++ (802.3bt) para equipos de más potencia.
* Una sola fuente de alimentación: si falla, se cae todo lo que cuelga del switch.
* No hace routing dinámico, solo estático.
* Tiene 13 años y la última documentación de firmware que encontramos es de 2017, así que no esperaríamos parches de seguridad nuevos.

#### Con qué lo sustituiríamos

Lo cambiaríamos por un **Extreme Networks 5320-24P-8XE**, que es la línea actual del mismo fabricante. Tiene 24 puertos Gigabit con PoE+ (802.3af/at), 8 puertos SFP+ de 10 Gbps y el mismo presupuesto PoE de 370 W. En la práctica es el mismo papel en la red, pero con acceso a 1 Gbps en vez de 100 Mbps, uplinks diez veces más rápidos y un sistema operativo que sigue recibiendo actualizaciones. Si se quiere quedar en un presupuesto menor, cualquier switch gestionable Gigabit con PoE+ y uplinks SFP+ de otra marca haría la misma función.

### Fuentes

* [Avaya – Ethernet Routing Switch 3500 Series, ficha técnica](https://media.zones.com/images/pdf/avaya-ethernet-routing-switch-3500-series-lb7028.pdf)
* [Extreme Networks – Installing Ethernet Routing Switch 3500 Series, versión 5.3.6 (diciembre 2017)](https://documentation.extremenetworks.com/ERS_Series/ERS3500/HW/NN47203-304_InstallERS3500_5.3.6_IG_Dec2017.pdf)
* [Avaya – ERS 3500 Release Notes 5.0](https://documentation.extremenetworks.com/release_notes/ERS_Series/ERS3000/NN47203-400_ERS3500_5_RN_May2012.pdf)
* [Extreme Networks – Presupuesto PoE de la serie 5320](https://documentation.extremenetworks.com/wired/5320/GUID-5C71D848-2296-4A9B-A5AF-F81FF85395AD.shtml)
* [Extreme Networks – Fabric Engine 8.6 Release Notes (modelos 5320)](https://documentation.extremenetworks.com/release_notes/FABRICENGINE/86/GUID-5D18AAB9-B545-4D18-A693-80F1D96C9BD8.shtml)
* Fotografías propias del equipo tomadas en clase.
