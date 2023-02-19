# Se requiere asignación dinámica y/o estática?¿Dónde?¿Traducción de direcciones de forma dinámica y/o estático y/o por puertos? ¿En qué terminales se deben configurar los servicios requeridos?
## R// para el desarrollo de la red se necesita asignación dinámica de las IP's en las dos intranet de la topología, de la misma forma la traducción será de forma dinámica mediante el método NAT configurado en los Reuters, los terminales que deben ser configurados son los router 
# ¿Qué servicio IPv4 se debe configurar?
## los servicios IPv4 que se tuvieron que configurar fueron la asignacion dinamica de la IP's mediante el protocolo DHCP y el protocolo HTTP
# ¿En qué interfaces se deben configurar OSPF o EIGRP (no RIP)y/o rutas estáticas?
## R// la configuración de el protocolo de routing EIGRP la realizamos en todos los routers de la topología
# SERVICIOS DE RED CONFIGURADOS
## DHCP 
1. lo primero que hicimos en la configuración de el DHCP fue agregar los rangos de las IP en el servidor físico que utilizaría cada VLAN.
2. luego le definimos un default gateway para el servidor 
3. para permitir el acceso al servidor DHCP lo realizamos desde un llamado desde el router a la interfaz utilizando el comando ip helper-address
## DNS
1. 
#  flujo bidireccional 