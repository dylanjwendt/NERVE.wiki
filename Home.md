## Getting started

1. Install Node.js. We develop with LTS v14.16.0 but NERVE will probably work with later versions.
    * If you are on Linux or macOS then we recommend you use [nvm](https://github.com/nvm-sh/nvm) to install Node.
    * `npm` comes with Node.js. You'll need an npm version >=v7.16 in order to use npm workspaces.

2. How you scaffold a NERVE project depends on what you plan to do with it:
    * For consumers/testers, run `npx degit https://github.com/dylanjwendt/NERVE`
    * For contributors, run `git clone https://github.com/dylanjwendt/NERVE`
    * The difference is using degit will not set up a git repo and you cannot push/pull to this repo.

3. From the root level run these commands in order:
    ```bash
    npm install --legacy-peer-deps --include=dev
    npm run -s build
    npm run -s start
    ```

4. Open a web browser (preferably with hardware acceleration enabled) and navigate to `http://localhost:3000`.
The demo game should now be running!

5. Consumers/testers can begin developing their game in the Demo/ directory. After any changes, just run
   `npm run -s build` from the top level and then `npm run -s start` to start the server again.
   
   Developers should read the [contributing guidelines](./CONTRIBUTING.md).

6. You can find NERVE's API documentation here: https://dylanjwendt.github.io/NERVE/modules.html

### Overview of scripts
You can run these npm scripts by running `npm run -s <script-name>` at the root level.

| Script name | What it does                                            |
| ----------- | ------------------------------------------------------- |
| start       | run the project, if it has been built                   |
| build       | builds all four subprojects in the correct build order  |
| clean       | deletes all built files, leaving only source code       |
| lint        | lints code according to this repo's code guidelines     |
| lint:fix    | lints code, but also automatically fixes what it can    |
| prod        | same as running `build` then `start`, but in one script |
| dev         | starts a development environment (see below)            |

The development environment runs the client on http://localhost:3001 and will live reload the client whenever the client code is changed. Whenever server code is changed, it will rebuild and restart the server. When the server restarts you will have to reload the client to reconnect. Furthermore, changing static assets in your client (like textures and sounds) will not reload properly, you will have to restart the environment to see the changes.

P.S You can run a script on an individual subproject by adding `--workspace=<Client|Server|Engine|Demo>` to the end of
the `npm run` command. This can be useful if you only want to rebuild one of them!

## An Architecture Overview

To help orient yourself in the NERVE framework, here is a simple overview of the architecture:

These are the parts that NERVE handles automatically for you:
* Client: Exposes some API methods for any client to interface with the server.
* Server: Handles communication between the client and engine.
* Engine: Handles physics and game updates.

Here are the parts you may have to touch:
* Common: Specifically, the `NerveConfig.ts` is where you can add configuration variables.
* Demo: This is where you will actually implement your game.
* DemoHtmlClient: This is a basic client using purely HTML/CSS/JS that you can start from. You can also write your own client using another frontend framework by importing methods out of Client.

Unlike in other game frameworks, the code you write for your game in Demo is more declarative in nature. You define actors and their interactions; each interaction has a specific interaction range. The NERVE engine will automatically execute these interactions when actors come within that range of each other.

For example, if you wanted an entity to track an object, you would not query the world state to find the closest actor. Instead you would define an interaction such that if another entity is within range, you edit your own entity's velocity vector. You can find existing examples in the Demo. 

* Adding an actor to the NERVE framework is done by extending Actor and configuring some properties in the constructor. Any other custom functionality can be done by adding more methods.
* Adding an interaction is done by extending Interaction and overriding the trigger method. Further setup can also be done in the constructor.
* Adding new inputs is by adding more if/else statements to the client input handler and the engine input handler
* Making a game is done by a combination of the above three!


## API Documentation

You can peruse the API docs here: https://dylanjwendt.github.io/NERVE/modules.html

(PS: all of these docs already show up through Intellisense)
