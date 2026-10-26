
# Características

**ctOS // Global Official Sec-Grid** es una aplicación web de mapas con una interfaz visual ciberpunk, inspirada en la estética de Watch Dogs.

Esta página describe las funciones documentadas en el README del proyecto. La disponibilidad exacta de cada función puede depender de la versión desplegada.

## Interfaz y visualización cartográfica

- **Estética ciberpunk:** interfaz visual inspirada en terminales de ciencia ficción.
- **Filtros visuales:** ajustes de color, contraste, saturación e inversión de tonos para modificar la apariencia del mapa.
- **Diseño adaptable:** interfaz pensada para ordenadores, teléfonos y tabletas.

## Búsqueda de lugares

El proyecto documenta el uso de Nominatim para la geocodificación.

- Búsqueda de lugares mediante texto.
- Sugerencias de búsqueda con autocompletado.
- Priorización de resultados según la región visible del mapa.
- Consulta de información asociada a un punto seleccionado mediante geocodificación inversa.

La disponibilidad y precisión de los resultados dependen de los datos y servicios utilizados.

## Navegación y rutas

El README documenta la integración con OSRM para calcular rutas vehiculares.

Entre las funciones descritas se encuentran:

- Cálculo de rutas.
- Indicaciones de maniobras.
- Estimaciones de duración y distancia.
- Visualización de la posición del usuario mediante geolocalización del navegador.

Estas funciones requieren comprobar que los servicios correspondientes estén disponibles y que el usuario conceda los permisos necesarios cuando se soliciten.

## Favoritos y almacenamiento

El proyecto documenta:

- Almacenamiento de lugares favoritos mediante `localStorage`.
- Uso de la Cache API para guardar recursos cartográficos.

El almacenamiento local depende del navegador, del espacio disponible y de las políticas de almacenamiento del dispositivo.

**Importante:** guardar recursos en caché no garantiza que toda la aplicación funcione sin conexión.

## Tecnologías documentadas

- HTML5
- CSS3
- JavaScript
- Leaflet
- OpenStreetMap
- Nominatim
- OSRM
- Cache API
- `localStorage`
- Web App Manifest para la configuración PWA

## Funciones pendientes de verificar

Antes de considerar esta lista como una garantía de funcionamiento, hay que comprobar en la versión actual:

- Qué funciones están activas en la web publicada.
- Qué proveedores y servicios se encuentran disponibles.
- Si el modo sin conexión funciona después de cerrar y volver a abrir la aplicación.
- Si todas las funciones están disponibles en dispositivos móviles.
- Qué permisos solicita la aplicación y cuándo los utiliza.
