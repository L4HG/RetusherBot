# Retusher Bot

A two-sided Telegram marketplace that connects photographers who need retouching with retouchers who want work. A photographer uploads a photo and names its genre. A retoucher picks a genre, receives an open photo in that genre, and sends the finished file back in chat. The photographer can then rate the result.

This repository is a **2018 prototype**. The interface is in Russian. It runs on **Python 2** and the 2018 `python-telegram-bot` API, and it ships with a **placeholder bot token** (`TOKEN_NUMBER`). No real credentials belong in this repo.

## Product idea

Retouching is a matching problem. Photographers have frames they do not want to edit themselves. Retouchers have skill and spare time, and they usually prefer certain genres. The bot is the marketplace in between:

- **Demand.** A photographer chooses the photographer role, picks a genre, and uploads a photo. The bot files a request and tells them it is in the queue.
- **Supply.** A retoucher chooses the retoucher role, picks a genre they want to work on, and waits. A background job looks for an open request in that genre and delivers the file.
- **Handoff.** The retoucher uploads the edited photo. The bot stores it and forwards it to the photographer.
- **Trust.** After delivery, the photographer can score the result. The score is stored on the request.
- **Flexibility.** Either side can switch role. If work is already in progress, the bot asks whether to finish it or abandon it before the switch.

Marketplace color — community size, payouts, personal rating, daily upload quota — is written into a few replies as fixed sample copy, so the product story is visible in chat. Those figures are not read from the database.

## User flows

### First visit and role

`/start` creates a user row if one does not exist and logs the command.

| Stage | What the person sees |
| --- | --- |
| `0` (new) | A short welcome and a keyboard: **Фотограф** or **Ретушер**. The welcome quotes sample marketplace figures (71 photographers, 16 retouchers, more than 200 improved photos, 1000 rubles paid out). |
| Already onboarded | A greeting for the current role and a one-line description of where they are in the flow, plus a pointer to `/start_retush`. |

Choosing a role sets `users.role` (`1` photographer, `2` retoucher), moves the person to stage `1`, and asks for a genre.

`/switch_role` shows the same role keyboard when nothing is in flight (stage `0` or `1`). If the stage is already past that, the bot offers **Доделать** (stay on the current step) or **Продолжить выбор команды** (set a flag and show the role keyboard). Confirming a different role resets the stage to `1`. Choosing the role they already have leaves it unchanged. `/cancel` also resets the stage to `1`.

### Genres

Both roles pick from the same keyboard:

**Портрет · Пейзаж · Макро · Другое**

`/help` also names селфи. The keyboard does not offer it.

- A photographer at stage `1` who has not uploaded yet moves to stage `2` and is asked for a photo. `/switch_genre` lets them change that choice while they are still at stage `2`.
- A photographer who uploads first (still at stage `1`) gets a request immediately, then the genre keyboard. Choosing a genre writes it onto that request and sets the request status to `2`.
- A retoucher at stage `1` moves to stage `2` and a polling job starts looking for work in the chosen genre.

### Photographer

`/start_retush` is the stage guide. It does not advance the flow by itself; it tells the photographer what to do next.

| Stage | Meaning in the product | What the bot asks for |
| --- | --- | --- |
| 0 | No role yet | `/switch_role` |
| 1 | Role chosen, no active job | Pick a genre |
| 2 | Genre chosen, no photo yet | Send a photo. Genre can still change via `/switch_genre` |
| 3 | Photo is in the queue | Wait. Copy mentions `/give_me_speeeeed` |
| 4 | A retoucher has the file | Wait. The copy uses the sample name Кирилл and mentions `/retusher_chat` |
| 5 | Edited photo was sent back | `/set_rating`, or `/skip_rating` to start another upload |
| 6 | Rating recorded, back toward stage 1 | Send the next photo |

Uploading a photo (Telegram image message) is what creates the work item:

1. The largest photo size is downloaded into `photos/<id>.jpg`.
2. A `photos` row is inserted. The file id is a short URL-safe id derived from a UUID, retried a few times so the name stays unique.
3. A `requests` row is inserted with status `0`, the photographer's user id, that file id, and the current genre.
4. From stage `2`, the photographer moves to stage `3` ("in the queue"). From stage `1`, they stay put until they pick a genre, which then moves them to stage `3`.

### Retoucher and the queue

A retoucher who picks a genre is told that the bot is choosing a photo for them. A job waits 10 seconds, then asks the database for one open request (`status = 0`) in that genre.

