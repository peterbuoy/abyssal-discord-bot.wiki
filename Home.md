# Contact
My Discord handle is peterbuoy#9982. I wrote just about everything and setup all the environments so if you have any questions about the bot I can answer them.

**If you are not a part of Abyssal/Azurlane and you want to contact me, just make an [issue](https://github.com/peterbuoy/abyssal-discord-bot/issues) indicating that you sent me friend request.**

# Infrastructure
## Google Spreadsheets
Spreadsheet operations are minimal in frequency and scope and the original bot was already using the spreadsheet. In this iteration, we will be using a service worker to read and edit the spreadsheet instead of using user authorization, which can be unreliable from past experience. Additionally, staff were already used to using google sheets.


## Digital Ocean Droplet (VPS)
**The droplet only allows key-based authentication. Only OpenSSH and port 443/tcp are allowed connections via Uncomplicated Firewall (ufw)     .**

If you wish to connect to the droplet contact Peter since he will have to add you to the authorized keys.
There are weekly backups that will occur between Thursday 12 PM to Friday 11 AM (PST).

**The server time is UTC** because it's consistent and you can always use a library to convert to the necessary timezone. e.g. day.js with the Timezone plugin.

## Supabase PostgreSQL
The value names (famName,charName etc) may be formatted differently in the actual jsonb file.
![image of PostgreSQL relational model](https://i.imgur.com/DymaJoa.png)

# Development
There is a dev environment that is operationally the same as the live server. It has its own database, google sheet, Discord server, and Discord bot. Anything that needs to be done in the live Discord server can be done in the dev environment. Development and production share the exact same code base. The only difference is that the `.env` files contain different secrets and `NODE_ENV` must be set to `dev` or `prod`. 

*Technically, the fallback value for `NODE_ENV` is `dev`. Hence, if `NODE_ENV` is not given then it will default to `dev`.*


# Testing
Development is iterative and all functionality and commands are tested during and after creation. Discord is difficult to test: creating mocks and unit tests are probably not an efficient use of time due to the limited scope of the project. 

# Deployment
The bot is deployed by pulling from the main repo, running `npm run compile`, and then restarting the bot processes, which can be done on the droplet using `pm2 restart Leviathan`, or via the PM2 web app. 

PM2 is used for monitoring the process and the droplet.  `pm2 restart Leviathan` actually runs `dist/index.js`