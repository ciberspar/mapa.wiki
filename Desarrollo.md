
# Desarrollo

Esta página reúne la información técnica conocida de ctOS // Global Official Sec-Grid y explica cómo colaborar con el proyecto.

## Arquitectura general

Según el README del repositorio, la aplicación está construida con tecnologías web estándar:

- HTML5 para la estructura.
- CSS3 para la presentación visual.
- JavaScript para la lógica de la aplicación.
- Leaflet para la visualización cartográfica interactiva.

El README indica que el núcleo está diseñado para ejecutarse directamente en el navegador, sin requerir un proceso de compilación ni un entorno Node.js para su funcionamiento básico.

## Servicios y dependencias

### Leaflet

Biblioteca utilizada para construir la interfaz cartográfica interactiva.

Documentación: https://leafletjs.com/

### OpenStreetMap

Fuente cartográfica documentada por el proyecto.

Sitio web: https://www.openstreetmap.org/

Es importante respetar las condiciones de uso, atribución y disponibilidad de los servidores cartográficos.

### Nominatim

Servicio documentado para buscar lugares y convertir coordenadas en información geográfica.

Documentación: https://nominatim.org/

Las solicitudes deben respetar la política de uso del servicio.

### OSRM

Servicio documentado para el cálculo de rutas.

Documentación: https://project-osrm.org/

La disponibilidad depende de la instancia utilizada y de sus condiciones de servicio.

### APIs del navegador

El proyecto documenta el uso de:

- `navigator.geolocation` para obtener la ubicación del dispositivo.
- `localStorage` para guardar datos localmente.
- Cache API para almacenar recursos en caché.

## Estructura del proyecto

El README describe una estructura sencilla con una aplicación web principal, un manifiesto y recursos gráficos.

La estructura exacta debe verificarse en el repositorio antes de modificar archivos. No se debe asumir que los nombres de archivo documentados siguen siendo los mismos en todas las versiones.

Para consultar la estructura actual, visita:

https://github.com/ciberspar/mapa

## Ejecución y publicación

El README documenta la publicación mediante GitHub Pages.

La dirección pública indicada por el repositorio es:

https://ciberspar.github.io/mapa/

Para obtener instrucciones exactas de ejecución local, primero hay que confirmar los archivos y la configuración presentes en la versión actual.

No se debe asumir que existe un servidor, un proceso de compilación o una instalación de dependencias si el proyecto no los requiere.

## Cómo contribuir

Puedes ayudar a mejorar el proyecto de distintas maneras:

- Informar de errores reproducibles.
- Proponer mejoras de accesibilidad.
- Revisar la visualización en móviles y ordenadores.
- Mejorar la documentación.
- Comprobar la compatibilidad con distintos navegadores.
- Revisar la gestión de permisos y el almacenamiento local.

Antes de proponer una modificación importante:

1. Lee el README y las instrucciones de contribución del repositorio.
2. Comprueba cómo está implementada la función que quieres cambiar.
3. Describe el problema o la mejora.
4. Prueba los cambios antes de proponerlos.

Consulta las instrucciones de contribución:

https://github.com/ciberspar/mapa/blob/main/CONTRIBUTTING.md

## Privacidad y seguridad

Las funciones de ubicación pueden tratar información sensible sobre dónde se encuentra una persona.

Al desarrollar o modificar la aplicación:

- Solicita permisos de ubicación solo cuando sean necesarios.
- Explica claramente para qué se utiliza la ubicación.
- Evita almacenar datos personales innecesarios.
- No incluyas claves privadas ni credenciales en el código público.
- Comprueba qué información se envía a servicios externos.
- Respeta las políticas de los proveedores cartográficos y de geocodificación.

## Información técnica pendiente de confirmar

Esta documentación no garantiza:

- Una versión concreta de Leaflet o de otras dependencias.
- La disponibilidad permanente de servicios externos.
- La existencia de pruebas automatizadas.
- Una arquitectura de módulos específica.
- Un proceso de compilación o integración continua.
- La cobertura completa de pruebas en dispositivos móviles.
