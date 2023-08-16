The screens are connected like this:


```mermaid
graph LR;
    main([Main])-- New Game button clicked -->load([Load Session]);
    load-- finished loading -->ingame([Ingame]);
    ingame<-- ESC pressed -->options([Options]);
    ingame<-- TAB pressed -->minimap([Minimap]);
    ingame-- Player died -->main;
```



# Main Menu

* New Game, and Exit button. (Mapgen Test also, not for user. And Load-Game not possible right now)

# Load Session

* Just loads

# Ingame

* See [LINK].

# Minimap

# Options

# Mapgen Test