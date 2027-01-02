# Obsidian Launcher: guide

Everything in detail. For a short look and the download, see the [front page](README.md).

## Control Panel

Hold HOME in any app. Settings can change this to hold BACK or a spare button. A slim panel opens in the upper right corner. The small button beside its date moves it to the left, middle, top or bottom, and so does Settings, **Control Panel**, **Position**. While something plays, the note button beside it hides the title and its buttons, and shows them again. **Running**, **All apps** and **Alerts** open their list inside the panel, in the place of the folders, and BACK brings the folders back.

| Do this | To |
|---|---|
| OK | Switch to the highlighted app. It starts on the one you used before |
| Right, then ✕ | Close the app fully |
| Right, then the eye | Hide the app at once, or show it again. The first time you make the PIN |
| **All apps**, then **Hidden** at the top | Asks for the PIN, then shows the hidden apps. BACK returns to all apps |
| **Alerts**, then ✕ or hold OK | Clear one notification. **Clear all** clears every one. Android lets no app end the fixed notice of another, so that one only leaves this list |
| **Quick**, **Look**, **Device**, **Power** | Four small folders in one row, each with its name above its icons. OK opens one, and the icons grow into four tiles. OK on it again or BACK closes it, and another folder swaps it. Settings chooses the tiles |
| **Settings**, in Quick | Choose between Obsidian's settings and Android's |
| Close all | Fully close every open app. Built-in services such as the phone remote keep running |

The first time you hide an app, you make a PIN. After that, hiding needs no PIN, only looking at the hidden apps does. Home, search and the Control Panel don't show that an app is hidden until the PIN is typed. They lock again as soon as their list closes, after a time you choose, or only by hand (Settings, **Applications**, **Lock hidden apps again**, or **Lock** in their list). The PIN keeps family and guests out. It doesn't protect against someone who looks in Android's own app list. Settings, **Applications**, **Rename Hidden** gives it another name, such as Tools, and Obsidian then stops mentioning hidden apps.

Closing uses Android's own Force stop. The app stays off, including its notifications, until you open it again.

**Close apps at once** (Settings, **CleanYourTV**) makes that take a moment instead of a few seconds. Switch on USB debugging, choose **Close apps at once**, tick **Always allow** and choose **Allow**. Obsidian then uses Android's debugging connection inside the box, and switches debugging off again if it was off before. Android forgets the permission after a week without use and then has to ask again. Without this, Obsidian works Android's own page behind the Control Panel. You can keep using the panel meanwhile, and an app you choose opens as soon as closing is done.

## Button Remapper

Settings, **Remote control**, **Button Remapper**, or **Device** in the Control Panel. Choose **Change a button**, press the button, then pick what a press, hold, double press and triple press should do. A button can have a different job in one app. The line at the bottom shows the name of each button you press.

| Buttons | What is possible |
|---|---|
| Play, skip, colour, number, guide, menu, search, mute, spare buttons | Work once remote access is on |
| Netflix, YouTube and other app buttons, Assistant | Depends on the remote. Many boxes open these before any app hears of them |
| HOME, BACK | One press keeps its job, so you can always get out. Two presses, three presses and holding are free |
| Arrows, OK | Keep their job, so you can't lock yourself out |
| Volume up and down | Android TV handles these before any app hears of them |
| Power, infrared buttons | Never reach an app |

**Holding volume.** Android TV stops repeating a held volume button while an app listens to the remote, so each press moves one step. Obsidian can continue the movement until you let go. That needs one permission from Android's debugging, which CleanYourTV asks for by itself. You can also use **Held volume buttons** there.

## What is in it

