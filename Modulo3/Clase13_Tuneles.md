# TUNELES
RouterOS ofrece muchos tipos diferentes de opciones para configurar túneles. Algunos de estos se pueden configurar en capa 2, sin embargo, es recomendable utiilizar túneles de capa 3 para obtener un mejor rendimiento de su red ya que estos  reducen el overhead de la red y minimizan el tamaño de los dominios de difusión.

Además, los túneles de capa 3 proporcionan capacidades de enrutamiento, permitiendo de ese modo controlar el tráfico en cada segmento, así como proporcionar queuing, traffic shaping y QoS.

Si el túnel estará transmitiendo información sensible, como datos personales, de la tarjetas de crédito, etc, debe encriptarse el tráfico. RouterOS soporta desde un cifrado sin estado MPPE 128 hasta el cifrado AES de 256 bits.

## ¿Qué es SSL/TLS?
SSL (Secure Sockets Layer) y su sucesor TLS (Transport Layer Security) son protocolos criptográficos que operan por encima de la capa de transporte (sobre TCP) y que le dan a una conexión tres propiedades:

* **Confidencialidad**: el tráfico viaja cifrado, de modo que si alguien lo intercepta no puede leerlo.
* **Integridad**: se detecta si los datos fueron modificados en el camino (mediante códigos de autenticación de mensajes).
* **Autenticación**: el cliente puede verificar la identidad del servidor (y opcionalmente el servidor la del cliente) mediante certificados digitales emitidos por una Autoridad Certificadora (CA).

El proceso se resume en un **handshake** (negociación inicial): cliente y servidor acuerdan la versión del protocolo y el conjunto de algoritmos de cifrado (*cipher suite*) a usar, el servidor presenta su certificado para que el cliente lo valide, y ambas partes generan de forma segura una clave de sesión simétrica (más rápida que la criptografía asimétrica) con la que se cifrará el resto de la comunicación.

TLS es la base de HTTPS (navegación web segura) y, como se ve más abajo, también es la base de protocolos VPN como SSTP y del modo de clave pública de OpenVPN. Cuando una VPN "usa SSL/TLS" significa que reutiliza este mismo mecanismo de cifrado y autenticación por certificados en lugar de inventar uno propio, lo cual le da robustez y le permite camuflarse como tráfico HTTPS normal (por eso suele viajar por el puerto TCP 443).

## Point to Point Tunneling Protocol (PPTP)
PPTP es un túnel que permite transportar tráfico IP usando PPP. El propósito de este protocolo es hacer conexiones seguras bien administradas entre routers, así como entre routers y clientes PPTP. Los clientes están disponibles y/o incluidos en casi todos los sistemas operativos, incluido Windows.

PPTP opera en el puerto TCP 1723 y es uno de los protocolos VPN más comunes y más sencillo de configurar. Es particularmente útil para aplicaciones en las cuales la velocidad es fundamental, como streaming de audio o video, o en dispositivos más antiguos y lentos, con procesadores más limitados.

Sin embargo, está expuesto a serias vulnerabilidades de seguridad, pues sus protocolos de autenticación, MS-CHAP-v1/v2, son fundamentalmente inseguros, y han sido descifrados en análisis de seguridad una y otra vez desde que se introdujeron, motivo por el cual no es recomendable la implementación de VPNs con PPTP, excepto en los casos donde la seguridad es absolutamente prescindible.
### Ventajas
* Rápido
* Soportado en dispositivos más antiguos

### Desventajas
* Menos seguro

### Configuración en RouterOS v6
Servidor PPTP:
```
/interface pptp-server server
set enabled=yes default-profile=default-encryption

/ppp secret
add name=usuario1 password=clave123 service=pptp local-address=10.0.0.1 remote-address=10.0.0.2
```

Cliente PPTP:
```
/interface pptp-client
add name=pptp-out1 connect-to=200.1.1.1 user=usuario1 password=clave123 disabled=no
```

## Layer 2 Tunneling Protocol (L2TP)
L2TP (Layer 2 Tunneling Protocol) es un protocolo utilizado por redes privadas virtuales que fue diseñado por un grupo de trabajo de IETF (RFC 2661), como mejora de los protocolos L2F (Layer 2 Forwarding Protocol ) y PPTP (Protocolo de Tunelización Punto a Punto). L2TP puede ser dirigido a través de un túnel por Internet hasta un punto remoto determinado y define su propio protocolo de establecimiento de túneles, basado en L2F.

El protocolo L2F (Layer 2 Forwarding) fue diseñado para establecer túneles de tráfico desde usuarios remotos hasta sus sedes corporativas. La principal diferencia entre PPTP y L2F es que, como el establecimiento de túneles de L2F no depende de IP (Internet Protocol), es capaz de trabajar directamente con otros medios, como Frame Relay o ATM. Al igual que PPTP, L2F utiliza el protocolo PPP para la autenticación del usuario remoto, pero también permite implementar otros sistemas de autenticación como TACACS+ (Terminal Access Controller Access Control System) o RADIUS (Remote Authentication Dial-In User Service). 

L2TP incluye los mecanismos de autenticación de PPP, PAP y CHAP, de modo similar a PPTP, soporta la utilización de estos protocolos de autenticación, como TACACS+ y RADIUS.

### Agregando seguridad de L2TP
A pesar de que L2TP ofrece un acceso económico, con soporte multiprotocolo y acceso a redes de área local remotas, no presenta unas características criptográficas. 

