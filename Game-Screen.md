The `game.screens.ingame` ns describes the screen where the actual game session is displayed.

* TODO make state (UI) into module.

* It defines a `gdl.ui/stage` with the following windows:

``` clojure
(def ^:private windows [debug-window/window
                        help-window/window
                        entity-info/window
                        inventory/window
                        skill-menu/window])
```

* TODO where to describe key bindings for the windows, etc. ?

* Main tasks of ingame screen:

* handle player input
* tick the world each frame
* render the world each frame