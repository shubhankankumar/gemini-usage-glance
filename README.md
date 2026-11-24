# Gemini Usage Glance

Click the toolbar icon and see how much of your Gemini limit you've used: the rolling 5-hour window and the weekly limit, each with a percentage and a bar.

Gemini already shows these numbers on its usage page. This just saves you opening it every time you want to check.

## Install

1. Download or clone this repo.
2. Open `chrome://extensions` and turn on **Developer mode**.
3. Click **Load unpacked** and select this folder.

You need to be signed in to Gemini in the same Chrome profile.

## Usage

Click the icon. It fetches your usage straight away. **Refresh** fetches it again and **Dashboard** opens the real usage page, or switches to it if you already have it open.

## How it gets the numbers

There's no public API for this, so it reads the numbers off `gemini.google.com/usage`.

If you already have that page open in a tab, it reads from that tab. If not, it opens the page in a background tab, waits for it to load (up to 15 seconds), reads the numbers and closes the tab again. You might see the tab flash in your tab bar for a second.

To find the numbers it looks at the page text for a percentage near words like "current usage" or "resets every 5" for the 5-hour figure, and near "weekly" for the weekly one. If the page wording ever changes and that doesn't match, it falls back to taking the last two percentages on the page, assuming the 5-hour one comes first. The usage page fills in its numbers after it loads, so the script watches the page for up to 10 seconds before giving up.

If Google redesigns the usage page this is the part most likely to break, and the popup will say "Usage data not found".

## Privacy

It only asks for the `scripting` permission and access to `gemini.google.com`. Nothing is stored and nothing is sent anywhere. The numbers go from the Gemini page to the popup and that's it.

## Files

```
manifest.json    permissions
background.js    finds or opens the usage page and reads the numbers
popup.html       the popup
popup.js
```
