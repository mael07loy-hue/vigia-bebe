# Vigía

Una cámara de celular a Mac (u otro celular o tableta) mediante WebRTC: el vídeo y el audio se transmiten cifrados entre los dispositivos y no se graban en la aplicación. Detecta movimiento, hace sonar una alarma o avisa sólo en pantalla, y permite hablarle al bebé.

- **Varias cámaras:** puedes ver dos o más celulares a la vez, cada uno con su nombre.
- **Varios dispositivos mirando:** la misma cámara se puede ver desde hasta 4 dispositivos al mismo tiempo (Mac, celular de mamá, celular de papá…).
- **Volver a entrar siempre funciona:** si cierras la pestaña o se cae el Wi-Fi, al volver a abrir el enlace te conecta. Ya no aparece "ya lo están viendo en otro lugar".
- **Enlace fijo:** cada celular conserva su enlace aunque recargues la página o detengas la cámara; quien mira se reconecta solo.

## Publicarla y usarla

1. Sube la carpeta a un alojamiento **HTTPS** (por ejemplo, GitHub Pages, Netlify o Cloudflare Pages). No la abras como `file://` ni desde un sitio `http://`: iPhone y Android sólo permiten cámara y micrófono en una página segura.
2. Abre la URL HTTPS desde el celular, selecciona **Usar este celular como cámara**, acepta los permisos y pulsa **Iniciar cámara**.
3. Copia el enlace privado que se genera y ábrelo en Safari o Chrome de la Mac (y en cualquier otro dispositivo que quieras). El identificador vive en el fragmento (`#…`) de la URL, por lo que el alojamiento estático no lo recibe en la petición.
4. **Para agregar otra cámara**, repite los pasos en el segundo celular y, en la Mac, pulsa **＋ Agregar una cámara** y pega su enlace. La Mac recuerda las cámaras: la próxima vez basta con **Ver cámaras**.
5. **Copiar un enlace con todas las cámaras** (aparece con 2 o más) abre todas juntas en otro dispositivo.

El enlace de cada celular es siempre el mismo. Si alguna vez lo compartiste con quien no debías, detén la cámara y pulsa **Crear un enlace nuevo**: el anterior deja de funcionar.

Para la mejor calidad práctica, el modo 1080p a 30 fps es el predeterminado. Deja el celular conectado, no bloquees la pantalla y usa una buena red Wi-Fi. El modo “Máxima compatible” intenta 4K, pero puede calentar el celular y consumir mucha batería. Mientras transmite, la página pide a iOS que no apague la pantalla (Wake Lock).

## Si en la Mac se escucha muy bajo

El sonido se amplifica en dos puntos, y ése es el orden en que conviene ajustarlo:

1. **En el celular · “Sensibilidad del micrófono” (100–600%).** Sube el audio *antes* de enviarlo, con filtro de graves, compresor y limitador. Es lo que más ayuda, porque el micrófono del iPhone capta muy bajo el sonido de una habitación en silencio. La barra de nivel del celular confirma que hay señal: si no se mueve, el problema es el permiso o el micrófono, no la Mac.
2. **En la Mac · “Volumen” (0–500%).** Amplifica lo que llega, con “Realzar sonidos suaves” activado (compresor + limitador) para oír la respiración sin que un llanto sature. La barra se mueve aunque el sonido esté silenciado: sirve para distinguir “no llega audio” de “llega y está bajo”.

Pulsa **Activar sonido** cuando entre el vídeo: el navegador exige ese primer clic. El audio va por Opus a 128 kbps con DTX desactivado, para que no recorte los sonidos suaves. El amplificador no puede vencer el límite físico de las bocinas de la Mac; sube también el volumen del sistema y baja el 500% si escuchas distorsión.

## Hablar al bebé

