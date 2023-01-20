# Inviting members to the Discord team
The purpose of adding members to the team is to allow them to access secrets like bot tokens in the event that we need to refresh it due to a leak.
- There are four people who are part of the **Kancolle & Azurlane** team. If you are reading this, then you should be one of the four.
- Open the [Discord Developer Portal](https://discord.com/developers/docs/intro) page
  - Click the legend on the top left that has the Discord symbol with the label `DEVELOPER PORTAL`.
  - Sign in
- In the left sidebar select `Teams`
- In the right body there is the field `INVITE TEAM MEMBERS` where you can invite members.

# Finding Bot Token

Note: Discord only allows you to view the bot token for a brief amount of time after refreshing it.
It is not possible to find the current bot token is via Discord without refreshing it.

- Log into discord developer portal
- In the left sidebar select 'Applications'
- Select `Abyssal <Leviathan>`
- In the left sidebar select `Bot`
- On the right click the blue `Reset Token` button
- Keep the token in a safe place and don't put it in source control.
- In `.env`, update `BOT_TOKEN=` 


# Obtaining Private Key and Email of Google Cloud Platform (GCP) Service Account                                                                      
Ideally, Peter can use GCP IAM to grant someone access with just their email address. 
**Steps to create private key for GCP Service Worker** 
- Log into GCP
- Select `abyssal-bot` on the top left dropdown 
- In the left sidebar select `Service Worker`
- Note that the service account hyperlink is the service account email.
- Update `GOOGLE_SERVICE_ACCOUNT_EMAIL=` in `.env`  
- Click the one and only service account hyperlink
- Click the `KEYS` button at the top
- Click the `ADD KEY` dropdown and select _Create new key_
  - Download the file as JSON
- Open the file and grab the private key by copying everything inclusively between `-----END RSA PRIVATE KEY-----` and `-----BEGIN RSA PRIVATE KEY-----`
- Update `GOOGLE_PRIVATE_KEY=` in `.env` 


# Finding Google Sheet ID and inviting service account to sheet
Open up the spreadsheet and look at the URL. The **GoogleSheetID** after /d/ is the ID we want.

`https://docs.google.com/spreadsheets/d/**GoogleSheetID**/edit#gid=123456789`

- Update `GOOGLE_SHEET_ID=` in `.env`
- Invite the service account to the spreadsheet

# Postgres Login Info
The template has all the default postgres values except the `hostname` and the `password`. The GM should have access to these. In the worst case you can just create a new, free postgresql database using ElephantSQL or Supabase
- Update `PGHOST=` and `PGPASSWORD=` in `.env`

**Need to put the DML somewhere!**
Put it in the wiki or something? or like a folder called DML or something like that