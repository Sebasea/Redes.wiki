# CREACIÓN DE RED DOMÉSTICA EN CISCO PACKET TRACER

## Elementos de red
Para la elaboración de este laboratorio se seleccionaron los siguientes elementos:
 - Servidor-PT
 - Cloud-PT
 - Módem de cable
 - Router inalámbrico
 - PC
 - Portátil
 - Smartphone
 - Cable coaxial
 - Cable directo de cobre

## Tipo de red
El tipo de red utilizada en el desarrollo de este ejercicio es una red doméstica, que califica como red WLAN (Wireless Local Area Network) que permite el alcance de una red LAN (Local Area Network) pero utilizando el aire como medio de transmisión para la conexión de dispositivos a distancia. 
## Topología 
Se desarrolló una topología simple en árbol ya que el servidor se conecta a la nube, seguido por el módem que actúa como nodo central del cual se ramifican los nodos terminales (PC, portátil y smartphone).  

## Especificaciones
### Arquitecturas
### Servicios
### Modelos
### Protocolos

## Desarrollo 

### Creación de la topología

Para empezar, se agregaron los nodos seleccionados al espacio de trabajo y se realizaron las conexiones necesarias. El servidor de conectó por medio de un cable de cobre directo de la interfaz FastEthernet0 a la interfaz Ethernet de la nube. La nube se conectó de la interfaz coaxial al puerto 0 del módem. Posteriormente el puerto 1 del módem se conectó a la interfaz de internet del router inalámbrico igualmente por cable de cobre. Por último el PC necesitó un cable de conexión directa que salió de la interfaz Ethernet0 a la interfaz Ethernent 1 del router.


<img width="373" alt="Captura" src="https://user-images.githubusercontent.com/78554835/183795352-380a74ba-e92c-4d5b-9b04-133b7dca551e.PNG">



### Configuración de los dispositivos

En primer lugar se realizó la configuración del router inalámbrico creando la red doméstica. Se le proporcionó un nombre, se habilitó el protocolo DHCP y se asigno una dirección IP estática al servidor DNS.

En segundo lugar se configuró el portátil extrayendo el módulo Ethernet en el costado e instalando el módulo inalámbirco WPC300N en su lugar. Seguido de esto, en la pestaña de escritorio se accedió a la configuración de PC inalámrbrica en la que se conectó el portátil a la red doméstica creada anteriormente.







## Conclusiones

## Desafíos

# REFERENCIAS
- Abul, A. K. (s. f.). Packet Tracer - Creaciónn de una red simple. StuDocu. https://www.studocu.com/pe/document/universidad-tecnologica-del-peru/arquitectura-de-computadoras/1125-packet-tracer-creacion-de-una-red-simple/16798412de Luz, S. (2022, 18 mayo).
- de Luz, S. (2022, 18 mayo). Qué es la LAN y la WLAN en un router inalámbrico. RedesZone. https://www.redeszone.net/tutoriales/redes-cable/lan-wlan-que-es-caracteristicas/
- EcuRed. (s. f.). Red en árbol - EcuRed. . https://www.ecured.cu/Red_en_%C3%A1rbol