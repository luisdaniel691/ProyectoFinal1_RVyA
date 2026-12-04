# Construyendo un micromuseo inmersivo de las Reliquias de la Muerte con A-Frame y WebXR

## Introducción

Este proyecto consiste en un micromuseo web de temática fantástica inspirado en las tres Reliquias de la Muerte. La experiencia permite recorrer una sala tridimensional, apuntar a cada pieza con los controles del visor, escuchar una respuesta sonora y consultar una ficha contextual en un panel integrado en la escena.

## Tecnologías utilizadas

- **HTML5:** estructura del micromuseo y carga de los recursos.
- **CSS3:** pantalla de inicio, presentación de cierre y adaptación a diferentes tamaños de pantalla.
- **JavaScript:** selección de piezas, fichas informativas, registro de progreso, audio, partículas y reinicio.
- **A-Frame 1.5.0:** creación declarativa de la escena tridimensional, cámara, iluminación, modelos, materiales y controles.
- **WebXR:** acceso al modo inmersivo desde el navegador compatible del Meta Quest 2.
- **glTF Binary (GLB):** formato de los modelos 3D, con materiales y geometría empaquetados para la web.

## Proceso de desarrollo

El desarrollo comenzó con la definición de tres piezas y de la información que aparecería al seleccionarlas. Después se crearon modelos 3D originales en formato glTF Binary (GLB), con materiales PBR y geometría optimizada. La sala se construyó con A-Frame: piso, iluminación, pedestales, panel informativo, elementos arquitectónicos y partículas mágicas flotantes. La lógica en JavaScript gestiona la selección por ratón o por los gatillos de los controles, reproduce efectos posicionales, actualiza el contador de objetos explorados y muestra el cierre al completar la colección. La música ambiental se activa mediante el botón de inicio, respetando la política de reproducción de audio de los navegadores.

### Diseño de interacción

La experiencia inicia con una pantalla que contiene el botón **Iniciar experiencia**. Esta acción permite iniciar la música de fondo, ya que el navegador necesita una interacción explícita antes de reproducir audio. Durante el recorrido, las piezas pueden seleccionarse con el cursor en escritorio o con el apuntador de los controles VR. La ficha correspondiente se muestra en un panel integrado en la escena y se reproduce un efecto sonoro posicional.

El progreso se registra mediante un conjunto de identificadores únicos. Por eso, seleccionar varias veces el mismo elemento no aumenta el contador. Al descubrir los tres objetos, aparece el mensaje de cierre y se habilita la opción de reiniciar el recorrido.

## Resultado final

El resultado es una experiencia WebXR que puede publicarse como sitio estático HTTPS y abrirse desde el navegador de Meta Quest 2. Incluye tres modelos GLB reemplazables, música ambiental original, sonidos por pieza, control de silencio, fichas informativas, progreso sin duplicados y reinicio del recorrido. La experiencia está preparada para pruebas en el visor; la validación final de rendimiento, escala y comodidad debe realizarse físicamente en el Quest 2.

## Publicación y prueba

El proyecto está organizado como un sitio estático: basta con publicar la carpeta completa en GitHub Pages o Cloudflare Pages y utilizar la URL HTTPS resultante. En el visor se abre la dirección desde Meta Quest Browser, se inicia el audio y se entra al modo VR desde el control de A-Frame.

La estructura permite sustituir cada archivo GLB desde `assets/models/` sin cambiar la lógica de selección. También se pueden editar los textos de las fichas y reemplazar la música o los efectos desde `assets/audio/`.

## Conclusión

El proyecto demuestra que es posible construir un micromuseo inmersivo para un visor autónomo utilizando tecnologías web abiertas, sin empaquetarlo como APK ni depender de una exportación de Unity. A-Frame simplifica la composición de la escena y WebXR permite acceder a la experiencia desde el navegador del Quest 2. La arquitectura modular facilita ampliar la colección, cambiar modelos y adaptar la ambientación a otras temáticas.

---

**Nota de validación:** el proyecto queda preparado para publicación HTTPS y pruebas en el visor. La confirmación de funcionamiento físico —rendimiento, legibilidad, audio, selección y comodidad— debe realizarse en un Meta Quest 2, ya que no puede verificarse desde una vista de escritorio.
