<p align="center"><img src="images/banner.png" alt="Krona — a lightweight price checker for Path of Exile 1 and 2"></p>

<p align="center">
Hover an item, press <code>Ctrl+D</code>, and see what it is worth.<br>
No ads, no premium, nothing extra: install only the game and the add-ons you need.
</p>

<p align="center"><b>English</b> · <a href="README.ru.md">Русский</a></p>

## Download

<table>
<tr>
<td align="center"><a href="https://github.com/dantedesin/Krona-PoE/releases/latest/download/krona-poe1.zip"><img src="images/get-poe1.png" alt="Download Krona for PoE 1"></a></td>
<td align="center"><a href="https://github.com/dantedesin/Krona-PoE/releases/latest/download/krona-poe2.zip"><img src="images/get-poe2.png" alt="Download Krona for PoE 2"></a></td>
<td align="center"><a href="https://github.com/dantedesin/Krona-PoE/releases/latest/download/krona-all.zip"><img src="images/get-all.png" alt="Download Krona for both games"></a></td>
</tr>
</table>

It is the same program each time, only the item databases inside differ. You can add or remove the other game later, right in Krona. Needs Windows 10 or 11.

## Install only what you need

<img src="images/hub.png" width="49%" alt="Games under the logo: PoE 2 is installed, PoE 1 can be downloaded"> <img src="images/settings.png" width="49%" alt="Add-ons: Expedition is installed, the act guide can be downloaded">

At its core Krona only checks prices. Everything else is downloaded and removed in the program window. What is not installed takes no space, no memory and no hotkeys.

| Part | Size | What it does |
|---|---|---|
| **PoE 1** | 1.1 MB | Price checks in the first game |
| **PoE 2** | 0.7 MB | Price checks in the second game |
| **Act guide** | 20 KB | What to do in every campaign zone. The step changes by itself, and the guide hides in your hideout and on maps |
| **Expedition** | 0.1 MB | PoE 2: prices next to expedition rewards |
| **Trade whispers** | built in | Who wants to buy what, for how much, and where the item is. One click turns it on |

## Price checks

<img align="top" src="images/panel.png" width="345" alt="The panel with an item's price"> <img align="top" src="images/map.png" width="345" alt="Dangerous map mods">

- **Estimate and listings**: mods with tiers, prices from the trade site, a poe.ninja chart, the Divine Orb rate.
- **Picks the right mods**: Krona judges a mod by what is possible at the item's own level, so good levelling gear gets a fair price too. Useless mods stay out even at top tier.
- **Recent checks**: the clock in the header brings back your last 8 items with their listings, without new requests.
- **See what others sell**: hover a listing to read its mods, tiers and requirements.
- **Dangerous map mods**: see at once what will kill your build. Click a mark to change it.
- **Your clipboard survives**: after a check you get back what you had copied. Windows clipboard history (`Win+V`) has to be on; pictures over about 4 MB and files are not kept there.
- **Crash report**: if the game goes down, you can see why.

## Languages

Krona speaks English and Russian. Pick one in **General → Language**. Items, mods, maps and trade whispers are understood in both the English and the Russian game client, whichever language you choose for Krona.

## Getting started

1. Unpack the `Krona` folder anywhere except `Program Files`.
2. Run `krona.exe`. Windows may warn about an unknown program: **More info → Run anyway**. It does so for every program without a paid certificate.
3. The Krona window opens and a crown appears near the clock. You can close the window, the program keeps running. Click the crown to open it again; right-click for a menu with Exit.
4. In the game, turn on **Windowed Fullscreen**, hover an item and press `Ctrl+D`.

Close any other price checker that uses the same key.

| Key | What it does |
|---|---|
| `Ctrl+D` | Check the item under the cursor. Each game can have its own key |
| `Esc` or a click outside | Close the panel |
| `Ctrl+F2` | Show or hide the act guide, if installed |
| `Ctrl+Alt+E` | PoE 2: show or hide reward prices, if Expedition is installed |

Every key can be changed in the settings. You can also have Krona start with Windows.

## Updates

On startup Krona quietly checks for a new version. If there is one, an “Update” line appears at the bottom of the panel and the window. Nothing is installed until you click it, and your settings stay. Every file is signed, so Krona refuses a forged or damaged one. You can turn the check off.

## Account safety

- Krona is a separate window. It does not inject into the game, read its memory or change its files.
- One key press, one action: copying the text of the item under the cursor. No auto-clicks, no auto-replies.
- Listings come from the trade site's internal API. Every price checker works this way, but GGG never officially allowed it. If you do not want that risk, choose “Open the site only” in the settings.

## What goes online

Requests to the Path of Exile trade site, to poe.ninja for rates, and to GitHub for updates and packages. Nothing else: no account, no statistics. Crash reports stay on your computer.

## If something is wrong

Describe it in [Issues](https://github.com/dantedesin/Krona-PoE/issues), in English or Russian. Crash reports are in the `logs` folder, which you can open from the crown's menu. They hold no chat, player names or computer name, but everyone can see whatever you attach to an issue.

---

<sub>This product isn't affiliated with or endorsed by Grinding Gear Games in any way. Game images belong to Grinding Gear Games; sellers and prices in the screenshots are made up. Licences for third-party data and libraries are inside the archive. The <code>pack-….zip</code>, <code>krona-0.….zip</code> and <code>latest.json</code> files in the releases are for Krona itself, you do not need to download them.</sub>
