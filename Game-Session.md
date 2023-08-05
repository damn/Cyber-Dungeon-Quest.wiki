# ns game.player.session-data

A session consist of the following data:


```mermaid
  graph TD;
      session-->game.maps.data-->first-level
      session-->x.db
      session-->build-inventory-window
      session-->cell-grid-listeners-reset
      session-->spawn-creatures-and-player

 
```

```mermaid
  graph TD;
   maps-data-->content-fields
maps-data-->cell-grid
maps-data-->tiledmap
maps-data-->:cell-blocked-boolean-array
maps-data-->:explored-tile-corners
```