- **Match.** The original file is sent to the retoucher, the request is assigned to them (`status = 1`), their user stage becomes `3`, and the job stops.
- **No match yet.** The wait grows by 10 seconds. The retoucher gets a short note that nothing is waiting in that genre. Once the next wait would pass 80 seconds, the job stops and the genre keyboard is shown again.

When the retoucher sends the edited photo back:

1. The file is saved under `photos/` and attached to the request (`status = 2`).
2. The photographer receives a message and the photo in their chat.
3. The retoucher moves to stage `4` and is pointed at `/start_retush` for the next job. The photographer's stage is left unchanged.

If a retoucher sends a photo while no request is assigned to them, the bot asks whether to keep going as a retoucher or start as a photographer. Those two keyboard labels are not wired to a handler.

`/start_retush` for a retoucher mirrors the photographer guide: pick a genre, wait in the queue, receive a photographer's photo (copy mentions `/photograph_chat`), then return the edit.

### Ratings

`/set_rating` opens a keyboard: **-1**, **1**, **5**, or **Пропустить рейтинг**.

When the photographer is at stage `5` or `6`, the chosen label is written to `requests.rating`, the request status becomes `4`, the in-memory request is cleared, and the photographer's stage returns to `1`. The bot replies that the rating was saved. Reaching stage `5` is described in the stage guide; the delivery path above does not move the photographer there, so this write stays disconnected from the return of an edit.

`/my_rating` replies with fixed sample stats: retoucher rating 4.78 over 50 photos, photographer rating 4.56 over 124 uploads.

### Profile, marketplace snapshot, and help

| Command | What it does in this prototype |
| --- | --- |
| `/help` | Long Russian explanation of the intended product: roles, the photographer loop, the retoucher loop, and chat between the two sides. Treat it as the product spec that was embedded in the bot. A few commands it names are wider than the handlers below. |
| `/status` | Sample marketplace snapshot: 1241 photographers, 78 retouchers, 6000+ photos processed, 52 in progress. |
| `/me` | Sample account card: a daily upload balance of 5, a member-since date of 12.01.2017, and 4 uploads left today. |
| `/cancel` | Resets the user stage to `1`. |

Every command handler writes a row to `commands_log` before it replies: Telegram user id, the Python function name (`start`, `bot_photo_handler`, and so on), and a timestamp. That log is the prototype's record of how people move through the funnel.

### Commands the copy points at, and the handlers that exist

Registered and handled:

`/start` · `/help` · `/switch_role` · `/my_rating` · `/status` · `/me` · `/switch_genre` · `/start_retush` · `/set_rating` · `/cancel`

Plus the keyboards for role, "finish or switch", genre, and rating, and any photo message.

Mentioned in replies or in `/help`, with no handler registered: `/give_me_speeeeed`, `/retusher_chat`, `/photograph_chat`, `/skip_rating`, `/send_message_to_photograph`, and `/retush` (`/start_retush` is the command that exists). The stage guide describes photographer stages 4–6, including a notice that a specific retoucher has the file. The matching job updates the retoucher and the request, and leaves the photographer's stage where it was. `request_send_to_photograph` (status `3` and a finish timestamp) lives on the database helper. The score that is stored lives on `requests.rating`; the `ratings` table is only created.

Payments, daily quotas, and a chat thread between photographer and retoucher appear in the copy. The handlers stop at role, genre, queue, file handoff, the rating keyboard, and the command log.

## How the code is structured

| File | Role |
| --- | --- |
| `main.py` | The bot to run. Command and message handlers, the genre polling job, and `DbWorker`, the SQLite access layer. Each handler loads the current user, stage, role, and genre from memory or from the database. |
| `main_reform.py` | An unfinished pass at the same bot. Repeated "load my user" blocks are folded into `StageHandler.get_user_data`. Handlers still read local variables the helper never returns, so run `main.py`. Same placeholder token. |
| `prepare_database.py` | Creates `retusher_bot.db`. Drops `users`, `photos`, `requests`, `ratings`, and `commands_log` if they exist, then recreates them. Running it wipes local data. |

Runtime files the bot creates and that should stay out of git:

- `retusher_bot.db` — SQLite database in the working directory
- `photos/` — downloaded originals and returned edits, named `<id>.jpg`

`main.py` includes the same `StageHandler` helper. Its handlers keep loading user state inline.

