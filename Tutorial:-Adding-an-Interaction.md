## Step-By-Step

1. Create a new file inside the Demo>src>Interactions directory
2. In this file, include { ActorInteraction } from "nerve-engine";
3. Create a class in this file with the following style: export default class your-class-name extends ActorInteraction
4. Modify the trigger function of this interaction to fulfill desired functionality.
5. Attach this trigger to the desired Actors (typically inside their constructor)

this.addInteraction(new your-class-name());

## Trigger explanation:

The trigger command occurs whenever two objects come into contact with one another.

The self argument corresponds to the actor the trigger is attached to.

The other argument corresponds to the actor self impacted with.

The type argument describes the type of collision ("Start", "Active", "End")
