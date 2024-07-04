# Entity Components 

## :entity/position
  Adds entity to world on entity/create ( :tx/add-to-world )
  and removes on entity/destroy ( :tx/remove-from-world )
   (content grid  & world-grid if :entity/body )
  tx teleport to target or to random nearby position

:entity/body
  (defrecord Body [width
                 height
                 half-width
                 half-height
                 radius
                 solid?
                 rotation-angle
                 rotate-in-movement-direction?])
  just holds the bound data
  should have add to touched( rename ) /occupied cells & contain it in body ....
  also solid - dynamic dispatch based on behaviour, etc. collides with ... valid ... ?
  what is it -- define properly ....

:entity/animation
  on create assoces entity/image tx-assoc-image-current-frame
  entity/tick - ticks & ...

:entity/skills
  on-create: zipmaps to property ids given in constructor
  tick: cooldown counter
  used by : npc/player state idle choosing skills ( make optional )

:entity/inventory
  (one-to-many-ids :property.type/item)
  (entity/create [_ {:keys [entity/id]} context]
    (cons [:tx/assoc id :entity/inventory empty-inventory]
          (for [item-id items]
            [:tx/pickup-item id (get-property context item-id)])))

image
  (entity/render-default [_ {:keys [entity/position entity/body]} c]
    (draw-rotated-centered-image c
                                 image
                                 (if body (:rotation-angle body) 0)
                                 position))

mana (stats? )
flying? (dry with z-order, see builder)
hp (stats ? )
movement (speed, stats? )
reaction-time (stats? )
faction (stats? )
stats

cells/occupied-cells (move to body ? give entity/ prefix ? )
z-order (dry with flying, see builder)
clickable
entity/plop ( ?? )


meta
entity/id
entity/uid
entity/destroyed?

entity/player? (controller ? )
entity/mouseover?
entity/free-skill-points (stats? )
entity/content-cell (body ?? )

entity/delete-after-animation-stopped?
:entity/delete-after-duration

entity/line-render

entity/movement-vector

entity/projectile-collision ( just collision ? )

entity/state ->
  * :tx/event
     => effect event with source/target .....

:entity/string-effect

entity/item ( ?? )
entity/item-on-cursor

shout ?

</details>