### Dependencies

- **Python 2.7.** The scripts call `reload(sys)` and `sys.setdefaultencoding('utf-8')`, which do not exist in Python 3.
- **`python-telegram-bot` 11.x** (2018). Handlers are built with `Updater`, `CommandHandler`, `RegexHandler`, `MessageHandler`, and `Job`, using `pass_user_data` and `pass_job_queue`. That is the last release line that still ran on Python 2. Version 12 and later are Python 3 only and replaced this callback style.
- **stdlib:** `sqlite3`, `logging`, `uuid`, `base64`.

There is no dependency pin in the repo. The import name on pip is `python-telegram-bot`; the Python package is `telegram`.

## Data model

`prepare_database.py` builds five tables. Columns other than the integer primary keys are untyped SQLite fields.

### `users`

| Column | Used for |
| --- | --- |
| `user_id` | Telegram user id. Inserted once; later calls do not duplicate the row. |
| `user_name` | Telegram first name at first sight. |
| `start_date` | `CURRENT_TIMESTAMP` on insert. |
| `stage` | Where this person is in their role's flow. Starts at `0`. |
| `role` | `0` not chosen, `1` photographer, `2` retoucher. |
| `current_genre` | Last genre they picked. Starts at `0`. |

### `photos`

| Column | Used for |
| --- | --- |
| `photo_id` | Integer primary key. |
| `upload_date` | `CURRENT_TIMESTAMP` on insert. |
| `upload_user_id` | Who sent the file. |
| `genre` | Column exists. Matching uses the genre on the request and on the user. `set_photo_genre` is unused by the handlers. |
| `description` | Column exists. `set_photo_description` is unused by the handlers. |
| `file_name` | Id used as `photos/<file_name>.jpg`. |

### `requests`

One row is one marketplace job.

| Column | Used for |
| --- | --- |
| `request_id` | Integer primary key. |
| `photograph_user_id` | Telegram id of the photographer. Also the chat the edit is sent back to. |
| `retusher_user_id` | Telegram id of the retoucher, set when the job is claimed. |
| `photograph_photo_file_id` | File name of the original. |
| `retusher_photo_file_id` | File name of the edit. |
| `status` | See the lifecycle below. |
| `start_date` | When the request was created. |
| `finish_date` | Set by `request_send_to_photograph`. |
| `genre` | Genre used to match a retoucher. |
| `rating` | The label the photographer sent (`-1`, `1`, `5`, or the skip label). |

Request status, as named in the code:

| Status | Meaning |
| --- | --- |
| 0 | New. Photo and photographer are set. This is what the queue polls. |
| 1 | Claimed. Retoucher is set and has been sent the file. |
| 2 | Edit received and stored. |
| 3 | Marked delivered to the photographer, with `finish_date`. |
| 4 | Rating stored. |

### `ratings`

`rating_id`, `rating_date`, `set_user_id`, `rating_user_id`, `request_id`. Created for a future per-rating history. The prototype writes the score onto `requests` instead.

### `commands_log`

`command_id`, `user_id`, `command`, `datetime`. One row per handled command, including photo uploads (logged under the handler name).

## Setup

This prototype is preserved as it was written. Setup below is enough to read the project and, on a Python 2 machine, to boot it against a bot you create yourself. Do not replace the placeholder with a real token inside the repository.

1. Use Python 2.7. The scripts will not start on Python 3.
2. Install the 2018 client library (a 11.x release). On pip of that era:

   ```bash
   pip install "python-telegram-bot>=11,<12"
   ```

3. Create the database. This drops any existing `retusher_bot.db` tables in the working directory:

   ```bash
   python prepare_database.py
   ```

4. Create the folder the download path expects:

   ```bash
   mkdir -p photos
   ```

5. The process entry point is `main.py`. Both `main.py` and `main_reform.py` construct the client with a placeholder:

   ```python
   updater = Updater("TOKEN_NUMBER")
   ```

   To run against Telegram, create a bot with [@BotFather](https://t.me/BotFather), put that token only in a local untracked copy or an environment you do not commit, and run:

   ```bash
   python main.py
   ```

   The process long-polls Telegram until it is stopped. A local database and `photos/` are required first; the handlers connect to `retusher_bot.db` on each call and do not create the schema themselves.

Generated `retusher_bot.db`, `photos/`, and Python bytecode are gitignored so a local run does not become part of the portfolio snapshot.
