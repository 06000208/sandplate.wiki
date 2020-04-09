Welcome to sandplate's documentation, or at least what currently exists of it.

Sandplate's [changelog](https://github.com/06000208/sandplate/blob/master/CHANGELOG.md) file is more helpful at the moment.

# Table Of Contents

- [Readme](https://github.com/06000208/sandplate#readme)
- [Home](https://github.com/06000208/sandplate/wiki)
- [Contributing](https://github.com/06000208/sandplate/blob/master/CONTRIBUTING.md)
- [Changelog](https://github.com/06000208/sandplate/blob/master/CHANGELOG.md)
- [Resources](https://github.com/06000208/sandplate/wiki/Resources)

**Specifications**

- [Command Module](https://github.com/06000208/sandplate/wiki/Command-Module)
- [Event Module](https://github.com/06000208/sandplate/wiki/Event-Module)

**Technical Reference**

- [Handlers](https://github.com/06000208/sandplate/wiki/Handlers)

**Resources / Tools**

- [Discord Docs](https://discordapp.com/developers/docs/)
- [Discord App Panel](https://discordapp.com/developers/applications)
- [`discord.js` Docs](https://discord.js.org/#/docs/main/stable/general/welcome)
- [`discord.js` Guide](https://discordjs.guide)
- [`node.js` v12.x Docs](https://nodejs.org/dist/latest-v12.x/docs/api/)
- [MDN Developer Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
- [Discohook](https://discohook.jaylineko.com/)

**Planned Pages**

- Client
- Config
- Commands
- Events
- Discord IDs
- Prefixes
- Best Practices For Bots

# Quick Install

- Install [Node.js](https://nodejs.org/en/) version 12.0.0 or higher for your system of choice
- [Download stable](https://github.com/06000208/sandplate/archive/master.zip) (This link downloads a `.zip` file)
- Extract zip to the location of your choice and open a command prompt in the folder
- Run `npm install` to install npm modules
- If you don't have a discord bot, follow [this guide](https://discordjs.guide/preparations/setting-up-a-bot-application.html).
- If you're on windows, you can use `run.bat` script. Otherwise, run `node index.js` in your command prompt.
  - First time run will generate your `./data/config.json` file, if you want your first time run to login you can do `node index.js token`, with "token" being your discord bot token. If you used the `run.bat` script you can include your token as an option
- If you didn't opt to have your first time run log in, Go take a look at your 
- Assuming everything was done correctly, your bot is now online and will respond to `@mention ping`, with "@mention" being the bot's mention.