Esta é unha traducción do artigo [Introduction to WebRTC architecture](https://developer.mozilla.org/en-US/docs/Web/Guide/API/WebRTC/WebRTC_architecture#The_entire_exchange_in_a_complicated_diagram) que crimos necesario traducir. WebRTC é unha tecnoloxía nova e toda información ao respecto é máis que benvida. WebRTC ten múltiples partes que para a xente que está comezando pode resultar un pouco frustrante e confuso. Este artigo trata de explicar dunha forma sinxela as partes que entran en acción nun servizo WebRTC.

## ICE: Interactive Connectivity Establishment:

É un framework que permite ao teu explorador conectarse con outros peers. Conectarse directamente dende un peer A a un peer B, simplemente non funciona.

Para elo o que o framework ICE fai é:

Salvar os firewalls que impiden abrir conexións
Asignar unha IP única, si como no maioría dos casos, non se conta cunha dirección IP única
Transmitir datos a través dun servidor, si o teu router non permite conectarte con outros peer directamente.
Para elo emprega as seguintes técnicas:

## STUN: Session Traversal Utilities for NAT:

É un protocolo que fai visible a túa dirección IP púiblica e determina as restriccións do teu router que poidan impedir unha conexión directa cun peer.

O cliente envía unha petición ao servidor STUN na internet que responderá coa IP pública e si o cliente é accesible baixo o NAT do router.

![STUN servidor esquema](https://mdn.mozillademos.org/files/6115/webrtc-stun.png)

## NAT:  Network Address Translation:

Emprégase para asignar unha IP pública ao teu dispositivo. O router terá unha IP pública e cada dispositivo conectado ao router terá unha IP privada. As peticións serán trasladadas dende a IP privada de cada dispositivo á IP pública do router a través dun único porto. Desta forma non precisas unha IP pública para cada dispositivo e podes ser accesible a través de internet.

Algúnsn routers poden ter restriccións sobre quén pode conectarse aos dispositivos na rede. Esto pode significar que aínda tendo unha IP pública asignada polo servidor STUN, non calqueira poida crear unha conexión. Si esto sucede, precisamos usar TURN

## TURN: Traversal Using Relays around NAT:

Algúns routers que empregan NAT teñen unha restición chamada 'Symmetric NAT'. Esto significa que algúns routers só aceptan conexións de peers cos que se conectou previamente.

TURN salva esta restición abrindo unha conexión cun servidor TURN e transmitindo toda a información a través dese servidor. Só será empregado no caso de que non haxa outra alternativa, xa que require un procesamento extra.

![SDP esquema](https://mdn.mozillademos.org/files/6117/webrtc-turn.png)

## SDP: Session Description Protocol:

É un estándar que describe o contido multimedia da conexión: resolución, formatos, códecs, encriptación, etc...
Desta forma os peers poden entenderse entre eles. Non se trata da transmisión en si mesma, senón os metadatos asociados a esta transmisión.

## Offer/Answer e Signal Channel

SIgnal Channel é simplemente un canal de comunicación (un medio para poñer en contacto) mediante o que intercambiar información antes de establecer a conexión. Pode ser un email, unha mensaxe de chat, unha páxina web, unha pomba mensaxeira... etc.

A información que é preciso intercambiar é a Offer (oferta) e Answer (Resposta) que só contén o SDP que mencionamos antes (resolución, formatos, codecs, encriptación, etc...)

Peer A, que inicia a conexión, crea unha 'Offer'. Peer A enviará esta oferta ao Peer B empregando o Signal Channel elixido. Peer B recive a oferta do Signal Channel e crea unha responsta enviándoa de novo ao Peer A a través do Signal Channel.

## Candidato ICE

Ademáis de intercambiar os metadatos do media a transmitir (SDP e Offer/Answer), os peers deben intercambiar información sobre a conexión á rede, o cal é chama Candidato ICE.
O Candidato ICE detalla os métodos dispoñibles que o peer ten para establecer a comunicación (si pode facelo directamente ou a través dun servidor TURN)

Traducción ao galego da información publicada polo equipo de desenvolvemento de mozilla:

[https://developer.mozilla.org/en-US/docs/Web/Guide/API/WebRTC/WebRTC_architecture](https://developer.mozilla.org/en-US/docs/Web/Guide/API/WebRTC/WebRTC_architecture)

Exemplos da aplicación desta arquitectura:

[https://developer.mozilla.org/en-US/docs/Web/Guide/API/WebRTC/WebRTC_architecture#The_entire_exchange_in_a_complicated_diagram](https://developer.mozilla.org/en-US/docs/Web/Guide/API/WebRTC/WebRTC_architecture#The_entire_exchange_in_a_complicated_diagram)
[http://www.kurento.org/docs/4.2.2/Architecture.html](http://www.kurento.org/docs/4.2.2/Architecture.html)
