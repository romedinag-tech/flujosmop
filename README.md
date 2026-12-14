# Pulso Vial de Chile — Flujo de vehículos motorizados en rutas y autopistas

Visor interactivo de los **censos de tránsito del Plan Nacional de Censo Vial (PNCV)** de la
Dirección de Vialidad del MOP, georreferenciados sobre la red vial nacional, con la ubicación
de las plazas de peaje.

**Ver el visor:** https://romedinag-tech.github.io/flujosmop/

## Qué muestra

- **Serie 2014–2025** de TMDA (Tránsito Medio Diario Anual) en **1.104 puntos censales**; las 298 estaciones que Vialidad renumeró van unidas a su número vigente
- **Todo por sentido:** lo que sale y lo que llega por cada ramal. Vialidad publica el TMDA de los dos sentidos juntos; el reparto se estima con el conteo horario de cada movimiento
- Cada TMDA está revisado contra el conteo de su propia rama: 410 ramas-año llevan un valor corregido o completado (77 con la planilla oficial de Vialidad), marcado junto al publicado
- **Perfil horario** en las estaciones con conteo (12 o 24 horas), por año y temporada, y vista **Evolución** entre mediciones
- **Movimientos de cada cruce:** de qué ramal llegan los vehículos y a cuál siguen, por año, temporada y hora
- **En concesiones, por tipo de día y por tarifa:** día laboral, sábado, domingo y festivo; tarifa normal, punta y saturación, donde la fuente las publica
- **Peajes y concesiones:** 298 puntos con 461 sentidos, cada uno en su garita o pórtico, y los peajes fiscales con su flujo diario hasta octubre de 2026
- **Por tipo de vehículo:** livianos, buses y camiones, en el mapa y en los gráficos. Donde la fuente junta buses y camiones, se muestran sumados y en otro color
- **Conteos de un día:** 23 cruces del corredor Temuco–Pucón, los interurbanos y los de medición continua (estudio de SECTRA, 2025–2026), con lo contado en 6 a 16 horas por ramal, sentido y tipo de vehículo. No son promedios diarios y no se comparan con el TMDA
- **Una o varias regiones a la vez**, o todo Chile
- Cuatro formas de ver el flujo (flechas, cintas, partículas y 3D); los gráficos se amplían y se descargan como imagen o datos

Lo que el visor **dibuja** usa la *coordenada vigente* y el *rol vigente*: la coordenada publicada venía
desplazada en 54 estaciones, y el azimut de cada flecha se mide contra el eje del rol que la red vigente
tiene, y qué ramal va por cada camino
se revisa contra el plano de la ficha de Vialidad; lo que el plano no confirma lo dice la ficha del punto. La versión publicada y lo que cambió están en
[`version.json`](version.json).

## Fuentes

- Puntos censales y red vial: ArcGIS REST de la Dirección de Vialidad, MOP
  (`VIALIDAD/Plan_Nacional_de_Censos`, `VIALIDAD/Red_Vial_Chile`, `VIALIDAD/Infraestructura_Vial`).
- Conteos de un día: estudio del Tren Temuco–Pucón, SECTRA.
- Datos públicos del Ministerio de Obras Públicas de Chile. El servicio responde sin credenciales y
  declara `Dirección de Vialidad, Ministerio de Obras Públicas` en su copyright (verificado 2026-10-02).
  Las coordenadas que el visor dibuja son de **estaciones de conteo**, no de personas.

El visor es `index.html`; la red vial por región, los tipos de vehículo, los movimientos y el detalle por día y tarifa se cargan desde `data/`. Las teselas del mapa requieren conexión a internet.

## Licencia

© 2026 Rodrigo Medina González. El contenido (datos elaborados, cifras, mapas y textos) está bajo
[CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/deed.es): se puede reutilizar sin fines
comerciales citando la fuente; el uso comercial requiere autorización escrita. El código (HTML, CSS y
JavaScript) tiene todos los derechos reservados. Los datos de base pertenecen a la Dirección de Vialidad
del MOP. Texto completo en [`LICENSE`](LICENSE).
