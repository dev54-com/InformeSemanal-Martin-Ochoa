# Informe Semanal

Repositorio de configuración para una rutina semanal de Claude (Claude Routines)
que genera un informe de novedades técnicas + recitales en Argentina.

La rutina corre todos los domingos a las **20:00 (Argentina) / 23:00 UTC**.

## Cómo funciona

1. La rutina remota clona este repo cada vez que corre.
2. Lee `prompt.md` (instrucciones maestras del agente).
3. Lee cada archivo de `topics/` para saber qué temas rastrear.
4. Lee `youtube-channels.md` para revisar canales recientes.
5. Lee `concerts/bands.md` para buscar fechas de recitales en Argentina.
6. Genera un informe en markdown estructurado.
7. Lo entrega por el canal configurado en la rutina (email u otro).

## Cómo modificar la configuración

Editá los archivos `.md` y hacé `git push`. La próxima ejecución del domingo
clona la versión nueva del repo automáticamente — no hace falta tocar la rutina
ni redeploy.

## Estructura

```
.
├── README.md                       # Este archivo
├── prompt.md                       # Instrucciones maestras del agente
├── topics/                         # Temas técnicos a rastrear
│   ├── 01-csharp-dotnet.md         # C#, .NET, Minimal APIs, FastEndpoints, EF Core, Blazor
│   ├── 02-databases.md             # PostgreSQL, SQL Server
│   ├── 03-operating-systems.md     # Debian, Windows 11, Windows Server
│   ├── 04-frontend.md              # HTML, CSS, Bootstrap, Tailwind  (low priority)
│   └── 05-general.md               # RISC-V, .NET en RISC-V, Rust
├── youtube-channels.md             # Canales de YouTube a revisar
└── concerts/
    └── bands.md                    # Bandas para tracking de recitales en Argentina
```

## Datos sensibles

Este repo es **público**: NO contiene direcciones de email, nombres completos,
ni credenciales. Todo lo personal vive en el prompt de la rutina remota
(privado, no versionado acá).
