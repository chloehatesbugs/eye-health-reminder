# 👁️ Eye Health Reminder

A lightweight, browser-based reminder that helps reduce **digital eye strain** using the science-backed **20-20-20 rule** — plus prompts to blink fully and often.

**▶️ Live demo:** https://chloehatesbugs.github.io/eye-health-reminder/

## Why

Long hours at a screen tire the eyes in two well-documented ways:

- **Sustained near-focus** keeps the eye's focusing (ciliary) muscle contracted, contributing to eye strain.
- **Blink rate drops** during screen use — from ~15–20 blinks/min at rest to roughly **7/min**, with more incomplete blinks, which dries the tear film (Tsubota & Nakamori, *New England Journal of Medicine*, 1993).

The **20-20-20 rule**, recommended by the American Academy of Ophthalmology and the American Optometric Association, is the standard, low-risk countermeasure:

> Every **20 minutes**, look at something at least **20 feet (≈6 m) away** for at least **20 seconds** — and blink slowly and fully a few times.

## Features

- ⏱️ **20-20-20 timer** with a timestamp-based countdown (accurate even if the tab is in the background)
- 🔔 **Desktop notifications** so reminders reach you outside the browser tab
- 🎵 Gentle **chime** and a calming **full-screen break overlay** with a live countdown
- ⚙️ **Adjustable** work interval, break length, sound, and overlay
- 📊 Daily break counter
- 🔒 **100% client-side** — no data leaves your browser

## Usage

Just open the [live demo](https://chloehatesbugs.github.io/eye-health-reminder/), click **Enable desktop notifications** → **Allow**, then **Start**. Keep the tab open in the background.

### Run locally

Desktop notifications require a secure context, so serve it over `http://localhost` (opening the file directly as `file://` will block notifications — that's a browser rule, not a bug):

```bash
# from the project folder
python3 -m http.server 8000   # then open http://localhost:8000
```

Use the built-in **Send test** button to confirm notifications work on your system.

## Tech

A single self-contained `index.html` — no build step, no dependencies, no tracking.
