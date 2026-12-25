# Colinas de Monserrat en 3D

Prototipo 3D interactivo de una comunidad residencial en Santo Domingo. Se gira, se acerca y se recorre desde el navegador, en computadora o celular.

> [!IMPORTANT]
> **Este proyecto es solo un ejemplo de lo que se puede hacer.** El mapa marcado no es exacto: el límite incluye terrenos que **no pertenecen** a Colinas de Monserrat. No representa la propiedad real, sus linderos ni un plan de construcción sobre esos terrenos.

## Qué se puede hacer en el visor

- Saltar entre cinco vistas: General, Planta, Plaza, Residencial y Huertos.
- Tocar un edificio para ver sus pisos y su altura estimada.
- Mostrar u ocultar las casas que ya existen en la zona.

## Cómo está hecho

1. El límite se marcó de forma aproximada sobre una imagen satelital, y de ahí salió la escala.
2. Los edificios, calles y estanques se calcaron sobre una vista conceptual generada con IA.
3. Un script de Python construye el modelo en Blender 5.3.
4. El modelo se exporta a glTF, se comprime y se muestra con [three.js](https://threejs.org).

Todo el sitio es un solo archivo, `index.html`. Para verlo en tu equipo, ábrelo en el navegador con conexión a internet.

## Qué es real y qué es estimado

| Dato | Origen |
|---|---|
| Límite del terreno | Inexacto: incluye terrenos que no pertenecen a Colinas de Monserrat |
| Escala | Aproximada, medida sobre satélite |
| Posición de los edificios | Calcada de una vista conceptual |
| Alturas y número de pisos | Estimados |
| Árboles y mobiliario | Decorativos |
| Relieve | No incluido: el terreno se muestra plano |

Las casas grises del modelo representan construcciones que ya existen en la zona y no forman parte de ninguna propuesta.

Es una demostración técnica. No es una oferta de venta, un proyecto aprobado ni un plano profesional.

## Autoría

- **Autor:** Raymond Bernardo Paradell Martínez ([@raxinlab](https://github.com/raxinlab), [RaxLab.Tech](https://raxlab.tech))
- **Coautor:** Claude, asistente de IA de Anthropic

## Licencia

Copyright © 2026 Raymond Bernardo Paradell Martínez. Todos los derechos reservados.

Puedes ver el proyecto y compartir su enlace. Para copiarlo, modificarlo o reutilizarlo necesitas autorización escrita. Lee [LICENSE](LICENSE).
