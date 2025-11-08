## Troubleshooting Common Errors

Here are fixes for the most common errors, many of which we solved during our modernization.

---

#### Error: `ImportError: cannot import name '...' from 'database....py'`
* **Cause:** This means a plugin file (e.g., `plugins/commands.py`) is trying to import an old, deleted function from a database file.
* **Example:** `ImportError: cannot import name 'unpack_new_file_id' from 'database.ia_filterdb'`
* **Fix:**
    1.  Open the plugin file that the error log points to.
    2.  **Delete** the old import line (e.g., `from database.ia_filterdb import unpack_new_file_id`).
    3.  Find the code that used it (e.g., `file_id, ref = unpack_new_file_id(...)`) and replace it with the new, simpler logic (e.g., `file_id = media.file_id`).

---

#### Error: `AttributeError: 'Bot' object has no attribute 'iter_messages'`
* **Cause:** A plugin (like `plugins/index.py` or `plugins/commands.py`) is using the old, slow `iter_messages` function.
* **Fix:**
    1.  Find the line `async for msg in client.iter_messages(...)`.
    2.  Replace it with the modern, high-speed `client.get_messages` logic. See `plugins/index.py` for a perfect example of how to do this in "chunks" of 100.

---

#### Error: `NameError: name 'FilterDB' is not defined`
* **Cause:** This is an import/scope error.
* **Fix:**
    1.  Ensure the `class FilterDB` is in `database/filters_mdb.py`.
    2.  Ensure the object is created *at the bottom* of `database/filters_mdb.py`: `filters_db = FilterDB(...)`.
    3.  Ensure all other files (like `bot.py` and `plugins/filters.py`) are importing it from the correct file: `from database.filters_mdb import filters_db`.

---

#### Error: `pymongo.errors.OperationFailure: IndexOptionsConflict`
* **Cause:** Your database has an old, conflicting search index from a previous version of the bot.
* **Fix:** You must delete the old index manually.
    1.  Open `mongosh` (your server's terminal) or MongoDB Compass (GUI).
    2.  Run `use [your_database_name]`.
    3.  Run `db.Telegram_files.dropIndex("file_name_text")` (or whatever the old index name is from the error log).
    4.  Restart the bot. It will build the new, correct index.

---

#### Error: `TypeError: 'list' object is not an async iterator`
* **Cause:** You are using `async for` to loop over a normal `list` (e.g., from `db.get_all_users()`).
* **Fix:** Change `async for user in users:` to a normal `for user in users:`.

---

#### Error: `Upload Error: Status 400. Response: "Unknown error"`
* **Cause:** Telegra.ph is blocking your server's upload request.
* **Fix:** This is already fixed in your new code. The `plugins/telegraph.py` file now uses `httpx` and has an **automatic fallback to `catbox.moe`**, so even if Telegra.ph fails, your upload will still succeed.