# 📸 Photo2Telegram

> 📲 **Install:** download [`shortcut/Photo2Telegram.shortcut`](shortcut/Photo2Telegram.shortcut) and open it on your iPhone. See [Setup](#️-setup).

Photo2Telegram is an open-source **Apple Shortcut for iPhone** that backs up your photos to a **Telegram group**.

It finds photos that haven't been backed up yet, sends them to Telegram through your own Telegram Bot, and adds them to a **Telegram Backup** album in Photos so they are never sent twice. No separate app or server is needed.

---

## ✨ Features

- 📤 Backs up photos from your iPhone to a Telegram group, as original files
- 🔁 Works through your whole library in one run, in batches of up to 10 photos, oldest first
- 🖼️ Sends each batch as one Telegram album, or one by one
- 🗓️ Posts a message before each batch with the photo count and date range (e.g. `01 Dec 2026 → 09 Dec 2026`)
- 🚫 Never uploads the same photo twice, using a **Telegram Backup** album in Photos
- ⏱️ Throttles uploads, with random jitter, to stay within Telegram's rate limits
- 🛟 Handles failures: falls back to one by one if an album fails, and never marks a batch that didn't upload
- ⚙️ All settings in one place at the top of the Shortcut
- 📱 Runs in Apple's built-in Shortcuts app, and can run automatically with a Shortcuts automation
- 🔓 Open source (MIT) and customizable

---

## ⚠️ Important Prerequisite (First-Time Setup)

> [!IMPORTANT]
> Before the first run, you **must allow large data sharing** in iOS Settings. Without it, Shortcuts blocks media uploads and the backup fails.

1. Open **Settings** on your iPhone.
2. Go to **Apps** ➔ **Shortcuts** *(or scroll down to **Shortcuts** on iOS 17 and earlier)*.
3. Tap **Advanced**.
4. Turn **ON** **"Allow Sharing Large Amounts of Data"**.

---

# 🚀 How It Works

The Shortcut works in a loop of batches. Each batch is up to 10 photos, sent oldest first:

```mermaid
flowchart TD
    S["⚙️ Settings<br/>files-per-minute · jitter-seconds · max-batches · send-as-album<br/>bot-token · chat-id"]
    S --> F["🔍 Find up to 10 photos<br/>Recents, images, not in Telegram Backup, oldest first"]
    F --> Q{"Photos found?"}
    Q -- No --> C(["✅ Notify 'Complete', stop"])
    Q -- Yes --> H["💬 Send date range message<br/>📸 Backup: 10 photos / 🗓 01 Dec 2026 → 09 Dec 2026"]
    H --> A{"send-as-album = 1<br/>and 2+ photos?"}
    A -- Yes --> MG["📤 sendMediaGroup<br/>one album of up to 10 original files"]
    MG --> OK{"Album sent?"}
    OK -- Yes --> W1["⏱️ Wait ⌈60 × photos ÷ files-per-minute⌉ s + 0–jitter s"]
    OK -- No --> N1["⚠️ Notify 'Album failed, sending one by one'"]
    N1 --> E
    A -- No --> E["🔁 For each photo"]
    E --> D["📤 sendDocument"]
    D --> OK2{"Upload OK?"}
    OK2 -- No --> X(["❌ Notify 'Upload failed', stop<br/>batch not marked, retried next run"])
    OK2 -- Yes --> W2["⏱️ Wait ⌈60 ÷ files-per-minute⌉ s + 0–jitter s"]
    W2 --> M{"More photos<br/>in batch?"}
    M -- Yes --> D
    M -- No --> SV
    W1 --> SV["🗂️ Save batch to Telegram Backup album"]
    SV --> L{"max-batches<br/>reached?"}
    L -- No --> F
    L -- Yes --> P(["⏸️ Notify 'Paused'"])
```

In words:

1. **Find the next batch:** up to 10 photos from Recents that are not yet in the **Telegram Backup** album, oldest first. If there are none, the Shortcut shows **Complete** and stops.
2. **Send the date range message** for the batch (see [Date range message](#date-range-message)).
3. **Send the photos:**
   - **As an album** (`send-as-album = 1` and 2+ photos): one `sendMediaGroup` request with up to 10 original files. If Telegram rejects it, the Shortcut shows **Album failed, sending one by one** and sends them one by one instead.
   - **One by one** (album off, a single photo, or the album failed): one `sendDocument` request per photo. If an upload fails, the Shortcut shows **Upload failed** and stops.
4. **Wait** between requests to stay under Telegram's limit of about 20 messages per minute in a group (see [Throttle settings](#throttle-settings-optional)).
5. **Save the batch** to the Telegram Backup album, then go back to step 1. After `max-batches` batches the Shortcut shows **Paused**. Run it again to continue.

### Album or one by one

| Mode | When | Requests per batch | Result in Telegram |
|------|------|--------------------|--------------------|
| **Album** | `send-as-album = 1` and 2+ photos | 1 (`sendMediaGroup`) | One grouped album of original files |
| **One by one** | `send-as-album = 0`, a single photo, or the album failed | 1 per photo (`sendDocument`) | Separate original files |

Both modes send photos as documents, so Telegram keeps the original quality and metadata.

### Duplicate prevention

Instead of a database, the Shortcut uses an album in Photos called **Telegram Backup**:

- Photos already in the album are skipped when finding the next batch.
- A batch is added to the album **only after it uploads**. If an upload fails, the batch stays out of the album and is sent again on the next run, so a failure never causes photos to be skipped.

> [!NOTE]
> Adding a photo to an album does not move or remove it. It stays in your main Photos library.

---

# 🛠️ Setup

You will need:

- An iPhone with the Shortcuts app
- A Telegram account
- Internet connectivity
- **"Allow Sharing Large Amounts of Data"** turned on (see [Important Prerequisite](#️-important-prerequisite-first-time-setup))

## 1. Create a Telegram Bot

1. In Telegram, search for **@BotFather** and start a chat.
2. Send `/newbot` and follow the instructions to choose a name and username.
3. BotFather replies with your **bot token**. It looks like:

   ```text
   123456789:ABCDEFGHIJKLMNOPQRSTUVWXYZ
   ```

> [!CAUTION]
> Keep the bot token private. Anyone with it can control your bot and read what it sends.

## 2. Create a Telegram Group

1. Create a new Telegram group for your photo backups, for example **My Photo Backup**.
2. Add your new bot as a member while creating it, or add it afterwards.

A private group is recommended for personal photo backups.

## 3. Make the Bot an Administrator

1. Open the group's settings and go to **Administrators** ➔ **Add Admin**.
2. Search for your bot and select it.
3. Make sure it is allowed to **post messages and media**, then save.

The bot now appears in the group's administrator list.

## 4. Get Your Group ID

The Shortcut needs your group's ID, a negative number such as `-1001234567890`. One easy way to find it is with **@ForwardMsgGetBot**:

1. Search for **@ForwardMsgGetBot** in Telegram and start a chat.
2. Tap the **Group ID** button.
3. Choose your backup group and confirm.
4. The bot replies with the Group ID. Copy the **full number, including the minus sign** (`-`).

## 5. Create the Backup Album

In the Photos app, create a new album named exactly:

```text
Telegram Backup
```

The Shortcut uses this album to know which photos have already been backed up.

## 6. Install the Shortcut

1. Download [`shortcut/Photo2Telegram.shortcut`](shortcut/Photo2Telegram.shortcut) from this repository.
2. Open it on your iPhone and tap **Add Shortcut**.
3. Review all of the Shortcut's actions before running it.

## 7. Configure the Shortcut

All settings are at the top of the Shortcut. Edit them only there: every step below reads from them.

### Telegram settings (required)

Under **TELEGRAM SETTINGS**, replace the two placeholders with your own values:

| Setting | Replace | With |
|---------|---------|------|
| `bot-token` | `PASTE_BOT_TOKEN_HERE` | Your bot token from step 1 |
| `chat-id` | `PASTE_GROUP_ID_HERE` | Your group ID from step 4, including the minus sign |

Example:

```text
bot-token = 123456789:ABCDefghIJKLmnopQRSTuvwxYZ12345
chat-id   = -1001234567890
```

### Throttle settings (optional)

Under **THROTTLE SETTINGS**:

| Setting | Default | What it does |
|---------|---------|--------------|
| `files-per-minute` | `15` | Maximum photos sent per minute. Telegram allows a bot about 20 messages per minute in a group, and 15 leaves room for the date range message. Set `0` to turn throttling off. |
| `jitter-seconds` | `3` | Random extra wait (0 to this many seconds) after each request, so the gap is never the same. Set `0` to turn jitter off. |
| `max-batches` | `1000` | How many batches one run may send before it pauses. |
| `send-as-album` | `1` | `1` = send each batch as one Telegram album. `0` = send photos one by one. A batch with a single photo is always sent one by one. |

With the defaults:

| Mode | Wait |
|------|------|
| Album of 10 | About 40–43 s after each album (⌈60 × 10 ÷ 15⌉ + 0–3) |
| One by one | About 4–7 s after each photo (⌈60 ÷ 15⌉ + 0–3) |

### Date range message

Before each batch, the Shortcut posts a message to the group:

```text
📸 Backup: 10 photos
🗓 01 Dec 2026 → 09 Dec 2026
```

- The range runs from the first photo in the batch to the last. Photos are sent oldest first, so it reads oldest → newest.
- If every photo in a batch was taken on the same day, a single date is shown.
- A large backup produces one message per batch.
- Month names follow your iPhone's language settings.

## 8. Run It

Run the Shortcut from the Shortcuts app. To back up automatically, create a **Personal Automation** in Shortcuts (for example, every night, or when your iPhone starts charging) that runs **Photo2Telegram**.

---

# 🩺 Troubleshooting

When Telegram rejects a request, Shortcuts does not show an error on its own. The Shortcut checks Telegram's reply after each upload and shows a notification:

| You see | What it means | What to do |
|---------|---------------|------------|
| **Complete** | No photos are left to back up. | Nothing, the backup is up to date. |
| **Paused** | `max-batches` was reached. | Run the Shortcut again to continue. |
| **Album failed, sending one by one** | Telegram rejected the album. The batch is sent one by one instead. | Nothing needed. Set `send-as-album` to `0` if it happens every time. |
| **Upload failed** | Telegram rejected a photo. The batch is not marked as backed up. | Check `bot-token` and `chat-id`, and that the bot is a group admin, then run again. |
| Uploads fail on the first run | Large data sharing is blocked. | Turn on **Allow Sharing Large Amounts of Data** (see [Important Prerequisite](#️-important-prerequisite-first-time-setup)). |

---

# 🤝 Contributing

Contributions are welcome: bug fixes, better error handling, new options, documentation, and testing on different iOS versions.

The repository contains two copies of the Shortcut:

| File | What it is |
|------|------------|
| `shortcut/Photo2Telegram.shortcut` | The signed Shortcut that users install. Binary, so diffs can't show changes. |
| `shortcut/Photo2Telegram.unsigned.wflow` | An unsigned copy for review. Convert it to readable XML with `plutil -convert xml1 -o - shortcut/Photo2Telegram.unsigned.wflow`. |

When you change the Shortcut, update both files. On a Mac, you can sign an unsigned copy with:

```bash
shortcuts sign --mode anyone --input Photo2Telegram.shortcut --output Photo2Telegram.signed.shortcut
```

Please read [CONTRIBUTING.md](CONTRIBUTING.md) before submitting a Pull Request.

---

# 🐛 Reporting Issues

If you find a problem, create a GitHub Issue and include:

```text
iPhone Model:
iOS Version:
Shortcut Version:

Expected Behavior:

Actual Behavior:

Steps to Reproduce:

Additional Information:
```

**Never include your Telegram Bot Token in an issue.**

---

# 🗺️ Possible Future Improvements

- Configurable batch size
- Automatic retry for failed uploads
- Upload statistics and progress information
- Date-based filtering
- Screenshot-only backup
- Multiple Telegram destinations
- Optional captions per photo

Feature suggestions are welcome through GitHub Issues.

---

# 📜 License

Photo2Telegram is released under the MIT License. See [LICENSE](LICENSE) for details.

---

# ⭐ Support

If you find Photo2Telegram useful, consider starring the repository. Stars help other users discover the project.

You can also help by reporting bugs, suggesting features, improving documentation, testing the Shortcut, and submitting Pull Requests.

For questions or help, open a [GitHub Issue](https://github.com/baobeta/Photo2Telegram/issues).

---

## Disclaimer

Photo2Telegram is an independent open-source project and is not affiliated with, endorsed by, or sponsored by Apple Inc. or Telegram.

Apple, iPhone, iOS, and Shortcuts are trademarks of Apple Inc.

Telegram is a trademark of its respective owner.
