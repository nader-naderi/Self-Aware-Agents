# Self-Aware-Agents

A historical Unity/C# artificial-life research prototype, created as part of Nader Naderi's bachelor’s degree project. The question is whether game agents can exhibit simulated awareness through sensor input and behavior selection—not whether an agent has human consciousness.

## Engineering focus

- `Assets/_Scripts/AI/Behaviors/`: entity and agent behaviours, a sound emitter and waypoint-wandering task.
- `Assets/_Scripts/AI/BehaviourTree/`: node, selector, sequence and tree abstractions.
- `Assets/_Scripts/AI/Senses/`: sensory interfaces, vision and sound receiver.
- `Assets/Scenes/SampleScene.unity`: sample scene.

The code demonstrates separating perception and decision logic from scene entities. The agent currently builds a wandering task using generated waypoints. The vision code has an explicit unfinished perception-to-action TODO; this is exploratory research, not a validated cognition model.

## Reproduce

Open the repository root using Unity **2020.3.19f1**, let Unity import the dependencies from `Packages/manifest.json`, and inspect the sample scene. No build scene is configured in the committed build settings. Compilation, runtime behavior and experiments have not been independently verified in this documentation review.

See [LICENSE](LICENSE). Third-party scene assets retain their own attribution and terms.