Con el vídeo en directo, elige la cámara y pulsa **Hablar** (o mantén la **barra espaciadora** para hablar sólo mientras la sostienes). Tu voz sólo sale por la cámara elegida. La primera vez el navegador pedirá permiso del micrófono. Tu voz sale por la bocina del celular; mientras hablas se silencian los dos micrófonos para evitar acoples. Sube el volumen del iPhone: cuando hay una captura de micrófono activa, iOS puede enrutar la voz al auricular en lugar de la bocina y se oye bajo.

## Detector de movimiento

Se ajusta **en cada dispositivo que mira y para cada cámara**, así cada quien lo deja como prefiera:

- **Detector de movimiento** (casilla): enciéndelo o apágalo por completo.
- **Sensibilidad (1–100):** a la izquierda sólo avisa con movimientos grandes; a la derecha, hasta lo más pequeño.
- **Barra en vivo con línea blanca:** la barra muestra cuánto se mueve la imagen ahora mismo y la línea blanca es el límite. Si la barra cruza la línea, avisa. Si suena por cosas pequeñas, baja la sensibilidad hasta que la barra quede por debajo de la línea con el bebé tranquilo. Cada recuadro de vídeo también lleva su propia barrita.
- **Ignorar movimientos muy breves** (activado): exige que el movimiento dure alrededor de un segundo; evita avisos por un parpadeo o una sombra rápida.
- **Cuando detecte movimiento:** *Sonar la alarma y avisar en pantalla*, o **Solo aviso visual, sin sonido**: el recuadro se marca en rojo, aparece un aviso amarillo y parpadea el título de la pestaña, pero no suena nada.
- Los cambios de luz de toda la habitación (encender una lámpara) se descuentan y no cuentan como movimiento. Entre avisos hay 6 segundos de margen.

## Alarma

- **Pausar el sonido de movimiento** 15 min, 30 min, 1 h o 2 h: durante la pausa los avisos siguen apareciendo en pantalla, sin sonar. **Reanudar sonido** la termina antes.
- **Probar alarma**: escucha cómo suena. Pulsarlo una vez también desbloquea el sonido del navegador, requisito para que la alarma pueda sonar sola más tarde.
- **Repetir hasta que la silencie** (activado): la alarma insiste hasta 90 segundos o hasta que pulses **Silenciar**.
- **Sonar si una cámara se desconecta** (activado): para un vigilabebés, quedarse sin vídeo sin saberlo es el peor fallo. Si detienes la cámara a propósito desde el celular, no suena: sólo indica "detenida".
- **Notificación del sistema**: opcional, pide permiso al activarla.
- Si una cámara se cae, quien mira la reintenta sola cada pocos segundos y vuelve en cuanto el celular regresa.

## Privacidad y alcance

- El audio y vídeo usan WebRTC (DTLS-SRTP), cifrado durante el transporte entre los navegadores. La página no guarda grabaciones ni envía fotogramas a un servidor de aplicación.
- El CDN de PeerJS y su servicio de señalización público se usan únicamente para que los dos dispositivos se encuentren. El enlace de vista contiene un secreto aleatorio; trátalo como una contraseña y no lo compartas.
- Cada celular acepta hasta 4 dispositivos mirando a la vez. Cada uno recibe su propia copia del vídeo, así que con varios mirando el celular sube más datos y se calienta más: si pasa, usa la calidad de 720p.
- En la misma Wi-Fi normalmente se conecta de forma directa. Para una conexión fiable desde otra red o datos móviles, configura un servidor TURN propio en la sección avanzada del celular; los datos TURN quedan codificados en el fragmento del enlace y no se envían al alojamiento de esta página.
- Ninguna cámara web debe ser el único mecanismo de seguridad para un niño. Comprueba que el vídeo esté transmitiendo y que haya batería/corriente antes de salir de la habitación.

## Servirla en desarrollo

Para probar la interfaz local en la Mac puede usarse cualquier servidor estático (`python3 -m http.server`), y `http://localhost` cuenta como contexto seguro para la cámara de la propia Mac. El celular sí requiere HTTPS: el alojamiento público es la ruta más simple para el uso entre celular y Mac.
