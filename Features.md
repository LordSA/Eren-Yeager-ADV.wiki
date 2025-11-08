## 🚀 Features

Eren Yeager is more than just a filter bot. Here are its core features, built on a modern, high-performance architecture.

### Core Architecture
* **Fully Asynchronous:** Built with `asyncio`, `Motor` (for MongoDB), and `httpx`/`aiohttp` (for web requests). This means the bot can handle thousands of users at once without freezing or crashing.
* **High-Performance Database:**
    * Uses a **single, indexed collection** for all files (via `ia_filterdb.py`), allowing it to search millions of files instantly. This replaces the old, slow "one-collection-per-group" model.
    * Uses a modern schema for chat filters (via `filters_mdb.py`) for the same performance benefits.
* **Robust & Stable:** All blocking code (`time.sleep`, `requests.get`, `imdbpy`) has been replaced with non-blocking alternatives (`asyncio.sleep`, `asyncio.to_thread`), fixing crashes and bottlenecks.
* **Modular Code:** Code is split into logical, clean files (like `admin_tools.py`, `telegraph.py`, `whois.py`) instead of one giant file.

### Main Features
* **Auto-Filter:** Automatically searches for files in your database when users send messages in your group.
* **Manual Filter:** Add, view, and delete custom filters for your group.
* **IMDB Search & Info:** Fetches movie/series details and posters from IMDB.
* **Advanced Admin Commands:** A full suite of tools for bot owners, including broadcast, user/chat banning, stats, and remote server updates.
* **Fast Inline Search:** Search for files directly from Telegram's inline menu.
* **Spell Check:** Automatically suggests "Did you mean?" corrections for typos in movie searches.
* **Group Management:** Includes welcome messages, admin tools (`/pin`, `/purge`, `/kick`), and PM connections (`/connect`).
* **File Indexing:** Index all files from any of your channels or groups.
* **Robust Uploading:** The `/tgraph` command uses `httpx` with a `catbox.moe` fallback, ensuring your uploads always work.