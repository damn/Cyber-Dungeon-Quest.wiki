In `game.player.session-data`.

Session data consists of (gets reloaded on every new game/loaded game):

* Empty game.maps.data
* Load `first-level` => link to map generation

* Load `first-level` map/world-data. => link to map generation and world data (cell-grid, contentfields, etc.)
* `x.db` => ids->entities-map (for all loaded maps one central db)
* cell-grid changed listeners => move to maps data
* load widgets (player inventory window)
* spawn enemies & player `game.maps.load`
* other systems: current message to player, mouseover-entity, actionbar widgets, options screen stage