- **Home**: a big tile only for what you are watching or watched in the last week, a dock whose apps grow under the highlight and leave the tiles above, glass that carries colour (seven sets in Theme Studio, and a switch for the dock), clock, timeline with temperatures and rain, recent apps and unfinished titles, favourites and folders as rows, three tile layouts, four dock styles.
- **Stage**: a second way to arrange home, in Settings → Home screen → Layout. The film or video you select fills the screen with its picture, with its name written large above small tiles and the dock. Apps show your own wallpaper.
- **Widgets**: weather, news, now playing, calendar, notes, system, popular films and shows, your library, sports with cricket, prayer times, Bible verse.
- **Search**: apps, settings, TV inputs, films and shows, with where to watch them. Type with the remote, a keyboard, your voice or your phone.
- **Look**: ten themes, Theme Studio, 25 wallpapers (dark, light, metal, space and more; best size for your own: 1920 × 1080), your own photos, GIFs and videos, pictures from Reddit, favourites, rotation.
- **Library**: your own list of films and shows with the services that have them, and your Stremio and Nuvio libraries.
- **Languages**: English, Spanish, Portuguese, French, German, Italian, Polish, Turkish, Russian, Arabic and Hindi.
- **Sounds** of its own: Soft tap, Glass, Velvet or Wood, in three volumes, or off (Settings, Appearance). They rest while Android's own sounds are on.
- **Updates** from this project's releases.
- **Profiles**: up to three, each with its own theme, layout, widgets, history and buttons. Optional PIN, also for single apps.
- **Phone page**: scan a code to present photos, videos and web pages, add wallpapers, type, or save a backup.
- **AI upscaling** on boxes with an Amlogic chip that has it, such as the Onn 4K Pro (2026): Settings → System. Off, Low, Medium or High. Only the chip maker's own hidden page can switch it, so Obsidian opens that page, looks for the switch and presses it there, which needs remote access. Without it, the page opens and you press yourself. Not every TV has the switch: **Show what this TV has** lists what Obsidian found.
- **Screensaver**, sleep timer, keep the screen on, notifications, backup and restore.

## Permissions

Everything works without them, except what the row names.

| Permission | For |
|---|---|
| Remote access (accessibility) | HOME, Control Panel in any app, buttons, closing apps, sleep, app lock outside home |
| Notification access | Now playing, notifications, remembering what you watched, also in YouTube and TizenTube |
| Read TV listings | Unfinished titles that apps share |
| Photos and videos | Choosing files stored on the box |
| USB debugging, once | CleanYourTV, held volume, restart, setting the screensaver directly |

With remote access on, the PIN of a locked app is asked in a small window above whatever is on. A video underneath goes on, and BACK leads back to it. If a button on the remote opened the locked app, the app from before comes back first. Without remote access only home can ask.

**Pages from the Control Panel.** Launcher settings, Search and the other pages open straight over the app you are in, without home in between. They lie above it like a see-through layer, so Android keeps the app open, and BACK leads back to where you were. The app may still pause its video meanwhile.

**Weather and news in the Control Panel.** The first tile in **Quick** shows the temperature and the sky, and opens the next hours and days. It updates every 15 minutes while you can see it, from Open-Meteo or MET Norway, and the other one steps in if the chosen one does not answer. **News** beside the connection opens headlines. OK on one unfolds it, with a picture and a summary where the source has them, and what other papers write about it. **Switch news** opens one list with the live channels and every source of headlines: **Local news**, each publisher near you, the topics of Google News and, in British Columbia, the 19 ministries of the province. It is the button at the top, and while a channel plays it is right below the picture, so the headlines can change while the video goes on. **Local news** are about wherever you are. Without a city, Obsidian asks ipapi.co, or ipwho.is, once a day in which city your internet address is, and keeps the answer. **City** in Settings under **Widgets** sets it by hand, and then it is never changed by itself. The stories come from the publishers of that region, if Obsidian knows any, and from what Google News has about the city, which works everywhere on earth: CBC and the governments of BC, Alberta and Ontario in Canada, the BBC for the parts of the United Kingdom, tagesschau for the German states, ORF in Austria, ANSA in Italy, France 3 in France, The Hindu in several states of India, and local newsrooms in 13 states of the USA. Each story is listed once, newest first, and kept for 20 minutes, also over a restart. A source that does not answer is left out, and without internet the last list stays for a day. With a free key of your own from currentsapi.services or freenewsapi.io, **News service** adds the stories of that service too. The key is not part of backups. **Government of Canada, BC** picks the announcements that name British Columbia or one of its bigger cities out of the latest 300, because the service itself can't be asked for one province. **Watch live** plays a small live picture from CityNews Vancouver, DW News, France 24 or Al Jazeera English, and the button beside it changes the channel. These are the channels' own streams, so one can move or be blocked in some countries. Closed, neither page runs or loads anything, and the video player is gone from memory. Only the last headlines and forecast stay, as a few kilobytes of text.

**Volume and Audio in the Control Panel.** The volume slider is there only while headphones, earbuds or a speaker are connected to the box, over Bluetooth or a cable. Audio opens Android's page "Remotes & accessories". Many boxes give that page no address of its own, so Obsidian opens Android's settings and presses the row, which needs remote access. Without it the settings open.

