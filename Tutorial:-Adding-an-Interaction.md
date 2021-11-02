## Step-By-Step

1. Create a new file inside the `Demo/src/interactions/` directory
2. In this file, export a class that extends ActorInteraction;
```typescript
import { Actor, ActorInteraction } from "nerve-engine";

export default class YourInteraction extends ActorInteraction {
    constructor(parent: Actor, radius: number, force: number) {
        // custom code here, particularly setting the radius
    }

    trigger(self: Actor, other: Actor, type: string): void {
        // custom code here
    }
}
```
3. Attach this trigger to the desired Actors (typically inside their constructor)

`this.addInteraction(new YourInteraction());`

## Trigger explanation:

The trigger command occurs whenever two objects come into range of each other.

The self argument corresponds to the actor the trigger is attached to.

The other argument corresponds to the actor self impacted with.

The type argument describes the type of collision ("Start", "Active", "End")
