## How to Index Files

You have two ways to add files to your bot's database.

### 1. Auto-Indexing (Passive)

This is the easiest method for your own channels.

1.  Add all your channel/group IDs (e.g., `-100123456789`) to the `CHANNELS` variable in your `info.py` or `ecosystem.config.js` file.
2.  Make sure your bot is an **Admin** in all of those channels with permission to "Read all messages."
3.  Restart your bot.

The bot will now automatically listen for new media (videos, documents, audio) in those channels and add them to its database.

### 2. Manual Indexing (Active)

This is the best way to "backfill" a channel with thousands of old files.

1.  Make sure your bot is an **Admin** in the channel you want to index.
2.  Get the **Channel ID** (e.g., `-100123456789`). You can get this by adding the bot to the channel and using the `/id` command.
3.  Go to the channel and find the **last message** you want to index. Copy its message link (e.g., `https://t.me/c/123456789/9876`).
4.  In your bot's PM, send the `/index` command:
    ```
    /index [channel_id] [last_message_id]
    ```
    **Example:** `/index -100123456789 9876`

5.  The bot will ask you to confirm. When you click "Yes," it will start indexing. This will be very fast, as the new code (from `plugins/index.py`) uses `bot.get_messages` in chunks of 100.
6.  If the indexing is interrupted, you can use `/setskip [message_id]` to tell the bot where to resume from, and then send the `/index` command again.

### Managing Files

* **/delete**: Reply to a file in your group and use `/delete` to remove that specific file from the database.
* **/deleteall**: (Admin Only) Deletes **all** indexed files from the database. This cannot be undone.