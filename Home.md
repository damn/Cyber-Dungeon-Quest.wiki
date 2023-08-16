The starting point for the application is ns `game.start`. It loads `resources/app_config.edn`, which looks like this:

``` clojure
{:window {:title "Cyber Dungeon Quest"
          :width  1440
          :height 900
          :full-screen false}
 :tile-size 48
 :log-lc? true
 :modules [[:game.screens.main {:bg-image "ui/moon_background.png"
                                :skip-main-menu false}]
           [:game.screens.load-session]
           [:game.screens.ingame]
           [:game.screens.minimap]
           [:game.screens.options]
           [:mapgen.tiledmap-renderer]
           [:game.start]]
 :first-screen :game.screens.main}
```

Continue with [screens overview](https://github.com/damn/Cyber-Dungeon-Quest/wiki/Screens-Overview).