# 📄 REMOTE CONFIG ARCHITECTURE

## 🎯 Purpose

Remote Config allows the app to:

* Enable / disable Goblin Builder globally
* Enable / disable Goblin Lab globally
* Control Work For Hire event dates
* Avoid app updates for event changes
* Provide emergency kill switch capability

This system is server-controlled and cached locally.

---

# 🏗 Architecture Overview

```
GitHub Repo (clash-remote-config)
        ↓
jsDelivr CDN
        ↓
remoteConfigService.ts
        ↓
eligibility.ts
        ↓
UI + Slot Logic
```

Clean separation:

| Layer          | Responsibility           |
| -------------- | ------------------------ |
| Remote JSON    | Source of truth          |
| Service Layer  | Fetch + validate + cache |
| Business Logic | Eligibility rules        |
| UI             | Render based on logic    |

---

# 🌍 Remote Config Repository

Separate repository:

```
clash-remote-config
```

Contains:

```
goblin.json
```

No other files.

---

# 📦 goblin.json Structure

```json
{
  "version": 1,
  "goblinBuilderEnabled": true,
  "goblinLabEnabled": true,
  "workForHireEvents": [
    {
      "startsAt": 1764576000000,
      "endsAt": 1767168000000
    }
  ]
}
```

---

## 🔑 Fields Explained

### version

* Integer
* Used for future forced refresh logic
* Optional but recommended

### goblinBuilderEnabled

* Global kill switch
* Overrides everything

### goblinLabEnabled

* Same for lab goblin

### workForHireEvents

Array of event windows in epoch milliseconds.

---

# 🌐 CDN URL

We use jsDelivr:

```
https://cdn.jsdelivr.net/gh/<username>/clash-remote-config@main/goblin.json
```

Configured in:

```
.env
```

```
EXPO_PUBLIC_CONFIG_URL=...
```

---

# 🔄 Fetch Strategy

* Fetch on app startup
* Cached in memory
* Cache duration: 1 hour
* Fallback to default if fetch fails
* Never block UI

---

# 🛡 Fallback Rules

If remote config:

* Fails to load
* Returns invalid JSON
* Returns invalid structure

Then:

```
DEFAULT_CONFIG is used
```

App must NEVER crash due to config failure.

---

# 🧠 Goblin Eligibility Flow

Goblin usable only if:

1. Remote config enables goblin
2. Current date is inside event window
3. Player TH >= 7
4. Player has 5 builders
5. All normal builders are busy
6. Goblin not already working
7. Player profile goblin flag true

This ensures:

Remote control + game rule enforcement.

---

# 🔥 How To Add New Event

1. Edit `goblin.json`
2. Add new event window
3. Commit
4. Push to GitHub
5. CDN auto-updates
6. App picks up within 1 hour

No app release needed.

---

# 🧨 Emergency Kill Switch

To instantly disable Goblin globally:

```json
{
  "goblinBuilderEnabled": false
}
```

Push change.

Within cache window, feature turns off.

---

# 📈 Future Upgrade Ideas

You can extend config to support:

```json
{
  "minTownHallForGoblin": 7,
  "maxGoblinUsesPerPlayer": 3,
  "eventBannerMessage": "Goblin is back!"
}
```

Remote config becomes product control center.

---

# ⚠️ Rules

* Never store secrets in remote config
* Never rely only on remote config for security
* Always validate structure
* Always fallback safely
* Keep config repo minimal

---

# 🏆 Why Separate Repo?

Separation of concerns.

App code ≠ runtime control system.

This prevents:

* Accidental production breakage
* Mixing logic with operations
* Dirty version history

---

# 🧠 Long-Term Strategy

This system allows you to:

* Run experiments
* Launch temporary events
* Test features safely
* Control rollout
* Avoid Play Store dependency

This is how real mobile products operate.

---