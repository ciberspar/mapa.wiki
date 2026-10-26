
# Cómo usar el mapa

Esta guía explica cómo empezar a utilizar ctOS // Global Official Sec-Grid.

La interfaz y los controles pueden variar según la versión publicada. Los pasos que dependen de un botón o control específico deben confirmarse en la aplicación actual.

## 1. Abrir la aplicación

Visita la web publicada del proyecto:

https://ciberspar.github.io/mapa/

Espera a que se cargue la interfaz y el mapa.

Si el mapa no aparece, comprueba tu conexión a Internet y vuelve a cargar la página.

## 2. Explorar el mapa

Utiliza los controles cartográficos disponibles para explorar distintas zonas.

En una interfaz basada en Leaflet, los gestos habituales son:

- Arrastrar el mapa para desplazarte.
- Utilizar los controles de zoom, si están disponibles.
- En dispositivos táctiles, usar los gestos compatibles con el mapa.

La disponibilidad de cada control debe comprobarse en la versión publicada.

## 3. Buscar un lugar

El proyecto documenta una función de búsqueda basada en Nominatim.

1. Localiza el campo de búsqueda, si está disponible.
2. Escribe el nombre de un lugar o una dirección.
3. Espera a que aparezcan los resultados.
4. Selecciona el resultado que corresponda al lugar buscado.

Los resultados dependen de los datos disponibles en el servicio de búsqueda.

## 4. Consultar un punto del mapa

El README describe una función de geocodificación inversa.

En las versiones que incluyan este control, selecciona un punto del mapa para consultar la información geográfica asociada.

La información devuelta puede ser aproximada y no necesariamente identifica una dirección exacta.

## 5. Consultar rutas

El proyecto documenta el cálculo de rutas mediante OSRM.

Si la función está disponible en la versión que utilizas:

1. Abre la herramienta de rutas.
2. Indica el origen y el destino mediante los controles disponibles.
3. Solicita el cálculo de la ruta.
4. Revisa el recorrido y las estimaciones que se muestren.

Las rutas, distancias y duraciones son estimaciones. Pueden variar según los datos cartográficos y el servicio de enrutamiento.

No se debe asumir que existe navegación GPS giro a giro en tiempo real sin verificar su funcionamiento.

## 6. Usar la ubicación del dispositivo

La aplicación documenta el uso de la API de geolocalización del navegador.

Si decides utilizar esta función:

1. Activa el control de ubicación, si está disponible.
2. Revisa el permiso solicitado por el navegador.
3. Concede el permiso únicamente si deseas compartir tu ubicación con la aplicación.

La precisión depende del dispositivo, los permisos y las condiciones de recepción de la ubicación.

## 7. Guardar lugares favoritos

El README documenta el almacenamiento de favoritos mediante `localStorage`.

Si esta función aparece en tu versión:

1. Selecciona el lugar que deseas guardar.
2. Utiliza el control disponible para añadirlo a favoritos.
3. Abre la sección de favoritos para consultar los lugares guardados.

Los favoritos almacenados localmente no necesariamente se sincronizan entre dispositivos o navegadores.

## 8. Uso sin conexión

El proyecto documenta el uso de la Cache API para almacenar recursos cartográficos.

La disponibilidad sin conexión depende de qué recursos se hayan guardado y de cómo esté implementada la caché.

Para comprobar esta función, carga primero la aplicación con conexión y prueba después qué contenido continúa disponible sin conexión.

No se garantiza que las búsquedas, el cálculo de rutas o todos los mapas funcionen sin Internet.

## Solución de problemas

### El mapa no carga

- Comprueba tu conexión.
- Recarga la página.
- Comprueba si el servicio cartográfico está disponible.

### La búsqueda no devuelve resultados

- Revisa el texto introducido.
- Prueba con un nombre de lugar más específico.
- Comprueba la disponibilidad del servicio de búsqueda.

### No puedo ver mi ubicación

- Comprueba los permisos de ubicación del navegador.
- Revisa si el dispositivo puede obtener una posición.
- Comprueba si la aplicación se ejecuta en un contexto compatible con la geolocalización.

### No aparecen rutas

- Comprueba que el origen y el destino sean válidos.
- Revisa tu conexión.
- Comprueba la disponibilidad del servicio de rutas.

### El mapa no funciona sin conexión

No todos los recursos y servicios se pueden utilizar sin Internet. La caché no garantiza un funcionamiento sin conexión completo.
