Welcome to the abyssal-discord-bot wiki!

# Contact
My Discord handle is peterbuoy#9982.

# Infrastructure
## Google Spreadsheets
Why? Spreadsheet operations are minimal in frequency and scope and the original bot was already using the spreadsheet. In this iteration, we will be using a service worker to read and edit the spreadsheet.

## Digital Ocean Droplet (VPS)
The droplet only allows key-based authentication. If you wish to connect to the droplet contact Peter since he will have to add you to the authorized keys.
There are weekly backups that will occur between Thursday 12 PM to Friday 11 AM (PST).
Peter guarantees that this droplet will be up for at least another year (the credit expires afterwards). After that he may migrate everything to Galaxygate since the price to performance is frankly unbeatable -- especially the high RAM servers :D!.

## Supabase PostgreSQL
Just works. Still testing if it's viable. Here's the "relational" model.
![image of PostgreSQL relational model](https://photos.google.com/share/AF1QipMQeTu1IwLamvjOxsZjrah880BpoL6lQkqdOVV2DgrIlquvxdGAMT1mzjXaUkLKrQ/photo/AF1QipNzcSwQmUmmOqHAiAtfbfchH-k5z2ZPkqf35Ao_?key=R0QwMFVuWWlFR3BfMnhvUUZzR1BueTZIWlpNNVpR)

# DEVOPS
The bot is deployed by pulling from the main repo and then restarting the bot processes, which can be done on the droplet or via the PM2 web app. PM2 is used for monitoring the process and the droplet. 