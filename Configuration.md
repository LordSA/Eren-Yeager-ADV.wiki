## ⚙️ Configuration

Your bot is controlled using environment variables. You can set these in a `.env` file, or in an `ecosystem.config.js` file (recommended for VPS).

### Required Variables
| Variable | Description |
| :--- | :--- |
| `BOT_TOKEN` | Your bot token from [@BotFather](https://telegram.dog/BotFather). |
| `API_ID` | Your API ID from [my.telegram.org](https://my.telegram.org/apps). |
| `API_HASH` | Your API Hash from [my.telegram.org](https://my.telegram.org/apps). |
| `ADMINS` | A space-separated list of user IDs who will be bot admins. |
| `DATABASE_URI` | Your [MongoDB connection string](https://www.mongodb.com/basics/mongodb-connection-string) (e.g., `mongodb+srv://...`). |
| `DATABASE_NAME` | The name of your database (e.g., `ErenYeager`). |
| `LOG_CHANNEL` | A **private** channel/group ID (must start with `-100`) where the bot will send logs and new user alerts. |

### Optional Variables
| Variable | Description |
| :--- | :--- |
| `CHPV` | Controls the media type on the `/start` command. Set to `pic` (default) or `vid`. |
| `PICS` | A space-separated list of Telegraph **photo** URLs for the `/start` command (used if `CHPV` is 'pic'). |
| `VIDS` | A space-separated list of Telegraph **video** URLs for the `/start` command (used if `CHPV` is 'vid'). |
| `AUTH_CHANNEL` | The ID of a channel/group that users **must** join to use the bot (Force Subscribe). |
| `SUPPORT_CHAT` | The username of your support group (e.g., `mwpro11`) used in help messages. |
| `PM2_BOT_NAME` | The **exact name** of your bot in PM2 (e.g., `eren-bot`). **Required for the `/update` command to work.** |
| `P_TTI_SHOW_OFF` | `True` or `False`. If `True`, forces users to click a "Send to PM" button instead of receiving files in the group. |
| `SINGLE_BUTTON` | `True` or `False`. If `True`, filter results show as one button (`[File Name (Size)]`). If `False`, they show as two (`[File Name] [Size]`). |
| `PROTECT_CONTENT` | `True` or `False`. If `True`, all files sent by the bot will have "Forwarding" disabled. |
| `IMDB` | `True` or `False`. Set to `False` to disable all IMDB fetching. |
| `SPELL_CHECK_REPLY`| `True` or `False`. If `True`, the bot will suggest corrected spellings for failed searches. |
| `MELCOW_NEW_USERS` | `True` or `False`. Set to `True` to enable a welcome message for new users joining groups. |
| `CUSTOM_FILE_CAPTION` | A custom template for file captions. See `info.py` for an example. |
| `BATCH_FILE_CAPTION` | A custom template for batch file captions. See `info.py` for an example. |
| `IMDB_TEMPLATE` | A custom template for IMDB captions. See `info.py` for an example. |