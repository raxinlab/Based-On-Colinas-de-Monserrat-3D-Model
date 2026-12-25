# Colinas de Monserrat en 3D

Prototipo 3D interactivo de una comunidad residencial en Santo Domingo. Se gira, se acerca y se recorre desde el navegador, en computadora o celular.

## Qué se puede hacer

- Saltar entre cinco vistas: General, Planta, Plaza, Residencial y Huertos.
- Tocar un edificio para ver sus pisos y su altura estimada.
- Mostrar u ocultar las casas que ya existen en la zona.

## Cómo está hecho

1. El límite y la escala se midieron sobre una imagen satelital.
2. Los edificios, calles y estanques se calcaron sobre una vista conceptual generada con IA.
3. Un script de Python construye el modelo en Blender 5.3.
4. El modelo se exporta a glTF, se comprime y se muestra con [three.js](https://threejs.org).

Todo el sitio es un solo archivo, `index.html`. Para verlo en tu equipo, ábrelo en el navegador con conexión a internet.

## Qué es real y qué es estimado

| Dato | Origen |
|---|---|
| Límite y escala | Medidos sobre satélite, aproximados |
| Posición de los edificios | Calcada de una vista conceptual |
| Alturas y número de pisos | Estimados |
| Árboles y mobiliario | Decorativos |
| Relieve | No incluido: el terreno se muestra plano |

Es una demostración técnica. No es una oferta de venta, un proyecto aprobado ni un plano profesional.

## Licencia

Copyright © 2026 Raymond Bernardo Paradell Díaz. Todos los derechos reservados.

Puedes ver el proyecto y compartir su enlace. Para copiarlo, modificarlo o reutilizarlo necesitas autorización escrita. Lee [LICENSE](LICENSE).
