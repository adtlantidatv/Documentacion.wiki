A arquitectura WebRTC de adtlántida inicialmente (e unha vez descartada a opción do Gstreamer SDK for Android despois de diversas probas) foi implementada cos seguintes softwares:

-[Socket.io](http://socket.io) e [node.js](http://node.js) como signaling, incoporado como código á mediateca, e seguindo as instruccións de interacción coas librerías de [Muazkhan](https://github.com/muaz-khan) (o noso grande inspirador no código) para realizar o live-streaming con [webRTCbroadcasting](https://github.com/muaz-khan/WebRTC-Experiment/tree/master/webrtc-broadcasting).

-[Stuntman](http://www.stunprotocol.org) como STUN server empregando o porto 3478 nunha máquina virtual propia da máquina servidora.Póde-se descargar o software desde o site que enlazamos.

-[ReTurn Server](http://www.rtcquickstart.org/ICE-STUN-TURN-server-installation) como TURN Server, empregando o porto TLS modo auth/encriptado 5349. Este software pode encontrar-se nos repositorios de Debian, que é o sistema operativo que temos instalado en todas as máquinas virtuais (excepto a do media-server), incluindo a da mediateca onde está instalado na nosa arquitectura.

-En canto ao media server estivemos a facer probas para decidirnos entre Asterisk, Telepresence...Nengún deles funcionou de xeito correcto como MCU.Son softwares pensados para funcións de VOIP que están tentando adaptarse ao novo estándar.Temos unha máquina virtual propia para facer os testes.Tamén temos creada unha máquina virtual en cesión a Muazkhan en agradecemento polas librerías de código tan brillantes que escribiu, e que empregamos nesta primeira implementación webRTC de adtlántida.As súas tentativas con Licode non avanzaron ben.

Consultando no foro de debate discusswebRTC Lulop da comunidade [Kurento] (http://www.kurento.org/) recomendounos o seu software.Tras facer seguimento do seu desenvolvemento como testers, coa inclusión de one-to-many calls, finalmente incluímo-lo como media-server na nosa arquitectura e emprendimos a sustitución das librerías de Muazkhan polas de Kurento. O exemplo base do que partimos é [este] (http://www.kurento.org/docs/5.0.3/tutorials/node/tutorial-3-one2many.html).A información sobre a instalación do media-server pódese atopar [aquí] (http://kurento.com/docs/current/installation_guide.html).E sobre a súa configuración [aquí](http://kurento.com/docs/current/mastering/advanced_installation_guide.html).O media-server instalámo-lo sobre ubuntu server por ser recomendado pola comunidade.

Isto permítenos dar a opción de grabar directamente na mediateca os live-streamings emitidos no formato libre webm.O obxecto RecorderEndPoint de Kurento é o utilizado para isto, polo que engadímolo ao exemplo one-to-many call do que partíamos como poderedes ver no código recollido neste github. Nun futuro se así o desexaramos esta arquitectura permitirianos engadir filtros no seu paso polo media-server ao vídeo ou audio emitidos, por exemplo, como se pode ver neste diagrama.

![RTC_session_pipeline] (http://www.kurento.org/docs/4.2.2/_images/RTC_session_pipeline.png)

[Aquí](http://blog.adtlantida.tv/wp-content/uploads/2015/01/adtlantida-informe4UNIA.pdf) deixamos tamén o informe da evolución do proceso escrito unha semana antes de conseguir grabar con éxito o live-streaming a través do media server :).Actualmente o STUN server e o TURN server non son precisos, debido a instalación do media-server que, sendo opcional para o funcionamento do webRTC, permite sustituir as funcións deses servers, aumentar o número de viewers/listeners soportados, grabar directamente as emisións e incluso incluír filtros :)


