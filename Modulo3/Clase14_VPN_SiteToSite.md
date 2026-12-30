# Internet Protocol in Internet Protocol (IPIP)

La implementación de túnel IPIP en MikroTik RouterOS es compatible con RFC 2003. El túnel IPIP es un protocolo simple que encapsula paquetes IP en IP para hacer un túnel entre dos Routers.

La interfaz del túnel IPIP aparece como una interfaz en la lista de interfaces. 

Se debe configurar una interfaz IPIP en dos Routers que tengan conectividad a nivel IP y sean compatibles con RFC 2003. El túnel IPIP puede ejecutarse sobre cualquier conexión que transporte IP.

Cada interfaz de túnel IPIP puede conectarse con un Router remoto que tenga una interfaz correspondiente configurada. Se puede agregar una cantidad ilimitada de túneles IPIP al Router. Es posible que solo haya un túnel entre un par de direcciones IP, por lo que si necesita varios túneles diferentes entre los mismos hosts, deberá utilizar más de una dirección IP. 

# Generic Routing Encapsulation (GRE)
Genereric Routing Encapsulation (GRE) es un protocolo originalmente desarrollado por Cisco Systems que se ha convertido en un estándar de la industria definido en las RFC 1701, 1702 y 2784.

Es un protocolo de túnel, es decir, que permite transportar paquetes de una red a través de otra red diferente. GRE fue desarrollado como una herramienta de tunelización destinada a transportar cualquier protocolo OSI Layer 3 a través de una red IP. En esencia, GRE crea una conexión privada punto a punto como la de una red privada virtual (VPN).

GRE toma un paquete ya existente, con su encabezado de capa de red y lo encapsula dentro de un paquete IP externo.
![Paquete GRE de entrada](img/clase_14-Paquete%20GRE%20Entrada.jpg)

Los routers en el extremo del túnel GRE envían datos encapsulados a través del túnel GRE. Los Routers en el camino no analizan el paquete interno; solo analizan el paquete IP externo cuando lo reenvían hacia el punto final del túnel GRE.

Al llegar al punto final del túnel, se elimina la encapsulación GRE y los datos (payload) se reenvían a su destino final.

![Paquete GRE de salida](img/clase_14-Paquete%20GRE%20Salida.jpg)

Como se observa, GRE toma un paquete ya existente, con su encabezado de capa de red, y le agrega un segundo encabezado de capa de red, lo que implica que el paquete que se envía a través del túnel es de mayor tamaño por lo que podría ocurrir que exceda el MTU de la interfaz física, lo que provocaría el descarte de ese paquete. Para solucionar este inconveniente debe asegurarse de configurar el MTU adecuado en la interfaz física.

![Tunel GRE y MTU](img/clase_14-Tunel%20GRE%20MTU.jpg)
El encabezado GRE, junto con el encabezado de tunneling IP, crea 24 bytes de sobrecarga adicional para los paquetes que se envían por túnel. En el encabezado IP externo, se utiliza el número 47 en el campo de protocolo para indicar que lo que sigue es un encabezado GRE.

# Ethernet over IP (EoIP)

El túnel Ethernet sobre IP (EoIP) es un protocolo MikroTik RouterOS que crea un túnel Ethernet entre dos enrutadores además de una conexión IP. El túnel EoIP puede correr sobre el túnel IPIP , el túnel PPTP, SSTP, IPsec o cualquier otra conexión capaz de transportar IP.

Cuando la función de puenteo del enrutador está habilitada, todo el tráfico de Ethernet (todos los protocolos de Ethernet) se puenteará como si hubiera una interfaz Ethernet física y un cable entre los dos enrutadores (con el puente habilitado). Este protocolo hace posible múltiples esquemas de red.

-Implementaciones de red con interfaces EoIP:

Posibilidad de puentear LAN a través de Internet

Posibilidad de puentear LAN sobre túneles encriptados

Posibilidad de puentear LAN sobre redes inalámbricas 802.11b 'ad-hoc'


El protocolo EoIP encapsula tramas Ethernet en paquetes GRE (protocolo IP número 47) (como PPTP) y los envía al lado remoto del túnel EoIP.

El túnel EoIP (Ethernet sobre IP) es un túnel de capa de enlace (L2 del modelo OSI) sobre la capa de red (L3). Los datos se transmiten a través de este túnel a nivel de trama de Ethernet. EoIP proporciona un entorno de red transparente que emula una conexión Ethernet directa entre redes. Todas las direcciones MAC son visibles y es posible conectar dos LAN L2 a través de Internet utilizando este tipo de túnel. EoIP utiliza GRE como transporte. El túnel EoIP puede funcionar sobre IPIP, PPTP y cualquier otra conexión capaz de transmitir paquetes IP. Cualquier tráfico que no sea IP puede enviarse a través de él, incluidos ARP, DHCP, PPPoE, IPv6, etc. De forma predeterminada, el escaneo de subredes a través de ARP funcionará en el túnel cuando el nivel de seguridad cambie a privado / protegido. En el sistema se presenta como una interfaz EoIPX.
EoIP es desarrollado por MikroTik, por lo que hay compatibilidad con ellos y los enrutadores Linux que saben cómo trabajar con EoIP.

# Point to Point over Ethernet (PPPoE)

PPPoE (Point-to-Point Protocol over Ethernet o Protocolo Punto a Punto sobre Ethernet) es un protocolo de red para la encapsulación PPP sobre una capa de Ethernet. Es utilizada mayoritariamente para proveer conexión de banda ancha mediante servicios de cablemódem y DSL. Este ofrece las ventajas del protocolo PPP como son la autenticación, cifrado, mantenimiento y compresión. En esencia, es un protocolo, que permite implementar una capa IP sobre una conexión entre dos puertos Ethernet, pero con las características de software del protocolo PPP, por lo que es utilizado para virtualmente "marcar" a otra máquina dentro de la red Ethernet, logrando una conexión "serial" con ella, con la que se pueden transferir paquetes IP, basado en las características del protocolo PPP.

Esto permite utilizar software tradicional basado en PPP para manejar una conexión que no puede usarse en líneas seriales sino con paquetes orientados a redes locales como Ethernet para proveer una conexión clásica con autenticación para cuentas de acceso a Internet. Además, las direcciones IP en el otro lado de la conexión sólo se asignan cuando la conexión PPPoE se abre, por lo que admite la reutilización de direcciones IP (direccionamiento dinámico).

## Protocolos de autenticación de usuarios

PPP soporta 3 tipos diferentes de protocolos de autenticación de usuarios que proporcionan varios niveles de seguridad.

Protocolo de autenticación de contraseñas (PAP)
Se utiliza para autenticar la contraseña de un usuario en una red. En lugar de limitarse a solicitar una contraseña, la red enviaría un mensaje de desafío que consiste en un valor aleatorio al dispositivo. El dispositivo, que a veces se denomina equipo cliente, cifraría el mensaje con la contraseña del usuario, que a su vez lo devolvería al servidor. PAP es considerado como el protocolo menos seguro ya que la contraseña no está encriptada mientras está en tránsito.

Protocolo de autenticación de apretón de manos (CHAP)
Esto es muy similar al PAP pero tiene varias características únicas. A diferencia del proceso utilizado en el PAP, el proceso involucrado en el CHAP incorpora un modelo de "secreto compartido" para verificar al usuario. Se considera que el CHAP es moderadamente seguro en comparación con el PAP.

Protocolo de autenticación extensible (EAP)
Se considera que este es un marco utilizado por numerosos protocolos de seguridad. EAP se utiliza comúnmente para autenticar redes inalámbricas, ya que es uno de los protocolos más potentes.
