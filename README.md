# NerdyBrowser

A private Android browser. No ads, no trackers, no popups, no account, no analytics.
Built the same way as NerdyReader: a small Java shell + a local web app, built into an APK by GitHub Actions.

## New in v3.9
- **Data & downloads insights** (Downloads > Insights, or Insights > Data & downloads). Shows how much data the browser used (browsing vs downloads), how many files you downloaded today / this week / this month, a chart by hour, day or month, a split by type (videos, audio, images, documents, archives, apps), where files came from, and the full list with sort (newest, oldest, largest, smallest, name, type), type filter and search. The record is permanent: clearing the Downloads list does not remove it. You can delete one entry, the file history, the data numbers, or everything. Settings > Downloads > Count data and downloads switches it off. Data use comes from Android's per-app counter; files downloaded by Android's own download manager are counted by size when they finish.
- **Stream mode** for movie, series and documentary sites. On pages with a video player (or sites you switch on from the shield panel), pop-ups are swallowed so the site thinks they opened and carries on, invisible click-catcher layers over the player are removed, and "turn off your ad blocker" walls are taken down. Ad networks stay blocked. On sites you switch on, Strict and Ultra blocking relax to Standard so the player is not broken. Settings > Shield > Stream mode.
- **Market Pulse** on the start page: next-session bias gauge, FII / DII cash, FII index-futures net, FII options bias, India VIX; GIFT Nifty and the Nifty future of the current month (rolls to the next month after the last-Tuesday expiry; if no source answers, the row is simply left out); all main Indian sector indexes plus world indexes, commodities, crypto, FX and the US 10Y with Today / 5D / 1M / 3M / 6M / 1Y heat colours; participant table (FII, DII, Client, Pro) and a last-sessions FII/DII cash chart. Sources: Yahoo (prices), TradingView (GIFT Nifty and Nifty futures), NSE (FII/DII and participant positions). All delayed, public, read by the app itself.
- **News gear** (the little gear next to Refresh): pick languages (English, Telugu, Hindi, Tamil, Kannada, Malayalam, Marathi, Bangla, Gujarati, Punjabi) and topics (Markets, Global markets, India, My language, Business, Tech, World, Auto, Sports, Crypto, Showbiz). Markets always lead the feed and stay English.

## New in v3.8
- **Quick split view**: a layout button now sits at the left of the tab strip (also Menu > Split & workspaces, Ctrl+Shift+L). Tap a layout and the screen changes at once, no Settings needed.
- **Workspaces**: save everything that is open together with how it is laid out (say a dashboard next to your broker terminal). Reopen it in one tap, update it, rename it, or put it on your home screen as an app icon that opens the whole set.
- **Move tabs**: hold a tab in the strip for a moment, then slide it left or right and let go.
- **Favicons** now show on the tabs once a site has given its icon (they are saved on the phone).
- **Pull up to close**: at the very bottom of a page, drag up from the lower part of the screen and let go to close the tab (Settings > Gestures to switch off). Closed tabs come back from Menu > Closed tabs.

## New in v3.7
- **PC mode** (Menu > PC mode, or Settings): every site opens exactly like on a computer. Desktop layout at your chosen page width, full screen (phone bars hidden, screen turns landscape), and only one slim address bar with Back, Forward, Home, plus a tab strip with a + button. Turn it off and tabs, bars and rotation go back as they were. Spotify stays on its phone layout (it only plays there).
- **Keyboard shortcuts** with a Bluetooth/USB keyboard, in normal mode and PC mode: Ctrl+T new tab, Ctrl+W close, Ctrl+Shift+T reopen closed tab, Ctrl+Tab / Ctrl+Shift+Tab, Ctrl+1..9, Ctrl+L / Alt+D address bar, Ctrl+R / F5 reload, Alt+Left/Right, Alt+Home, Ctrl+F, Ctrl+G, Ctrl+D, Ctrl+H, Ctrl+J, Ctrl+P, Ctrl+Plus/Minus/0 zoom, F11 phone bars, Ctrl+Shift+A all tabs, Ctrl+Shift+O bookmarks, Ctrl+, settings, Ctrl+/ shows the full list.
- **Closed tabs**: the last 25 closed tabs are kept while the app runs. Menu > Closed tabs, or Ctrl+Shift+T for the latest.
- **Command palette** (Ctrl+Shift+P, or Menu): type to find any action, or type a web address to go there.

