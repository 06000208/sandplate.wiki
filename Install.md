# Quick Install

- Install [Node.js](https://nodejs.org/en/) version 12.0.0 or higher for your system of choice
- [Download stable](https://github.com/06000208/sandplate/archive/master.zip) (This link downloads a `.zip` file)
- Extract zip to the location of your choice and open a command prompt in the folder
- Run `npm install` to install npm modules
- If you don't have a discord bot, follow [this guide](https://discordjs.guide/preparations/setting-up-a-bot-application.html).
- If you're on windows, you can use `run.bat` script. Otherwise, run `node index.js` in your command prompt
- Your first time run will generate your `./data/config.json` file.
  - If you want your first time run to login you can do `node index.js token`, with "token" being your discord bot token. If you used the `run.bat` script, including a token is an option.
  - If you instead opted to not provide a token, the bot won't come online, as it has nothing to login with. Take the opportunity to configure your now freshly generated `./data/config.json` file, and then try again, this time either using the token you put in the config or providing one this time. 
- Assuming everything was done correctly, your bot is now online and will respond to `@mention ping`, with "@mention" being the bot's mention.
