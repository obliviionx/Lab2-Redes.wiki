# Verifique que haya conectividad entre las PCs pertenecientes a la misma VLAN. ¿Qué comandos TCP/IP debe utilizar? ¿Los PCs tienen conectividad con su puerta de enlace? ¿Por qué? ¿Existe conectividad entre PCs pertenecientes a VLAN distintas? ¿Por qué? Capture la verificación realizada.

Para verificar la conectividad utilizamos el comando ping con la dirección IP del pc que se encuentra en la misma VLAN. En este caso, desde el PC 2 y el PC 5 en el command propmpt escribimos ping 10.8.15.24.

![image](https://user-images.githubusercontent.com/87861344/192400708-b76579c5-1f17-45e4-bbb5-773c17858b27.png)

Para el VLAN de tecnología lo hicimos desde el PC 1 y el PC 4.

![image](https://user-images.githubusercontent.com/87861344/192401244-9d547e39-afd9-434d-bfba-c6e6f6846fe3.png)

Por último, para la VLAN de tesorería el PC 3 y el PC 6.

![image](https://user-images.githubusercontent.com/87861344/192401689-8b321730-9610-461d-95cb-82d67bd468e1.png)


Los PCs sí tienen conectividad con su puerta de enlace debido a que es la ruta que se le asigna a un equipo y tiene como función enviar cualquier paquete del que no conozca por cuál interfaz enviarlo y no esté definido en las rutas del equipo, enviando el paquete por la ruta predeterminada. Además, sí existe conectividad entre PCs pertenecientes a VLAN distintas gracias a la comunicación intra VLAN.

