# sudestada-paquetes

Paquetes de recursos con los colores de cada estación para el mod **Sudestada** (Minecraft 26.3).
El server los manda solos a los jugadores; no hace falta descargarlos a mano.

- `base.zip` — texturas de los ítems del server (mate, yerba, barómetro); se manda siempre
- `primavera.zip` — hojas y pasto verde intenso
- `otono.zip` — hojas doradas, pasto amarillento, abedul dorado
- `invierno.zip` — hojas y pasto apagados, verde grisáceo

En verano no hay paquete: se usan los colores de siempre.
Se generan con `herramientas/generar_paquetes.py` del repo del mod.

## Mods para los jugadores (`mods/`)
Van en `%appdata%\.minecraft\mods` (perfil fabric-loader-26.3). `mods-sudestada.zip` los trae todos.

- `fabric-api-0.167.0+26.3.jar` — Fabric API, licencia Apache-2.0. https://github.com/FabricMC/fabric
- `BCRefabricated-26.10.15mc26.3.jar` — BuildCraft Refabricated (port no oficial de BuildCraft, por fromdisposition),
  licencia MPL-2.0. Código fuente: https://github.com/fromdisposition/BuildCraftRefabricated
- `jei-26.3-fabric-31.24.0.132.jar` — Just Enough Items (visor de recetas, opcional), por mezz, licencia MIT. https://github.com/mezz/JustEnoughItems
- `mezz_config-26.3-fabric-0.7.1.jar` — MezzConfig, librería que necesita JEI.
- `barcos-sudestada-0.5.0.jar` — Sudestada: Barcos y señales (lanchón a vela, lancha rápida, petrolero, marcas con la rueda del mouse y fragmentos de fluido apilables), mod propio del server, por Lucas Majorani.
- `create-fly-26.3-6.0.9-3.jar` — Create Fly (port no oficial de Create, por ZurrTum), licencia CC0-1.0. https://github.com/ZurrTum/Create-Fly
- `create_connected-1.3.4.1+fly-mc26.3.jar` — Create: Connected (port no oficial, por chaevsfe; original de hlysine), licencia AGPL-3.0-or-later.
  Código fuente: https://github.com/chaevsfe/create_connected
- `Steam_Rails-1.7.4.1+fly-mc26.3.jar` — Create: Steam 'n' Rails (port no oficial, por chaevsfe; original de The Railways Team), licencia LGPL-3.0-only.
  Código fuente: https://github.com/chaevsfe/Create-Steam-n-Rails-Fly
