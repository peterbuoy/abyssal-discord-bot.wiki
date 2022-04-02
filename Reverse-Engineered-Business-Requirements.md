Format later, infodump now

A join command should allow a guild applicant to start the joining process. It should verify their display name is a valid BDO family name. 
e.g `<Validfamilyname>`

Name enforcement should detect name changes of guild members and alert staff of these changes. Changes should be marked as valid or invalid. Valid name changes should change the name in the google spreadsheet.

A vacation command will allow a guild member to provide a message regarding the duration and reason for the leave of absence. It should be automatically be placed in the guild member's row in a column called Vacation in the google spreadsheet.

A help command should provide a description, syntax tips, and maybe an example. The help command should only show commands that the calling user can use.

When a user gets the Abyssal or Azurlane (ABAZ) role added, they should be placed into the spreadsheet. They should get a welcome message in botspam.

When a user gets their ABAZ role removed, their information should place placed into the dump sheet and then removed from the spreadsheet.

When the Abyssal role is removed they should be removed from any active war.

When a guild member leaves discord, staff should be alerted that the leaver should be kicked in-game.

ABAZ should be able to update their gear, view the current gear of specific members, and create a list of the gear given a guild (Abyssal or Azurlane).

When a user signs up for war they should be placed into the war sheet and the war signup message should be updated.
When a user signs out of war they should be removed from the war sheet and the war signup message should be updated.

When a war is created it should create a message with emojis that allows an Abyssal member to sign in/out of war.

Warstaff should be able to create a new war, change the date, close the war, and print the info of the war. When they create a new war it will overwrite the current active war. An administrator should be able to access the war database and edit it on an as needed basis.

Within reason, bot restarts should not affect long running processes such as war signups.