**Private DNS** (Settings, Network) sends every address the TV looks up through a service you choose, such as AdGuard, Cloudflare, Quad9 or your own. It uses Android's own setting, so it counts for all apps and stays after a restart. Obsidian first asks the service a question over an encrypted connection and changes nothing if no answer comes. If Android can't use it afterwards, the old setting comes back. It needs USB debugging once, like CleanYourTV. DNS can't remove ads that come from the same address as the video, as on YouTube.

The PIN keeps children out. It doesn't protect against someone who can open Android's settings.

## What isn't possible

- **Your JustWatch account**: JustWatch offers no sign-in for other apps. Obsidian keeps its own list instead and asks JustWatch where each title is available.
- **Right to left layout**: Arabic changes the texts, while the layout stays left to right.

## CleanYourTV

Settings, then **CleanYourTV**. It switches off system packages with Android's own `pm disable-user`. Nothing is uninstalled.

1. Turn on USB debugging once: Android Settings, System, About, press OK on the OS build row 7 times. Then Developer options, **USB debugging**.
2. In CleanYourTV, choose **System launchers** or **Clean now**.
3. Android asks to allow debugging. Tick **Always allow**, then choose **Allow**. Some devices ask again each time.

**Before you uninstall Obsidian, switch the system launcher back on.** Otherwise the TV has no home screen.

- Obsidian checks for known problems first, and undoes the change if HOME doesn't open Obsidian afterwards.
- The system launcher stays off after a restart. If something such as a system update switches it on again, Obsidian switches it off the next time it starts. Android may ask to allow debugging again.
- On Google TV the setup app goes off with the launcher, because it would take over HOME. Casting from a phone and some app buttons on the remote may stop working.
- On first use Obsidian gives itself the permission to switch debugging on and off. It opens debugging only while it works, unless you left it on yourself. The row at the top turns it off.
- If Obsidian ever can't open, a computer can bring the launcher back: `adb shell pm enable com.google.android.apps.tv.launcherx`.

The package list comes from [CleanYourTV](https://github.com/Gathin23/cleanyourtv) (MIT, Copyright (c) 2026 Gathin), tested there on the Onn 4K Pro. Obsidian isn't affiliated with that project.

## Library

Settings, **Continue watching**. Stremio and Nuvio show a code to confirm on your phone, so your password is never typed on the TV. Obsidian only reads the account. What you started appears on home under Recent, the three newest titles of each app. Videos of a minute or more in YouTube apps such as TizenTube appear too. When the app gives no picture, Obsidian asks YouTube for one by the name. **Look up missing pictures** turns that off. Sign-in keys stay on the TV and are left out of backups.

## Weak devices

On a box with little memory Obsidian uses smaller pictures and fewer effects by itself. Settings, **Performance**, **Best for this device** sets everything at once. A still wallpaper needs the least: it is drawn once, and the video decoder is let go. A moving one rests behind menus and the Control Panel, and after two minutes without a press. **Rest the wallpaper** changes that. After an update Android runs any app more slowly until it has prepared it, often days later. If closing apps at once is set up, Obsidian does that by itself about half a minute after its first start and restarts, while you are in another app, the TV is off, or home has been left alone for 20 seconds. From home the picture goes away for a moment. Otherwise, **Prepare Obsidian for this box** does it with a press.

## Updates

Obsidian looks at this repository's releases once an hour at most, while home is open. It installs only when you agree, and only a file with the same name, a higher version and the same signature.

## Sources

Weather by Open-Meteo or MET Norway, refreshed every 15 minutes while it can be seen. News from Google News, CBC, BBC, tagesschau, ORF, ANSA, France 3, The Hindu, the governments of Canada, BC, Alberta and Ontario, and CalMatters, The Texas Tribune, The Colorado Sun, NJ Spotlight News, Bridge Michigan, MinnPost, Oklahoma Watch, Montana Free Press, Mississippi Today, WyoFile, Honolulu Civil Beat, Gothamist and Block Club Chicago, with a key of your own also powered by Currents News API or FreeNewsApi.io, live news from CityNews, DW, France 24 and Al Jazeera, scores from ESPN, prayer times from Aladhan, verses from bible-api.com, city lookup from ipapi.co and ipwho.is, films and shows from Cinemeta, missing pictures of videos from YouTube. Where to watch comes from JustWatch, which offers no official open access, so it may stop working. Pictures come from Reddit, or meme-api.com when Reddit refuses. All of these are read without an account, for personal use.