## New in v3.5
- **YouTube Cinema is now the default look** on YouTube: featured carousel, Netflix rows, a numbered Top 10, a Shorts row, bottom tabs (Home, Shorts, Subs, Search, Classic) and a style sheet (gear icon: rows or grid, hide Shorts, accent colour). Fixed the bug that kept the screen from ever appearing (YouTube forbids some page-building code). Watch pages get a readable dark look. Classic gives normal YouTube back; a small switch stays on screen.
- **Save button is now part of the app, not the page.** One round button sits on the screen (drag it anywhere) when a page has a video or a big picture. Nothing is added to pages any more, so layouts cannot shift, strict sites (YouTube) cannot break it, and Pinterest-style heavy pages no longer slow down. Tap it for the quality and size list. Long-press a picture > Save image (choose size).
- YouTube: the list now also asks YouTube's app-style player for plain links, so more qualities show up. If YouTube refuses, you see a note instead of a broken list.
- **Save now gives the one you are looking at.** The round Save button picks the picture or video that is biggest and most visible on screen (a playing video first) and lists only its sizes and qualities. For Instagram and X it matches the video to its own links by post code and running time, so it no longer offers the next or previous post. Menu > Save media lists everything on the page.
- **YouTube Cinema stays on while watching.** A video page keeps the player on top and puts Netflix-style Up next, More like this and Shorts rows under it. "Comments & details" shows YouTube's own panel for that video; "Cinema view" brings the rows back.
- Less lag on YouTube: heavy page rules removed, checks run less often. The Save button no longer flickers (it hides only after three misses in a row).

- Pinterest and its country sites are allowed through the shield (ads still blocked).
- Edge swipe: from the left edge = Back, from the right edge = Forward (Settings > Gestures). Pull-to-refresh only starts at the very top of a page, and not while a scrolled box inside the page is under your finger.
- New clean welcome screen (about 2 seconds, no log lines). Older styles stay in Settings > Welcome style.
- Redesigned menu: header with site and blocked count, quick row (Back, Forward, Reload, Save, Share), grouped sections. Interface style Island is now the default.

## New in v3.4 (downloader fixes)
- The Save button on every picture and video is gone. It caused clutter and slowdowns. There is now ONE small floating button (shows only when a page has a big picture or video). Tap it for the list; drag it away if it covers something. Settings > Device > Show floating Save button.
- Lighter and safer: no more watching every page's network data. Only sites known to hand video links in their data (Instagram, Facebook, X, TikTok, Reddit, Vimeo...) are read, with a strict time limit, so heavy pages like Pinterest no longer freeze or crash.
- Pinterest: pictures now list Original, 736, 474 and 236 sizes; Pinterest video pins are found too.
- Fixed: the floating button was placed off-screen. Pinterest is now treated like a web-app site (fingerprint shield, WebRTC block and similar tweaks relaxed; ads still blocked). Settings footer now says "1.0.1 (build 2)" so you can tell the new build is installed.
- Menu > Media on page now also uses the page's own list of loaded files, and lists the pictures you can see first.

