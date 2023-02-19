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

### CONFIGURACION SWITCHES (SW1,SW2,SW3)
![image](https://user-images.githubusercontent.com/110069945/219851779-981c053a-2e7a-4122-9168-1892e0b1bf2e.png)

En esta imagen podemos observar una parte ilustrativa de la configuración de los switches (específicamente de el sw2) donde podemos observar como los switches estan configurados para reconocer las tres Vlans que conforman la INTRANET BOG

### CONFIGURACION PC's

![image](https://user-images.githubusercontent.com/110069945/219851976-e19fadaa-1536-4f0f-b6aa-b028bc446414.png)

En esta imagen podemos observar como este PC obtiene su dirección IP a partir de el protocolo DHCP que habíamos configurado anteriormente además de que podemos observar como la ip que le fue designada se encuentra entre los limites que habíamos establecido anteriormente ya que este computador pertenece a la VLAN 50 de ING junto con el PC 3, lo mismo ocurre con los peces que forman parte de la VLAN 100 TECH (PC 2-4) la dirección IP que se les asigna automáticamente esta entre el rango definido para su VLAN

### CONFIGURACION ROUTER BOG
![image](https://user-images.githubusercontent.com/110069945/219908110-dbdf0825-a276-4e68-b773-f8911ce0ff14.png)

En la anterior imagen podemos observar como se configuro el router que permite la salida y entrada de datos a la intranet BOG, aqui podemos observar el protocolo de routing EIGRP, y la conexión entre el router al servidor DHCPS mediante el comando ip helper-addres.

## CONFIGURACION DMZ
## CONFIGURACION INTERNET
### ISP_BOG
![image](https://user-images.githubusercontent.com/110069945/219908425-1164e7f1-c744-4fe1-a2cd-f7120c082370.png)
### ISP_FL
![image](https://user-images.githubusercontent.com/110069945/219908440-1decfabd-087a-42be-98d4-6b5c3a75a405.png)
### ISP_NET
![image](https://user-images.githubusercontent.com/110069945/219908475-232f8177-8704-40a3-ac09-feaf62d82a8a.png)
### ISP_ESP
![image](https://user-images.githubusercontent.com/110069945/219908516-dfdc3945-c118-4b20-a53e-8c5bff5867b6.png)
En las anteriores imágenes podemos observar la configuración de los cuatro router que forman la parte de internet en nuestra red, se puede ver el como se realizo el routing en cada uno de los router aunque claro en caso de los routers que se encuentran a los costados (ISP_BOG, ISP_ESP) estos no solo tienen el cuenta la network internar sino tambien tienen utilizan las networks que permiten concetar esta zona al resto de la red 

##  CONFIGURACION INTRANET MAD
