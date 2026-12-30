# laguna-escondida-360

Panorámicas aéreas 360° de Laguna Escondida (Pehuenco, Lonquimay, Araucanía, Chile).
*Interactive 360° aerial panoramas of Laguna Escondida (Pehuenco, Lonquimay, Chile).*

**Visor / viewer:** https://pelayoflex.github.io/laguna-escondida-360/

## Contenido
| Escena | Fotos | Posición (WGS84) | Altura sobre el despegue |
|---|---|---|---|
| E1 | DJI Mini 2, serie 100_0209 (26 fotos) | 38.47332°S, 70.98661°W | 496 m |
| E2 | DJI Mini 2, serie 100_0206 (26 fotos) | 38.47715°S, 70.98363°W | 301 m |
| E3 | DJI Mini 2, serie 100_0215 (26 fotos) | 38.47760°S, 70.98438°W | 82 m |

- Fotos del 20 de diciembre de 2023, tomadas desde un punto fijo por escena (rotación del cardán; no es un levantamiento fotogramétrico).
- Unión con Hugin 2023.0 (cpfind, autooptimiser, nona) y verdandi. Error medio de los puntos de control: 0,36 px (E1), 0,61 px (E2), 0,81 px (E3).
- Las fotos sobre el agua no tienen textura para unirse; se ubicaron con el EXIF del dron, corregido con sus vecinas. Cerca del nadir hay costuras leves sobre el agua por el reflejo del sol.
- Cielo sobre ~35° de elevación no fotografiado: rellenado con un tono uniforme; el visor limita la vista hacia arriba (maxPitch 36°).
- Norte según el rumbo del cardán (declinación WMM2020 ≈ +4° E), girado a la mediana de todas las fotos; incertidumbre ±5°.

## Estructura
- `index.html`: configuración del visor (escenas, enlaces, brújula).
- `panos/le0209`, `panos/le0206`, `panos/le0215`: teselas multirresolución (Pannellum `generate.py`, 512 px).
- `lib/`: Pannellum 2.5.7 (licencia MIT, ver `lib/PANNELLUM_LICENSE`).

## Licencia
Imágenes y texto: CC BY 4.0 (ver `LICENSE`). Pannellum: MIT.

## Cómo citar
Ver `CITATION.cff` (el DOI de Zenodo se agrega tras la primera release).
