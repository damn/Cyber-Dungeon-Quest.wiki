# ns [game.start](https://github.com/damn/Cyber-Dungeon-Quest/blob/master/src/game/start.clj).

* sets tile-size to `48`. 1 world unit is `1/48` pixels. 

* Defines the screens

```mermaid
  graph TD;
      main-menu-->editor;
      main-menu-->loading;
      loading-->ingame;
      ingame<-->options;
      options-->main-menu;
      ingame-->main-menu;
      ingame<-->minimap;
 
```