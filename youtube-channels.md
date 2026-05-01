# Canales de YouTube a revisar

Listá acá los canales que querés que el agente revise cada semana.

## Cómo se consume

El agente NO scrapea las páginas `youtube.com/@usuario` (renderean con JS y vienen
truncadas). Usa el RSS público de cada canal:

```
https://www.youtube.com/feeds/videos.xml?channel_id=<channel_id>
```

Ese feed devuelve XML con los últimos 15 videos (título, link, `<published>`,
descripción). Por eso cada canal lleva su `channel_id` (`UC...`) ya resuelto.

Para resolver el `channel_id` de un handle nuevo:

```bash
curl -sL "https://www.youtube.com/@<handle>" \
  | grep -oE '<link rel="canonical" href="https://www\.youtube\.com/channel/UC[A-Za-z0-9_-]{22}"' \
  | head -1 | grep -oE 'UC[A-Za-z0-9_-]{22}'
```

Importante: usar el `<link rel="canonical">`, no el primer `"channelId"` que
aparezca — ese puede ser de un canal destacado o relacionado, no del propio.

## Formato

Para cada canal:

```
- **Nombre del canal** — https://www.youtube.com/@usuario
  channel_id: UCxxxxxxxxxxxxxxxxxxxxxx
  Cubre: descripción breve de los temas
```

## Canales

### Desarrollo
- **Nick Chapsas** — https://www.youtube.com/@nickchapsas
  channel_id: UCrkPsvLGln62OMZRO6K-llg
  Cubre: C#, .NET, performance, librerías nuevas

- **Milan Jovanović** — https://www.youtube.com/@MilanJovanovicTech
  channel_id: UCC_dVe-RI-vgCZfls06mDZQ
  Cubre: C#, .NET, performance, librerías nuevas

- **Hussein Nasser** — https://www.youtube.com/@hnasr
  channel_id: UC_ML5xP23TOWKUcc-oAE_Eg
  Cubre: backend, bases de datos, networking

- **CodeOpinion (Derek Comartin)** — https://www.youtube.com/@CodeOpinion
  channel_id: UC3RKA4vunFAfrfxiJhPEplw
  Cubre: arquitectura de software, .NET, microservicios, CQRS, event sourcing, DDD. MVP de Microsoft, complementa muy bien a Chapsas y Milan con foco en diseño en lugar de features.

- **Raw Coding** — https://www.youtube.com/@RawCoding
  channel_id: UCP_jWxjn__YXmo4iU7Low0g
  Cubre: internals de .NET, performance tuning, conceptos avanzados. Más profundo y "hardcore" que el promedio del rubro.

- **ByteByteGo (Alex Xu)** — https://www.youtube.com/@ByteByteGo
  channel_id: UCZgt6AzoyjslHTC9dz0UoTw
  Cubre: system design, bases de datos distribuidas, message queues, CDNs, API gateways. ~700K subs, animaciones de calidad — pareja natural de Hussein Nasser.

### Linux
- **Learn Linux TV** - https://www.youtube.com/@LearnLinuxTV
  channel_id: UCxQKHvKbmSzGMvUrVtJYnUA
  Cubre: distros Linux, Debian, Wayland

- **The Linux Experiment** — https://www.youtube.com/@thelinuxEXP
  channel_id: UC5UAwBUum7CPN5buc-_N1Fw
  Cubre: distros Linux, Debian, Wayland, ecosistema FOSS

- **La Chica de Sistemas** - https://www.youtube.com/@lachicadesistemas
  channel_id: UCzrFWz6KrJy-VOz6D7EoT4w
  Cubre: distros Linux, Debian, Wayland

### Ciencia y general
- **Integza** - https://www.youtube.com/@integza
  channel_id: UC2avWDLN1EI3r1RZ_dlSxCw
  Cubre: construccion de artefactos interesantes, ingenieria, ciencia

- **Tom Stanton** - https://www.youtube.com/@TomStantonEngineering
  channel_id: UC67gfx2Fg7K2NSHqoENVgwA
  Cubre: construccion de artefactos interesantes, ingenieria, ciencia

- **Ivan Miranda** - https://www.youtube.com/@ivanmirandawastaken
  channel_id: UCF3cDM_hQMtIEJvEW1BZugg
  Cubre: construccion de artefactos interesantes, ingenieria, ciencia

- **QuantumFracture** - https://www.youtube.com/@QuantumFracture
  channel_id: UCbdSYaPD-lr1kW27UJuk8Pw
  Cubre: ciencia

- **Date un Vlog** - https://www.youtube.com/@dateunvlog
  channel_id: UCQX_MZRCaluNKxkywkLEgfA
  Cubre: ciencia

- **El Robot de Platón (Aldo Bartra)** — https://www.youtube.com/@elrobotdeplaton
  channel_id: UCaVPhFg-Ax873wvhbNitsrQ
  Cubre: ciencia, espacio, curiosidades. +3M de subs, uno de los referentes hispanos más grandes junto con QuantumFracture.

- **Felipe Pigna** - https://www.youtube.com/@FelipePignaHistoria
  channel_id: UC5JyAlHfdfHusXdxek9eXgQ
  Cubre: historia argentina