## New in v3.3
- **Save buttons on pictures and videos.** A small Save button sits on the bottom edge of big pictures and on the top corner of videos, also inside embedded players (iframes). Tap it and a list opens with every quality and its size: 1080p, 720p, 480p..., audio only, and pictures in their original size plus smaller copies (1600 / 1024 / 640 px). Tap one to download.
- **Menu > Media on page** lists everything found on the page, for players where the button cannot show (full screen, custom players).
- Where the links come from: the player's own file, `<source>` tags, srcset, the network requests a page makes (mp4, webm, mp3, m4a, HLS .m3u8), and the data that sites hand their players (Instagram, X, TikTok, Facebook, Reddit, YouTube when it exposes plain links).
- HLS streams are joined on the phone into one MP4. Separate video + sound files are joined (no re-encoding) with Android's own muxer.
- When the VPN is on, these downloads run inside the app so they go through the VPN too (Android's download manager would bypass it).
- Settings > Device: **Media downloader** (master switch) and **Show Save buttons**.
- VPN > Advanced > **Create a config for me**: makes a fresh free Cloudflare WARP WireGuard config, or a config for your own server (keys are made on the phone and you get the block to add on the server). Copy / Share buttons, and a one-paste server setup script (`tools/wg-server-setup.sh`) for a small Ubuntu cloud server.

Limits of the media downloader (honest list): DRM-protected streams (Netflix, Hotstar, Spotify and similar) are never saved. DASH (.mpd) streams and live streams are not supported. YouTube hides most of its stream links behind a cipher; only links it exposes in plain form are listed, and they can be slow. Instagram/Facebook/TikTok change their data formats often, so these can stop working after a site update. Some sites refuse downloads outside their own page. Only save what you are allowed to keep: many sites forbid downloading in their terms.

## New in v3.2
- New 3D owl logo for the app icon (plus a themed monochrome icon), the start page and the welcome screen. New Warp welcome animation: starfield, particles forming the owl, aurora light, blinking eyes, light sweep. Settings > Welcome style.
- Interface styles: Classic, Glass, Island, Neon (Settings > Appearance), and two new dark themes, Aurora and Ember.
- Immersive desktop: leaving it puts the screen back to auto-rotate by itself. New Rotate mode "sensor" follows the phone's sensor even when system auto-rotate is off.
- Web apps: Menu > Add to home screen (or the screen icon on a bookmark) puts a shortcut on your phone home screen. It opens straight into that site, full screen with no browser bars. Back goes back in the site, and leaves the app at the first page.
- YouTube Cinema (Settings > Shield > YouTube Cinema switch): a full Netflix-style screen for YouTube. Hero banner, rows of videos, a separate Shorts row, search, categories, endless loading, built from your own feed (home, subscriptions, search). Pick Classic | Cinema | Shorts at the bottom; Classic is normal YouTube. Watch pages get a dark look with Shorts hidden.
- Web-app mode: Spotify, Netflix, Hotstar/JioCinema, SoundCloud, Deezer, WhatsApp Web, Discord, Twitch, Meet and similar sites now work. Ads and trackers are still blocked there; only the tweaks that break playback/login are relaxed (fingerprint shield, WebRTC block, 3rd-party cookie block, autoplay block, Ultra script blocking). Add your own sites in Settings > Shield > "My own web-app sites".
- DRM playback (Widevine) is now allowed. Before, every permission request was refused, which stopped protected music/video. Camera, microphone and location are still always refused.
- Spotify always stays on the phone layout, because its player only plays there. WhatsApp Web opens in desktop layout automatically.
- Music/video tabs are no longer paused when you switch tabs or leave the app.

## New in v3.1
- Adding accounts: the browser now looks like plain Chrome to websites (no app marks, no phone model), sign-in pages (Google, Microsoft, Apple, Yahoo) are left untouched, and logins now stay across restarts (Settings > Data > Stay signed in).
- Import bookmarks from other browsers/apps: Bookmarks > Import (HTML/JSON/CSV/list of links). Sharing a link from any app to NerdyBrowser asks: Open or Save as bookmark.
- Menu > Open in other app.

## New in v3
- Faster and lighter: opening menus no longer reflows the page, tab switching reuses the same view, big panels pause pages so the toolbar never fights them for the engine.
- One-tap VPN: sets itself up (free Cloudflare WARP, no account), only this browser uses it, auto-connects at launch, optional kill switch. Advanced: your own WireGuard config or a proxy.
- Smart downloads: sorted into Downloads/NerdyBrowser/<type>, correct file names, live speed + ETA + speed graph, filters, search, retry, Wi-Fi-only option.
- Gestures: swipe the address bar to switch tabs, pull down to refresh. Options row hides/shows with the small arrow; tab strip shown by default.
- Hide element: tap anything on a page to hide it for good on that site. Blocklist grew to ~570 domains. Notification-prompt spam blocked.

## New in v2
- Drag the thin handles between panes to resize them (sizes are remembered). Swap, rotate and reorder panes and tabs.
- True always-full-screen: phone status bar and buttons hidden (swipe from the edge to peek). Toolbar auto-hides while scrolling, and hides fully in Full screen.
- Downloads tab with live progress, and files now save with the right name (videos as .mp4, not .bin).
- Browser-only VPN (WireGuard config, kill switch, auto-connect) and proxy/Tor (Orbot) support.
- YouTube ad skipper, your own hide rules, auto-refresh per tab, desktop-width control, immersive desktop, screen rotation lock, tab pausing.
- New animated welcome with a sound track generated inside the app (3 styles).

## What is inside
- Tabs and split layouts: 11 layouts (side by side, stacked, big + 2, 2x2, 3 columns...). Every pane is its own tab.
  Long-press a link, then Open in other pane.
- Shield: ~380 ad/tracker domains, 4 levels (Off, Standard, Strict, Ultra), per-site off switch, your own blocklist.
- Popup blocking, alert-box blocking, ad-slot hiding, cookie-banner hiding, tracking-link cleaning (utm_, fbclid, gclid...).
- HTTPS-only, no third-party cookies, fingerprint shield, WebRTC block, beacon block, Do-Not-Track + GPC, referrer control.
- Camera, microphone and location are always refused. The only Android permission is internet.
- Burn button, wipe-on-close, optional history (off by default), optional app lock (phone fingerprint/PIN), screenshot block.
- Reader mode, find in page, per-site zoom, text size, desktop site, dark page, per-tab JavaScript and image switches.
- Bookmarks with pins on the start page, export/import, 10 themes + custom accent, toolbar top or bottom, welcome animation (3 styles).
- About page with your photo.

## Where to change things
- Blocklist: `app/src/main/assets/www/data/hosts.txt` (one domain per line).
- About text: `app/src/main/assets/www/js/about.js`.
- Themes: `css/themes.css` and `THEMES` in `js/core.js`.
- Page shield script: `data/inject.js`.

## Honest limits
- It uses Android's built-in Chromium engine (WebView). No browser extensions.
- No browser can hide your IP address. Add a VPN or Android Private DNS for that.
- Ultra shield and WebRTC-off can break some sites; use the shield button to switch off per site.
- Google Safe Browsing is OFF by default (it would talk to Google). You can turn it on in Settings.

## New in v3.9
- Smart downloads (own engine, `Dl.java`): pause/resume, automatic continue after the internet drops or switches, a speed limit per file, a limit for all downloads together, how many run at once, Pause all / Resume all. Unfinished downloads carry on after the app is reopened. Settings > Device > Smart downloads (turn off to go back to Android's download manager).
- Gesture labels: back / forward / refresh swipes now show a label in the middle of the screen (with the page you are going to).
- Tor: one-tap button in VPN panel > Advanced (routes browsing and downloads through Orbot's SOCKS port 9050).

## New in v4.0
- Start page news ("Juice Bar", `News.java` + `pages/newtab.js`): India, markets, tech, auto, world, sports, crypto and showbiz blended together, fruit-coloured categories, a mix meter, hero carousel, progressive loading, NEW badges. Fetched by the app (via VPN/proxy if on); the page never touches the network. Settings > start page > News.
- Downloads: every download (also media from the Save button, also with the VPN on) now goes through the smart engine. Row menu has Copy link, Share link, Open, Pause/Resume, Speed limit, Remove.

## New in v4.1
- Market Band on the start page (`Quotes.java`): India (Nifty 50, Sensex, Bank Nifty, IT, Midcap, VIX, USD/INR), US, Asia (Nikkei, Hang Seng, Shanghai, Shenzhen, Kospi, Taiwan, Straits, ASX), Europe, commodities (crude, Brent, gold, silver, gas, copper, dollar index) and crypto, with price, change and %, refreshed every minute while the start page is open. Prices are delayed public quotes.
- Tor tile in the menu (Privacy and app) toggles the Orbot route.

## New in v1.0.9 (Downloads: previews and views)
- **Live snapshot**: every file that is still downloading shows a picture of what has arrived so far (pictures fill in, videos show a frame), plus a percentage badge and a progress bar. The top card shows total speed and how much has arrived so far.
- **Five view styles** (switch at the top of Downloads, or in Settings): List with previews, Compact list, Grid, Small tiles, Large cards. Your choice is remembered.
- **Video glimpses**: videos play a few silent seconds on their own (max 3 at a time). Tap any picture, video or audio file for a full preview window with controls. Turn glimpses off in Settings > Play short video previews.
- Numbers update in place, so previews no longer flicker every 1.5 seconds.
- Files: `Preview.java` (new, serves files to the screen with byte ranges), `panels.js`, `main.js`, `app.css`.
- Honest limit: a half-downloaded video only plays if its header is at the start of the file (most MP4s are fine, some are not; then you see the file-type tile until it finishes).

## New in v1.0.10 (Full screen button, normal phone bars)
- **Phone bars are back by default.** The phone's top status bar and bottom navigation buttons now show like in any normal app (before, they were hidden). Existing installs are switched over automatically. You can still hide them in Settings > "Always hide the phone's status bar and navigation buttons".
- **Full screen button** in three places: the address bar, the bottom options row, and the tab row. Each one can be turned off in Settings.
- **Full screen mode** hides everything: tabs, address bar, phone bars. Only one small floating address bar stays on the page. Tap its address to type a new site, tap the arrow to reload, tap **Exit** to go back to normal. The bar shrinks into a small round handle right after you press Go, and after about 4 quiet seconds. Tap the handle to bring it back. The Back button goes back a page first, and leaves full screen when there is no page to go back to.
- Files: `MainActivity.java` (floating bar, back handling, default), `index.html`, `main.js`, `panels.js`, `core.js`, `app.css`.

## New in v1.0.11 (New start page, news pictures)
- **Completely new start page.** Header with logo, date and the "blocked so far" counter; big greeting; one large search bar; six quick buttons (Downloads, Bookmarks, History, Tabs, VPN, Settings); Shortcuts with coloured tiles (real site icons when the browser has them); Markets as a tidy 2-column grid (first 4, "Show all" for the rest) with a coloured change pill; Discover news; the daily tip at the end. Works in every theme, light and dark.
- **News pictures fixed.** Before, most pictures were thrown away because of a tiny size limit. Now every story gets a proper picture, saved on the phone (`cache/newsimg`, cleaned after 4 days). If a feed has no picture, the app reads the story page's own share picture. Stories with no picture at all show a coloured tile with the source letter.
- **Discover layout:** one big featured story, a "Trending now" strip you swipe sideways, then a clean list with a picture on the right. Every 6th story is a large picture card.
- The new pictures load through the app, so the start page still never touches the network itself.
- Files: `pages/newtab.html`, `pages/newtab.js`, `News.java`, `MainActivity.java` (picture route and quick-button links), `main.js`.

## New in v1.0.12 (Start page fix, the living owl)
- **Fix: start page no longer breaks with big text.** With a larger text size (Settings > text size, or the phone's font size) the header pills pushed past the screen edge, and Android then stretched the whole page so it looked zoomed and cut off. The header now fits (the date pill hides on narrow screens), every grid can shrink, the page can never scroll sideways, and it is locked to the phone's width. Tested with text 30% and 60% bigger.
- **The owl is alive.** On the start page (next to your name) and on the splash screen it rolls its eyes twice, looks left and right, goes cross-eyed, tilts its head, wiggles an ear, chatters its beak, blinks, winks with one eye and does a small happy hop, in a loop. Tap it on the start page and it giggles and spins its eyes. It stays still if the phone has "remove animations" turned on. Files: `css/owl.css` (new), `index.html`, `css/splash.css`, `pages/newtab.html`, `pages/newtab.js`.
- Honest limit: the icon on the phone's launcher stays still. Android launchers only show a fixed picture.

## New in v1.0.13 (The owl plays along, home screen widget)
- **Typing game.** Click or tap the search box (on the start page or the address bar at the top) and the owl looks down at it. Start typing and it throws its **wings over its eyes** and squeezes them shut, with a little wobble for every key. Pause for a second and it peeks through one wing; stop for a few seconds and it uncovers its eyes. Press Go and it giggles, flaps its wings and spins its eyes. Tapping the owl makes it giggle too.
- **New owl routine (16 seconds, slow and fast).** A lazy slow eye roll, a quick double take, a fast roll the other way, a thinking look with a head tilt, cross-eyed, ear twitches, beak chatter, blinks, a wink while the right wing waves hello, and a happy hop with both wings out. Now with wings, and a slow breathing orange glow (home screen and splash).
- **Owl widget for the home screen.** Long-press the home screen, open Widgets, pick "NerdyBrowser owl". It plays the same routine and opens the browser when tapped. Android does not let an app icon inside the app drawer move, so this widget is the closest real thing.
- Files: `css/owl.css` (generated), `pages/newtab.js`, `pages/newtab.html`, `index.html`, `css/splash.css`, `js/main.js`, `MainActivity.java` (`owl()` bridge), `OwlWidget.java`, `res/layout/widget_owl.xml`, `res/xml/owl_widget_info.xml`, `res/drawable-nodpi/owl_f*.png`, `AndroidManifest.xml`. The scripts that make the animation files are in `tools/`.

## New in v1.0.14 (Sites that open, no sneaky ads, edge to edge, tidy Settings)
- **Sites that said "verify you are human" or "access denied".** Two of the browser's own privacy tricks looked like a bot to those sites: it changed what the phone reports about itself (cores, memory, connection, battery) and it removed WebRTC. These are gone or off by default (WebRTC block, tracking-ping block, "Normal" referrer). Only the quiet canvas noise stays.
- **Fix sites that will not open (new, on by default).** When a page answers 403, 406 or 429, or shows a Cloudflare check, the browser retries by itself: 1) opens that site in compatibility mode (no privacy tricks, third-party cookies allowed for its check), 2) if it is still denied, flips phone layout <-> desktop layout. If that works, it remembers the layout for the site, so it simply opens next time. A manual desktop switch forgets what it learnt for that site. Settings > Privacy and blocking > Advanced > "Forget what the browser learnt about sites" clears everything.
- **Bot-check companies are never blocked** (Cloudflare Turnstile, hCaptcha, reCAPTCHA, Arkose, PerimeterX, DataDome, GeeTest...). "Ultra" blocking (it broke most pages) is gone from the choices; existing Ultra users move to Strict.
- **Ads, pop-ups and redirects.** (1) A page can only open a new window from a real tap on a link or button, so click-anywhere pop-unders and hidden-link tricks do nothing. (2) A page that has finished loading and sends you to another site by itself is stopped ("Blocked an automatic redirect"). (3) Ad and pop-up networks are never followed on their own or through a redirect chain, and a new tab that opens an ad network closes itself. Links you tap always work. Switches: "Stop sneaky redirects", "Strict pop-up guard".
- **Bigger blocklist:** about 70 more pop-under, push-spam and ad-exchange networks (640 domains).
- **Pages reach the screen edges.** The gap between split panes was also being applied around the outside of a single page, leaving a thin frame on all four sides. The gap now only goes between panes.
- **Splash.** The logo and text fade out first; the toolbar only comes back after the splash is gone, so the logo is no longer squeezed into a strip at the top.
- **Settings are short and calm.** A search box and nine category cards (Appearance, Privacy and blocking, Pages and layout, Search and start page, Downloads, Data and history, VPN, Device and security, Backup and reset). Each category shows only the options most people want; everything else is folded under "Advanced". Several confusing labels were rewritten in plain words.
- Honest limit: some sites check things no app can fake, and a few will still refuse a phone browser. The browser now tries the usual fixes by itself; it cannot beat every check.
- Files: `MainActivity.java`, `Blocker.java`, `data/inject.js`, `data/hosts.txt`, `js/panels.js`, `js/main.js`, `js/core.js`, `css/app.css`, `css/splash.css`.

## New in v1.0.15 (Private tabs, Insights, clock card, bookmarks, compact menu, owl hide and seek)
- **Private tab.** Menu > Private tab. It runs in its own separate WebView profile (own cookies, logins, storage and cache) that is deleted when the last private tab closes, and again at app start and exit. No history, never remembered in "Closed tabs", never restored, never counted in Insights. Links and pop-ups opened from a private tab stay private. The tab chip is purple with a mask icon, and the start page turns dark. Needs a recent Android System WebView (the app says so if yours is too old). Uses androidx.webkit 1.12.1.
- **Reopen the last closed tab:** a new undo button in the tab row (only visible when there is something to reopen).
- **Insights dashboard** (Menu > Insights, or the Insights button on the start page). Counts time in the app, time and visits per site, pages, searches, downloads and blocked trackers per day and per hour, only on the phone (180 days). Shows: today's ring against a daily goal, 7 or 30 day comparison, activity chart, a weekday-by-hour heat map, top sites with trend, where the time goes (Trading, Social, Video, News, Learning...), a focus score, and plain-language findings (peak hour, streaks, late nights, week-on-week change, market hours: trading sites against social and video). The findings are rules that run on the phone, not an online AI. Switch off or clear in Settings > Data and history, or at the bottom of the page.
- **Start page clock card:** live time, date, week number, day of the year, days left in the month and the year with progress bars, and whether the NSE is open (weekday hours, holidays are not included).
- **Owl.** Home screen: eyes follow your finger, double-tap (or every 20 to 30 quiet seconds) and it plays hide and seek behind the search bar. Full screen: the owl hops onto the floating address bar, peeks over its edge, ducks behind it and jumps out; tap the bar while it hides and you "find" it; it looks where you touch and giggles when tapped. Switch in Settings > Appearance > Advanced.
- **Bookmarks.** Collections (folders), pinned, grid or list view, sort (newest, A to Z, most opened), Auto-sort into collections by kind of site, and a "three dots" menu per bookmark. Importing a bookmarks file from Chrome, Firefox or Edge keeps its folders as collections. Chrome does not share your Google bookmarks with other apps through sign-in, so the exported file is the way.
- **Menu is short.** The four most used rows are on top; "This page", "View and tabs" and "Privacy and tools" fold open when needed.
- Files: `MainActivity.java`, `build.gradle`, `js/insights.js` (new), `js/main.js`, `js/panels.js`, `js/core.js`, `pages/newtab.html`, `pages/newtab.js`, `index.html`, `css/app.css`, `res/drawable-nodpi/owl_p_*.png`.

## New in v1.0.16 (Small owl behind the address bar, one full screen button, complete private page)
- **The owl now lives behind the address bar** (like the cartoon that peeks over a wall). It is small (22 px). It slides up, holds the top edge with its wings, looks left, right and up, blinks, then ducks. Other shows: shy (covers its eyes, peeks through one, winks and waves), jump out on top and giggle, hop along the bar, duck and sneak to another spot, wave. While you type in the address bar it watches, covers its eyes and peeks when you pause. Its eyes follow your finger, and tapping it makes it giggle. It plays on web pages; on the start page the big owl does the same trick behind the search bar (wings gripping the edge), so there are never two owls playing at once. It costs a thin strip above the address bar; Settings > Appearance > Advanced > "Little owl behind the address bar" turns it off and gives the space back.
- The owl on the full screen floating bar is gone (it was not needed). The owl is also smaller on the start page.
- **Full screen button is only in the top bar now** (it was in three places). The tab row keeps the reopen-closed-tab button.
- **Private tab page is complete:** it fills the whole screen in dark (a cream gap showed under the page), and explains what is not kept and what is still visible, with a VPN button.
- **Start page colours:** the clock card and the owl glow no longer turn grey or black when the accent colour is black (they use fixed warm colours).
- Files: `js/nest.js` (new), `index.html`, `css/app.css`, `css/owl.css`, `js/main.js`, `js/panels.js`, `js/core.js`, `pages/newtab.html`, `pages/newtab.js`, `MainActivity.java` (full screen owl removed).

## v3.10 - Background play and PiP
- YouTube (and sites in compat/stream mode) keep playing when you switch tabs; a small player bar (play/pause, Open, close) follows you to other tabs.
- Leaving the app while a video plays keeps it alive (quiet notification) and can shrink it to picture-in-picture. Menu > Picture in picture does it manually.
- Settings: "Keep videos and music playing", "Picture in picture when I leave the app".

## v3.11
- Market Pulse table: tap a column header to sort (tap again to flip, third tap resets).
- Floating video window for a playing YouTube tab while you browse other tabs (Settings > Floating video in other tabs); more reliable playing detection.

## v3.12
- Playing tabs (any site) are parked attached-but-hidden when you switch tabs, so video/audio never stops; visibility/pagehide spoofed for all sites.

## v3.13
- Mini player: Mute and Hide/Show video buttons (hide keeps the sound playing).

## v3.14
- Mini player: prev / play / next, mute, hide video, full hide (Menu > Show player brings it back). Speaker button on tabs that have sound.
- Pages no longer get re-zoomed: the zoom fix only touches pages that block zoom; pages get a resize nudge when their window size changes (fixes charts not filling the screen).

## v3.15 - page fit fixes
- Switching desktop/PC mode off now really returns to the phone layout (the page script was keeping the old desktop width).
- Desktop pages are fitted to the screen instead of opened at 1:1.
- Pages re-measure themselves (like a rotation) after loading, after a size change and when you switch to the tab.

## v3.16 - power tools
- Page watcher (hidden-tab checks + notifications), chart journal (snap with notes and #tags), focus lock (market-hours site block with 15 s hold break), video tools (speed, A-B loop, frame step), mini DevTools (console, network, storage, source, info).
- Feature guide page and animated feature tour (Skip button); plays once after this update.
- Private-tab button next to Home; private tabs re-fit to the full screen.

## v3.17
- Floating player and floating video removed. A playing tab is still kept alive when you switch tabs, so its sound continues; speaker button on tabs that are playing.
- Address bar quick answers (maths, units, lakh/crore) and ! shortcuts. Userscripts and per-site styles. Cookie auto-clean with keep list. Data saver for images.

## v3.18
- Address bar / start page answers (maths, units) now show an answer box; works on pages that block scripts (own parser, shared pages/omni.js).
- YouTube Cinema removed completely.
- Dark pages now default to "With dark theme": sites are darkened only with a dark theme, pages already dark are left alone; start pages reload when the theme changes.
- Pages stuck at an old smaller size (private tab bottom gap) get a 2px size nudge.

## v3.19
- Desktop layout is the default for all sites. The layout you pick for a site (Menu > Desktop site) is saved for that site and no automatic fix, default or PC mode can flip it back. Settings > Forget my per-site layout choices resets them.

## v3.20 (1.0.29)
- India market table: 15 more NSE indices (Defence, Consumer Durables, Media, Chemicals, Private Bank, Internet, Capital Markets, Consumption, MidSmall IT & Telecom, Infrastructure, India Manufacturing, Healthcare, Oil & Gas, Transport & Logistics, Cement), read from NSE's allIndices list. Existing rows are untouched; names NSE doesn't return are simply left out. NSE gives 1M and 1Y only for these (other horizons show –).
- GIFT Nifty, the current-month Nifty future and India VIX are pinned at the top of the India table.
- Market data: breadth bar (up/down, best, weakest), Table / Tiles (heatmap) switch.
- Start page: news (Discover) now sits above Market Pulse.

## v3.21 (1.0.31)
- The mascot is the owl again (a bat was tried and dropped): splash, address bar, start page, app icon and widget are back as in 1.0.29.
- Market Pulse: Table / Tiles / Cycles switch, "updated 40s ago" freshness chip, region sections in the All tab. Cycles = relative-rotation chart of all global indices against a benchmark you pick, with Play, window, tail, a date slider and an immersive landscape full screen.
- Start page: today card spacing back to the compact layout (a new style name clashed with the time-left rows).
- Streaming sites: sites with a video player get stream mode automatically under Strict/Ultra shield (one reload); invisible-layer removal no longer touches real buttons or server links.
- Private tab / charts that fill only part of the screen: the page's window size is checked after load and the view is re-fitted if it disagrees.

## v3.22 (1.0.32)
- New bat mascot, redrawn from scratch (big ears, spread scalloped wings, friendly eyes, little fangs): splash, address-bar nest, start page, app icon and home-screen widget. Same behaviours: glances at the box, covers its eyes with its wings while you type, peeks, flutters when tapped, hide and seek, roams along the bar. Source: tools/bat_gen.py, css/bat.css.
- Rotate decides the layout: with Desktop mode ON for a site, portrait opens it as mobile and landscape switches it to desktop (and back). Sites with Desktop mode off never change. Toggle: Settings, "Rotate decides the layout".
- Desktop mode is now OFF by default for every site (existing installs are reset once); you choose per site.
- Cycles: drawn like the dashboard (smooth curved tails, fractional playhead), speed from very slow to fast (0.1x to 4x plus a slider), date slider, rewind, tail length steps.

## v3.23 (1.0.33)
- Auto-rotate fixed: the app now follows the phone's sensor in all four directions (even if the system rotation lock is on). Settings, "Screen rotation" cycles Auto, Landscape, Portrait, System (obeys the phone's own lock).
- Video tools are now a slim dock inside the bar instead of a big sheet, so the video is never covered: speed stepper, -10 / play / +10, loop A and B, a seek bar, and a tap on the speed opens extras (all speeds, 1 min jumps, frame step, fill, mirror, restart, PiP). On YouTube it also has a Quality row (Auto, 1080p, 720p, ...).
- Cycles: new windows 1D, 2D, 3D, 5D, 1W, 2W, 1M, 3M, 6M, YTD, 1Y. 1D to 3D use a rolling version (each day's trend is the move over the last N sessions, momentum is the change since the day before).
- YouTube smart download (YouTube pages only, every other site keeps the normal download options): Menu, "YouTube download" (or the dock extras). One-tap presets (Best MP4, 720p, 480p, MP3, M4A) and custom quality / format, audio bitrate, subtitles, cover and tags, chapters, skip sponsors, cut a part (prefilled from the dock's A and B), optional use of your YouTube sign-in. Runs yt-dlp + ffmpeg inside the app (youtubedl-android), shows in Downloads with progress. arm64 phones only; the APK grows a lot.
- All 29 India indexes you listed are in the list (15 come from NSE directly); GIFT Nifty, the Nifty future and India VIX stay pinned on top, separate from the rest.
