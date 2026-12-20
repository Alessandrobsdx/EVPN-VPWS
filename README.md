# EVPN-VPWS

 Dedicando a um lab de EVPN-VPWS (Ethernet VPN Virtual Private Wire Service) é uma ótima pedida para dominar o transporte ponto a ponto moderno em redes de provedores.


 ![alt text](https://github.com/Alessandrobsdx/EVPN-VPWS/blob/main/topologia.png)

 A comunicação entre o CPE14 e CPE15, será realizada pela vlan 550, dessa vez não teremos switch direto pelo porta dos PES (eVOS) e (eVOS2).

 Vamos verificar as configurações do (eVOS).
 
  ![alt text](https://github.com/Alessandrobsdx/EVPN-VPWS/blob/main/evos.png)
  

 Configurações do (eVOS2).
 
  ![alt text](https://github.com/Alessandrobsdx/EVPN-VPWS/blob/main/evos2.png)


Lembrando que ainda que nos temos que adicionar um flag no bgg evpn signaling.

  ![alt text](https://github.com/Alessandrobsdx/EVPN-VPWS/blob/main/evos-bgp.png)

  ![alt text](https://github.com/Alessandrobsdx/EVPN-VPWS/blob/main/evos2-bgp.png)


Checando bgp em ambos os PES.


 ![alt text](https://github.com/Alessandrobsdx/EVPN-VPWS/blob/main/evos-bgp-evpn.png)

  ![alt text](https://github.com/Alessandrobsdx/EVPN-VPWS/blob/main/evos2-bgp-evpn.png)

Agora vamos verificar se o evpn esta up.


 ![alt text](https://github.com/Alessandrobsdx/EVPN-VPWS/blob/main/evos-vpws.png)

  ![alt text](https://github.com/Alessandrobsdx/EVPN-VPWS/blob/main/evos2-vpws.png)


  Nos CPES vamos fazer teste de ping entre ambos se e pegar o arp.

   ![alt text](https://github.com/Alessandrobsdx/EVPN-VPWS/blob/main/CPE14.png)

  ![alt text](https://github.com/Alessandrobsdx/EVPN-VPWS/blob/main/CPE15.png)


  
