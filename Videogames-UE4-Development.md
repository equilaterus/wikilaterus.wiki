## UE4 and Git-LFS

We have a project setup [right here on GitHub](https://github.com/equilaterus/ue4-gitlfs-baseproject).

## UE4 AI

* [Official docs](https://docs.unrealengine.com/en-US/Engine/ArtificialIntelligence/index.html)

* To enable the debugger set a key binding in *Project Settings > Engine - Gameplay Debbuger > Activation Key*. If you're using a non default US keyboard or a keyboard with international bindings, it is recommended to set a plain key as Asterisk (*) or Minus (-), instead of something like an Apostrophe (') that won't be triggered by a single key-press on a US-International setup.

### Navmeshes

* RecastNavMesh: update some navmesh settings on the scene. Also update-able from the project settings window searching for the option *Agent* (you can add support for multiple types of agents from here).

* Navmesh modifier volume: Adds additional information to the navmesh. Exmample: high cost areas, not allowed areas, etc.

* To disable Auto-updates: Editor Preferences -> Level Editor -> Misc -> Update Navigation Automatically.

* **More info:** [Official docs](https://docs.unrealengine.com/en-US/Resources/ContentExamples/NavMesh/index.html)

### AI Perception

* Add component **AIPerception**.
* **More info:** [Official docs](https://docs.unrealengine.com/en-US/Engine/ArtificialIntelligence/AIPerception/index.html)



### How to do it?

* **Convert Mouse Location to World Space**: Interact with 3D objects using players' mouse.
  [See video](https://www.youtube.com/watch?v=b1_efR9hrT4)