## Commands

Here are the commands, separated by who can use them.

### 🤖 Bot Admin Commands
(Only for users listed in the `ADMINS` variable)

* `/logs` - Get the bot's log file.
* `/stats` - View bot statistics (total files, users, chats).
* `/users` - Get the list of all users in the database.
* `/chats` - Get the list of all groups in the database.
* `/broadcast` - Reply to a message to broadcast it to all users.
* `/index` - Reply to a message in a channel to index all its files.
* `/deleteall` - Deletes **all** indexed files from the database.
* `/checkupdate` - Check for new updates from the GitHub repo.
* `/update` - Update the bot to the latest version from GitHub (requires `PM2_BOT_NAME`).
* `/leave` - (Provide chat ID) Make the bot leave a group.
* `/disable` - (Provide chat ID) Disable a group.
* `/enable` - (Provide chat ID) Re-enable a group.
* `/ban` - (Reply or give ID) Ban a user from the bot.
* `/unban` - (Reply or give ID) Unban a user.
* `/channel` - Get a list of all indexed channels.

---

### 🧑‍⚖️ Group Admin Commands
(For group owners and admins)

* `/filter` - Add a manual filter.
* `/filters` - View all filters in the group.
* `/del` - Delete a specific filter.
* `/delall` - Delete all filters in the group.
* `/connect` - Connect your group to PM for managing filters.
* `/disconnect` - Disconnect your group from PM.
* `/connections` - View all your connected groups.
* `/settings` - Open the settings panel for your group.
* `/set_template` - Set a custom IMDB template for your group.
* `/pin` - Reply to a message to pin it.
* `/unpin` - Reply to a message to unpin it.
* `/purge` - Reply to a message to delete all messages up to it.
* `/inkick` - Kick inactive users (e.g., `/inkick recently`).
* `/dkick` - Kick deleted accounts.
* `/instatus` - View a group's user status (online, offline, etc.).

---

### 👤 User Commands
(For all users)

* `/start` - Check if the bot is alive and get the start menu.
* `/whois` - Reply to a user to get their info.
* `/id` - Get the chat ID or your user ID.
* `/imdb` - Search for movie/series info from IMDB.
* `/tgraph` - Reply to media (photo/video < 5MB) to get a Telegraph/Catbox link.
* `/stickerid` - Reply to a sticker to get its ID.
* `/ping` - Check the bot's response speed.
* `/alive` - Check if the bot is alive (Malayalam).
* `/repo` - Get the bot's source code.