Sólo se realiza la operación de autenticación entre los puntos finales del túnel, pero no para cada uno de los paquetes que viajan por él. Esto puede dar lugar a suplantaciones de identidad en algún punto interior al túnel.
Sin comprobación de la integridad de cada paquete, sería posible realizar un ataque de denegación del servicio por medio de mensajes falsos de control que den por acabado el túnel L2TP o la conexión PPP subyacente.
L2TP no cifra en principio el tráfico de datos de usuario, lo cual puede dar problemas cuando sea importante mantener la confidencialidad de los datos.
A pesar de que la información contenida en los paquetes PiPP puede ser cifrada, este protocolo no dispone de mecanismos para generación automática de claves, o refresco automático de claves. Esto puede hacer que alguien que escuche en la red y descubra una única clave tenga acceso a todos los datos transmitidos.
A causa de estos inconvenientes, el grupo del IETF que trabaja en el desarrollo de PPP consideró la forma de solventarlos. Ante la opción de crear un nuevo conjunto de protocolos para L2TP del mismo estilo de los que se están realizando para IPSec, y dado la duplicación del trabajo respecto al propio grupo de desarrollo de IPSec que supondría, se tomó la decisión de utilizar los propios protocolos IPSec para proteger los datos que viajan por un túnel L2TP.

L2TP es en realidad una variación de un protocolo de encapsulamiento IP. Un túnel L2TP se crea encapsulando una trama L2TP en un paquete UDP, el cual es encapsulado a su vez en un paquete IP, cuyas direcciones de origen y destino definen los extremos del túnel. Siendo el protocolo de encapsulamiento más externo IP, los protocolos IPSec pueden ser utilizados sobre este paquete, protegiendo así la información que se transporta por el túnel. 

### Configuración en RouterOS v6
Servidor L2TP (con IPSec para cifrar, ya que L2TP solo no cifra):
```
/interface l2tp-server server
set enabled=yes use-ipsec=yes ipsec-secret=claveCompartida default-profile=default-encryption

/ppp secret
add name=usuario1 password=clave123 service=l2tp local-address=10.0.0.1 remote-address=10.0.0.2
```

Cliente L2TP:
```
/interface l2tp-client
add name=l2tp-out1 connect-to=200.1.1.1 user=usuario1 password=clave123 use-ipsec=yes ipsec-secret=claveCompartida disabled=no
```

## Secure Socket Tunneling Protocol (SSTP)
SSTP es un protocolo VPN que proporciona un mecanismo para transportar el tráfico PPP a través de un canal SSL/TLS, desarrollado por Microsoft, que también está disponible para usuarios de Linux y Mac 

SSTP funciona estableciendo una conexión segura entre un cliente VPN y un servidor VPN. Básicamente, el protocolo crea un "túnel" seguro entre el cliente y el servidor encriptando todo el tráfico que pasa a través de ese túnel.

SSTP utiliza el canal SSL/TLS (Secure Socket Layer/Transport Layer Security) a través del puerto TCP 443 y está diseñado para proteger el tráfico y los datos en línea, y se considera una opción mucho más segura que PPTP o L2TP/IPSec.

SSL/TLS proporciona seguridad a nivel de transporte con negociación de claves, cifrado y verificación de integridad del tráfico. El uso de SSL/TLS sobre el puerto TCP 443 permite que SSTP pase a través de prácticamente todos los firewalls y servidores proxy.

### Configuración en RouterOS v6
SSTP necesita un certificado (porque se apoya en TLS, como se explicó antes). Primero se genera/importa el certificado y luego se habilita el servidor:
```
/certificate
add name=sstp-server-cert common-name=sstp-server key-usage=tls-server days-valid=3650
sign sstp-server-cert

/interface sstp-server server
set enabled=yes certificate=sstp-server-cert default-profile=default-encryption

/ppp secret
add name=usuario1 password=clave123 service=sstp local-address=10.0.0.1 remote-address=10.0.0.2
```

Cliente SSTP:
```
/interface sstp-client
add name=sstp-out1 connect-to=200.1.1.1 user=usuario1 password=clave123 disabled=no
```

## Open VPN (OVPN)
Con OpenVPN, puede hacer un túnel de cualquier subred IP o adaptador virtual de Ethernet en un solo puerto UDP o TCP. Utiliza todas las funciones de cifrado, autenticación y certificación de la biblioteca OpenSSL para proteger el tráfico de su red privada mientras transita por Internet.

OpenVPN proporciona soluciones VPN flexibles para proteger sus comunicaciones de datos, ya sea para conexiones privadas site to site vía Internet, acceso remoto para los empleados, seguridad de IoT o para los centros de datos en red en la nube. 

OpenVPN admite el cifrado convencional utilizando una clave secreta previamente compartida (modo de clave estática) o seguridad de clave pública (modo SSL/TLS) utilizando certificados de cliente y servidor. OpenVPN también admite túneles TCP/UDP no encriptados.

Típicamente, OpenVPN usa UDP como su protocolo de transporte. El conocido puerto UDP para el tráfico OpenVPN es 1194.  Además, OpenVPN se puede configurar para usar TCP como su protocolo de transporte. El conocido puerto TCP para el tráfico OpenVPN es 1194.

### Configuración en RouterOS v6
En modo SSL/TLS con certificados (recomendado frente al modo de clave estática):
```
/certificate
add name=ovpn-server-cert common-name=ovpn-server key-usage=tls-server days-valid=3650
sign ovpn-server-cert

/interface ovpn-server server
set enabled=yes certificate=ovpn-server-cert cipher=aes256 auth=sha1 port=1194

/ppp secret
add name=usuario1 password=clave123 service=ovpn local-address=10.0.0.1 remote-address=10.0.0.2
```

Cliente OpenVPN:
```
/interface ovpn-client
add name=ovpn-out1 connect-to=200.1.1.1 user=usuario1 password=clave123 certificate=cliente-cert cipher=aes256 disabled=no
```