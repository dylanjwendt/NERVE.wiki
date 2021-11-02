## Step-by-step

1. Create a new file inside the `Demo/src/actors` directory. You should name it NameOfYourActor.ts
2. In this file, you export a class that extends Actor. You can set several properties in the constructor modify the behavior of your actor.
```typescript
import { Actor, Engine } from "nerve-engine";
export default class NameOfYourActor extends Actor {
    constructor(id: number, eng: Engine, name = "") {
        super(id, name, Bodies.circle(0,0,24), eng);
        this.maxSpeed = 3;
        this.setScale([1.5, 1.5]);
        this.setWidth(48);
        this.setHeight(48);
        this.defaultTint = this.getTint();
        this.texture = "circle.png";
        this.body.collisionFilter.mask = 0b1<<3; 
        this.body.collisionFilter.category = 0b1<<3;
        this.body.frictionAir = 0.01;
        this.movemask = 0b0000;
        Body.setMass(this.body, 100000);
    }
}
```

3. If you want to see the actor right away, in the constructor of DemoEngine, you can write:
```typescript
const actor = new NameOfYourActor(this.gameLogic.getValidID(), 'some name', this);
this.addActor(actor.getID(), actor);
```
