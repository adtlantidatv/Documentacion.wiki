A arquitectura WebRTC de adtlántida está implementada cos seguintes softwares:

-[Socket.io](http://socket.io) e [node.js](http://node.js) como signaling, incoporado como código á mediateca, e seguindo as instruccións de interacción coas librerías de [Muazkhan](https://github.com/muaz-khan) (o noso grande inspirador no código) para realizar o live-streaming con [webRTCbroadcasting](https://github.com/muaz-khan/WebRTC-Experiment/tree/master/webrtc-broadcasting).

-[Stuntman](http://www.stunprotocol.org) como STUN server empregando o porto 3478 nunha máquina virtual propia da máquina servidora.Póde-se descargar o software desde o site que enlazamos.

-[ReTurn Server](http://www.rtcquickstart.org/ICE-STUN-TURN-server-installation) como TURN Server, empregando o porto TLS modo auth/encriptado 5349. Este software pode encontrar-se nos repositorios de Debian, que é o sistema operativo que temos instalado en todas as máquinas virtuais, incluindo a da mediateca onde está instalado na nosa arquitectura.

-En canto ao media server estamos a facer probas para decidirnos entre Asterisk ou Licode.Temos unha máquina virtual propia para facer os testes.

Tamén temos creada unha máquina virtual en cesión a Muazkhan en agradecemento polas librerías de código tan brillantes que escribiu, e que empregamos en adtlántida.

