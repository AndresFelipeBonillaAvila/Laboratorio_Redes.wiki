# METODOLOGIA 
## Objetivos: 
*   Recordar los conceptos relacionados con redes LAN e IPv4.
*  Construir redes LAN-WAN basadas en IPv4 utilizando subnetting-VLSM.
*   Configurar los servicios IPv4 DHCP, NAT y ACL en redes LAN construidas.
*   Reconocer  y  configurar el  protocolo  de  enrutamiento EIGRP/OSPFen  las  interfaces  requeridas  para  el enrutamiento de paquetes IP dentro las redes WAN.
*  Configurar el servicio informático basado en HTTP para contenidos Weby el servicio DNS.
*   Simular y analizar el flujo de datos del servicioHTTP a través de la red empresarial.
*   Sustentar los resultados obtenidos en la práctica por medio de un video.
*  Presentar una documentación del desarrollo del laboratorioen Bitbucket/github.
# MATERIALES FISICOS NECESARIO PARA LA CREACION DE LA SIMULACION
* 1 PC
* Cisco PACKET TRACER
# MATERIALES NECESARIOS PARA EL DISEÑO DE LA RED.
* 6 ROUTER 2811
* 6 SWITCHES 2960
* 1 MULTILAYER SWITCH 3650
* 3 SERVIDORES (DHCP_Server,DNS_Server,Web Server)
* 8 PC'S

#  CONFIGURACION
##  CONFIGURACION INTRANET BOG
### CONFIGURACION DHCP_Server
En esta intranet utilizamos una asignacion de IP's de forma dinamica utilizando el protocolo DHCP para que los pc (que se encuentran divididos en vlans) los PC's se asignaran una ip de acuerdo a los rangos que definimos al realizar el proceso de subneteo

![image](https://user-images.githubusercontent.com/110069945/219848196-1c82712e-4d01-45bd-9226-96676d805619.png)

En la anterior imagen podemos observar las Vlans en las que se divide esta intranet que son
* VLAN 50 Ing 172.21.0.1 - 172.21.3.255
* VLAN 100 Tech 172.21.4.1 - 172.21.7.255
* VLAN 99 Native/serverPool 172.21.8.1b - 172.21.11.255
MASCARA DE SUBRED: 255.255.255.252



