TODO: Documentation on the internal representation of the Player/Monsters, all their components, how they work in Clojure, how they map to GameObjects, how the two interact, etc.

(This is @LispEngineer's understanding so far-  subject to editing.)

# Introduction

A monster consists of a a base "body" plus a number of attachments. For example, one could make an Octopus out of a body with a head and 8 "tentacle" parts. The capabilities of the monster as a whole are an aggregate of all its components.

The player is identical a monster in all respects, but has additional information about them not represented in this Player/Monster data structure (e.g., meta-dataish stuff like score, level, etc.?).

## Identifiers

All parts have a unique numeric identifier assigned to them, which does not change, such that we can refer
to other parts by this identifier. This could be implemented trivially with something like `(swap! counter-atom inc)`. We could have functions like `(add-id m)` that adds the ID and returns the map with the ID, if one isn't already present.

# Representation (Proposed)

```clojure
{ 
  :id 17387472
  :type :body
  :hp-max 22
  :hp 17
  :shape3d "..." ; what will represent this in the 3D world
  :scale [1.0 1.0 1.0]
  :mount-points [[1 0 0] [-1 0 0] [0 1 0] [0 -1 0]] ; Where things can be attached? Do we need normals here?
  :parts
  { [1 0 0] ; key is the mount point, value is the item mounted there
    { :id 71874
      :type :arm
      :shape3d "..."
      :scale [0.9 0.9 0.9]
      :hp-max 27
      :hp 19
      :damage 7
      ;; ...
    }
  }
  :summary ; Calculated summary statistics of the body plus all parts combined
  {
    :hp-max 71
    :hp 44
    ;; ...
  }
}
```

Components can contain other components, ad infinitum, so the `:mount-points` and `:parts` map could be nested several levels deep.

Any time the body or components are modified, another routine would calculate the `:summary`. This could be handled with a watcher on an atom, for example, or an explicit call whenever the summary is needed. The summary could be implemted with a simple `reduce` across all parts if we design it well.

Multimethods will help determine exactly how each component works. The dispatch function could work on `:type`.
Alternatively, each component part could have a `:fns` which is a map of functions that relate to that part, e.g., `:fns {:update (fn [arg] ...)}`. This would allow the functions provided to close over interesting state at the time that part was created. (Yay closures in Clojure!)

## Questions


* I have limited experience with Unity3D so... 
  * Can mount-points be simple numeric/string references to a Unity 3D object's location somehow, instead of an actual relative 3D coordinate to whatever the 0,0,0 of the object is?
  * What data structure should reference the Unity object in `:shape3d`? I used a string as that is easy to instantiate from a Prefab.
* Obviously, all the possible types, semantics, etc., need to be created.
* Are there limitations as to what can be attached to what? If so, the `:mount-points` may need to be a map or vector with values like `{:location [1 0 0] :mount-type :whatever ...}`

* Do people want to use namespaced keys? If we want to use `spec` it is a bit easier. Personally, I dislike the additional typing namespaced keys causes, especially from other namespaces.


# Unity/Clojure Interaction

This model assumes that there is a single Clojure-primary representation of the player (or a monster). Then, Unity GameObjects would need to refer back to these. Each GameObject should know its corresponding `:id` and any events that GameObject receives should propagate them as events on the Clojure-primary representation to be handled to update the state...

This may not be the way we want to do it, but instead we may want a Unity ECS GameObject-primary system, and have the Clojure representation be secondary to that. I'm not sure how that would work and would need to give it some thought.