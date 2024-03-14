[**Home**](https://github.com/LeonBoussen/ProefProeve-Voodoo/wiki)

# De Fisherman
De Fisherman is onze speler die in zijn vrije tijd aan het vissen is.

# Control Keybinds

* **Finger Touch/Touchscreen**: Haak Bewegen

# Uitleg Controls

**Finger Touch**

Met je vinger kan je de haak bewegen in de X en Y ass door met je vinger over het scherm te slepen van je telefoon.

![Visual Sheet Player](https://raw.githubusercontent.com/LeonBoussen/ProefProeve-Voodoo/Damon/visual%20sheets/Player.jpg)

# Collectables

In onze game heb je 2 verschillende collectables namenlijk: Vissen en Coins.

## Vissen

De vissen spawnen op een willekeurige locatie in de chunks en bewegen met een animatie. Wanneer de Speler (De haak) tegen een vis aankomt gaat de de Speler weer terug omhoog. Er zitten verschillende soorten vissen in de game dus zodra je een nieuw soort vis heb gevangen wordt die opgeslagen in een boekje. Doel van de vissen is dat ze leuke collectables zijn om te verzamelen in het collectie boekje.

## Coins

De coins spawnen op willekeurige locaties in de chunks. Wanneer de speler (De haak) tegen een coin aankomt, pakt de speler het automatisch op en slaat het op in de coin counter. Het doel van de coins is om skins te kunnen kopen in de ingame store.

# Chunks

De chunks bewegen met een vooraf bepaalde snelheid omhoog en wanneer de chunk van het scherm af is dan raakt hij de ChunkManager en die Destroyed de oude chunk en kiest uit een array van chunks een nieuwe chunk prefab om te spawnen onderaan het scherm die dan ook weer naar boven gaat.