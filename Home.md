# CREACIÓN DE RED DOMÉSTICA EN CISCO PACKET TRACER

## Archivo Packet Tracer

[Solución](https://unisabanaedu-my.sharepoint.com/:u:/g/personal/juanvicl_unisabana_edu_co/EQ-NDGH03wdKqWVfsQ6A7wMBdlyH-LUUO-qKQ9MyCib0Bw?e=uy7k4x)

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
El tipo de red utilizada en el desarrollo de este ejercicio es una red doméstica, que califica como red WLAN (Wireless Local Area Network) que permite el alcance de una red LAN (Local Area Network) pero utilizando el aire como medio de transmisión para la conexión de dispositivos a distancia. [2]
## Topología 
Se desarrolló una topología simple en árbol ya que el servidor se conecta a la nube, seguido por el módem que actúa como nodo central del cual se ramifican los nodos terminales (PC, portátil y smartphone). [3] 

## Especificaciones
### Arquitecturas
Se hizo uso de la arquitectura Cliente-Servidor debido a que se relacionaba por medio de las peticiones a la nube para luego realizar la petición al servidor y de esta misma forma enviar la respuesta al cliente que en nuestro caso podria ser cualquier dispositivo que estamos usando. [6]
### Servicios
Se usó el servicio DNS el cual es el sistema traductor del nombre de dominios aptos para la lectura humana a direcciones IP aptas para la lectura de la computadora. [5] 
### Modelos
Usamos el modelo TCP/IP debido a su facilidad de envio y entrega de datos, la IP es la dirección que recibe los datos y el TCP se encarga de la entrega de datis a dicha dirección IP.[7] 
### Protocolos
Se hizo uso del DHCP, el cual otorga la dirección IP y el servicio HTTP que permite el manejo de Paginas web. [4] 

## Desarrollo 

### Creación de la topología

Para empezar, se agregaron los nodos seleccionados al espacio de trabajo y se realizaron las conexiones necesarias. El servidor de conectó por medio de un cable de cobre directo de la interfaz FastEthernet0 a la interfaz Ethernet de la nube. La nube se conectó de la interfaz coaxial al puerto 0 del módem. Posteriormente el puerto 1 del módem se conectó a la interfaz de internet del router inalámbrico igualmente por cable de cobre. Por último el PC necesitó un cable de conexión directa que salió de la interfaz Ethernet0 a la interfaz Ethernent 1 del router.


<img width="373" alt="Captura" src="https://user-images.githubusercontent.com/78554835/183795352-380a74ba-e92c-4d5b-9b04-133b7dca551e.PNG">



### Configuración de los dispositivos

En primer lugar se realizó la configuración del router inalámbrico creando la red doméstica. Se le proporcionó un nombre, se habilitó el protocolo DHCP y se asigno una dirección IP estática al servidor DNS.[1]

En segundo lugar, pestaña de vista física  se configuró el portátil extrayendo el módulo Ethernet en el costado en la pestaña de vista física e instalando el módulo inalámbirco WPC300N en su lugar. Seguido de esto, en la pestaña de escritorio se accedió a la configuración de PC inalámrbrica en la que se conectó el portátil a la red doméstica creada anteriormente.[1]

Para la configuración de la PC se seleccionó en el escritorio la pestaña de configuración IP. Estando en esa pestaña, se habilitó el protocolo DHCP para que recibiera una dirección IP asignada por el router. Para verificar el exito de este procedimiento, se ejecutó el comando ipconfig en la pestaña "Command Prompt" asegurando que la IP estuviera asignada al dispositivo.[1]

Siguiendo con la nube de Internet, en la pestaña de vista física se instalaron los módulos de conexión de módem de cable (PT-CLOUD-NM-1CX) y de conexión Ethernet de cable de cobre (CLOUD-NM-1CFE). En la pestaña de configuración se seleccióno la pestaña "CONNECTIONS" y se eligió como puerto inicial (From) "Coaxial7" y puerto final (To) "Ethernet6", los que se seleccionaron en el cableado. Por último en la opción "INTERFACE" en la configuración de Ethernet6 se eligió "Cable" como proveedor.[1]

Por último, se configuró el servidor de cisco.com. En la pestaña de servicios se seleccionó la opción "DHCP" y se activó este servicio, el nombre de grupo, gateway predeterminado, servidor DNS, dirección IP, máscara de subred y la cantidad máxima de usuarios. Despues se configuró como servidor DNS activando este servicio en la pestaña correspondiente, asignandole el nombre, la dirección y la asignación de gateway, DNS y IPv4 de manera estática, procedimiento que se repitio para la interfaz "FastEthernet con la dirección IP y la máscara de subred. [1]


## Conclusiones

Para finalizar se ejecutó el comando ping para verificar la conectividad del servidor Cisco.com


![WhatsApp Image 2022-08-10 at 9 54 20 PM](https://user-images.githubusercontent.com/78554835/184132186-2903d314-d765-4e42-bae8-8678bb305f1e.jpeg)


Y se comprobó el acceso desde los demás dispositivos:

**PC**

![WhatsApp Image 2022-08-10 at 9 54 20 PM (1)](https://user-images.githubusercontent.com/78554835/184132282-b3145e5d-9803-465b-a847-935beb5e5ddd.jpeg)


**PORTÁTIL**

![WhatsApp Image 2022-08-10 at 9 54 20 PM (2)](https://user-images.githubusercontent.com/78554835/184132257-751c1313-cf34-4587-a1c5-fb12f0fb1b33.jpeg)


**SMARTPHONE**

![WhatsApp Image 2022-08-10 at 9 54 20 PM (3)](https://user-images.githubusercontent.com/78554835/184132331-20327355-8453-4068-94d2-b7703f49cddf.jpeg)


## Desafíos

Se tuvieron dificultades con la versión de Cisco Packet Tracer ya que está no permitia acceder a la configuración completa del servidor. Por otro lado, el archivo tuvo problemas para ser exportado y no se pudo trabajar en algunos dispositivos.

# REFERENCIAS
[1] Abul, A. K. (s. f.). Packet Tracer - Creaciónn de una red simple. StuDocu. https://www.studocu.com/pe/document/universidad-tecnologica-del-peru/arquitectura-de-computadoras/1125-packet-tracer-creacion-de-una-red-simple/16798412de Luz, S. (2022, 18 mayo).
[2] de Luz, S. (2022, 18 mayo). Qué es la LAN y la WLAN en un router inalámbrico. RedesZone. https://www.redeszone.net/tutoriales/redes-cable/lan-wlan-que-es-caracteristicas/
[3] EcuRed. (s. f.). Red en árbol - EcuRed. . https://www.ecured.cu/Red_en_%C3%A1rbol
[4] OpenWebinars. (s. f.). Protocolo de red: Qué es, tipos y características . https://openwebinars.net/blog/protocolo-de-red-que-es-tipos-y-caracteristicas/.
[5] AWS. (s. f.). ¿Qué es DNS? . https://aws.amazon.com/es/route53/what-is-dns/.
[6] Tecnologias Información. (s. f.). La arquitectura de servidores: Cliente-Servidor y Multicapa . https://www.tecnologias-informacion.com/arquitectura-servidores.html.
[7] Avast. (s. f.). ¿Qué es TCP/IP y cómo funciona? . https://www.avast.com/es-es/c-what-is-tcp-ip#topic-1.
