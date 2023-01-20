# Setup
Secrets and tokens will be stored in the `.env` file, which needs to be manually populated on the instance. A `.env` template is in the `src/` directory. The `config.ts` file contains constants such as user, role, channel, and client IDs. This file uses process.env.NODE_ENV (set to dev or prod) to determine whether to use the development or production configuration files. For example, if you wanted to use the development configuration you could do `NODE_ENV=dev npx ts-node-dev src/index.ts`.

You will need to install Git, Node, and NPM on your computer. 
- https://git-scm.com/book/en/v2/Getting-Started-Installing-Git
- https://nodejs.dev/en/learn/how-to-install-nodejs/
- https://docs.npmjs.com/downloading-and-installing-node-js-and-npm

Then, start up git and enter this command in your terminal to get all the source files.

`git clone git@github.com:peterbuoy/abyssal-discord-bot.git`

This will install all the dependencies

`npm install`

Populate your `.env` file with secrets and tokens. Refer to [the Wiki page **Secrets and Tokens**](https://github.com/peterbuoy/abyssal-discord-bot/wiki/Secrets-and-Tokens) for instructions.

# Starting the Bots
## Live Development: `npm run dev`

This uses ts-node-dev to start the test bot up for development and sets process.env.NODE_ENV to dev. This is memory intensive so *do not* do this on the production server.

*Note: only one instance of the test bot should be active since it should use a real bot token (test bot). Also, you need to populate your `.env` file locally."*

## Deploy Development: `npm deploy:dev`
This creates a `dist` directory containing the compiled js files. Then it runs the `index.js` file using the **development** (testing) configuration file.
This should be rarely used after the new bot officially replaces the existing bots. This is used for extended end to end testing.

## Production: `npm deploy:prod`

This creates deletes the `dist` if it already exists, then creates a `dist` directory containing the compiled js files. Then it runs the `index.js` file using the **production** configuration file.

**Again, the wiki has more specific information regarding setup and infrastructure information.**
