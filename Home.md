1. Monte la topología lógica en la sala de redes emulado (topología física) en CISCO Packet Tracer. Utilice los modelos de Switch CISCO Serie 2960 y Router Cisco 2811.

![image](https://user-images.githubusercontent.com/87861344/192397029-2e0abd58-6bea-468c-bde3-b8cda8a58d82.png)


2. Verifique que se haya asignado correctamente las direcciones IP a cada una de las interfaces NIC de los PCs. ¿Qué comando TCP/IP debe utilizar? Capture la verificación realizada.

Para verificar realizamos el comando ipconfig.

PC1


![Captura de Pantalla 2022-09-26 a la(s) 6 25 10 p  m](https://user-images.githubusercontent.com/93276000/192397933-7754919a-711b-4bf0-82bb-6d832043726f.png)



PC2

![Captura de Pantalla 2022-09-26 a la(s) 6 28 49 p  m](https://user-images.githubusercontent.com/93276000/192398281-c9763c99-5140-4b36-9ba4-9808d258958c.png)

 
 
PC3

![Captura de Pantalla 2022-09-26 a la(s) 6 29 40 p  m](https://user-images.githubusercontent.com/93276000/192398373-4dcc80dc-34b8-452a-98ef-e57797937777.png)

 
 
PC4

![Captura de Pantalla 2022-09-26 a la(s) 6 30 04 p  m](https://user-images.githubusercontent.com/93276000/192398414-6e4ca92a-caed-43fd-a92c-3549a7bb80a9.png)

 
PC5
  
![Captura de Pantalla 2022-09-26 a la(s) 6 30 42 p  m](https://user-images.githubusercontent.com/93276000/192398487-8dc27525-8ddc-4e15-8dfe-6b6bf96b2333.png)

 
PC6

![Captura de Pantalla 2022-09-26 a la(s) 6 31 26 p  m](https://user-images.githubusercontent.com/93276000/192398556-d0e4d28d-31aa-4652-ac0f-5ba48df706de.png)



3. Verifique que se hayan creado y configurado correctamente las VLANs. ¿Qué comando CISCO debe utilizar? Capture la verificación realizada.

Utilizamos el comando show vlan brief. 

SW1


![Captura de Pantalla 2022-09-26 a la(s) 6 33 27 p  m](https://user-images.githubusercontent.com/93276000/192398736-8ed397ed-7b67-445d-8681-51d132e69614.png)

SW2


![Captura de Pantalla 2022-09-26 a la(s) 6 45 55 p  m](https://user-images.githubusercontent.com/93276000/192399900-432f6c9a-8fd6-4fbf-b3e0-b2646a682009.png)

SW3


![Captura de Pantalla 2022-09-26 a la(s) 6 52 20 p  m](https://user-images.githubusercontent.com/93276000/192400606-68356aab-1585-49ea-9b9b-5a835e9309c8.png)


4. Verifique que haya conectividad entre las PCs pertenecientes a la misma VLAN. ¿Qué comandos TCP/IP debe utilizar? ¿Los PCs tienen conectividad con su puerta de enlace? ¿Por qué? ¿Existe conectividad entre PCs pertenecientes a VLAN distintas? ¿Por qué? Capture la verificación realizada.
Para verificar la conectividad utilizamos el comando ping con la dirección IP del pc que se encuentra en la misma VLAN. En este caso, desde el PC 2 y el PC 5 en el command propmpt escribimos ping 10.8.15.24.

![image](https://user-images.githubusercontent.com/87861344/192400708-b76579c5-1f17-45e4-bbb5-773c17858b27.png)

Para el VLAN de tecnología lo hicimos desde el PC 1 y el PC 4.

![image](https://user-images.githubusercontent.com/87861344/192401244-9d547e39-afd9-434d-bfba-c6e6f6846fe3.png)

Por último, para la VLAN de tesorería el PC 3 y el PC 6.

![image](https://user-images.githubusercontent.com/87861344/192401689-8b321730-9610-461d-95cb-82d67bd468e1.png)



