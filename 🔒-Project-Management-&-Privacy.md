OpenDeck is built on the principle that **you own your data**.

### 📦 LocalStorage Engine
By default, OpenDeck saves all your work in your browser's `localStorage` under the key `openDeckDB_v2`.
* **Instant Persistence**: Every change you make is saved within milliseconds.
* **Privacy**: No servers, no cookies, and no data trackers are involved.

> [!CAUTION]
> **Data Loss Risk**: If you clear your browser's site data or cache, your presentations will be permanently deleted.

### 📂 The .odeck Format
To ensure your work is portable and safe, use the custom `.odeck` format.
* **Backups**: Download your project as a `.odeck` (JSON) file from the dashboard.
* **Collaboration**: Share your `.odeck` file with a colleague, and they can import it into their own browser studio.

### 📏 Storage Limits
Most modern browsers allow up to **5MB - 10MB** of `localStorage` per domain. If you reach this limit, OpenDeck will notify you to delete old projects or remove large images.