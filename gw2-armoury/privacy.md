---
title: "GW2 Armoury (unofficial fansite): privacy policy"
permalink: /gw2-armoury/privacy/
---

# GW2 Armoury: privacy policy

*Last updated: 4 December 2026*

GW2 Armoury is a Twitch Extension that shows a streamer's current Guild Wars 2 build (gear and its
skins and dyes, traits, skills, pets and legends) in a panel, on the video and in the Twitch mobile app. This page explains
what data it handles and where that data goes.

**In short:** the extension has no server of its own, no analytics, no ads, no cookies and no
tracking. The developer receives no data from it. The streamer's GW2 API key stays in the streamer's
own browser.

## Streamers

- **Your GW2 API key** is stored only in your browser's local storage, on the extension's Twitch
  page. It's used only to read your build from the official Guild Wars 2 API
  (`api.guildwars2.com`), and only from your browser while one of the extension's broadcaster pages
  is open. It's never sent to Twitch, to viewers or to the developer. The extension only needs a key
  with the read-only permissions `characters`, `builds` and `inventories`. You can delete the key
  at any time on ArenaNet's account page, or by clearing your browser's site data.
- **What gets published:** your settings (which game modes and sections to show, skins and dyes included, the language,
  whether viewers can see your character's other builds, whether the character line shows, where the overlay's button goes and whether it reminds viewers of the build) and a
  snapshot of your build: the character's name, profession, specializations, build name, and the
  game's ID numbers for your traits, skills, pets, legends, equipment and upgrades, and for the skins
  and dyes on your armor, back item and weapons, with the time it was read. The skins and dyes are
  left out when no game mode shows them (the *Appearance* row of the configuration page's sections). Unless you turn off *Viewers can see the character's other builds* on the extension's
  configuration page, the snapshot also holds the character's other build templates: each one's
  number, name, specializations and the ID numbers of its traits, skills, pets and legends, without
  any equipment, skins or dyes (those are published only for the build you're playing). Only if you turn on
  *Show the character line* on the configuration page (it's off unless you do), your browser also reads the
  character's core details from the API, and the snapshot holds its level, race, hours played (in whole hours),
  number of deaths, and the ID numbers of its selected title and of the guild it represents. With the switch off,
  none of these is read or published. This is saved in Twitch's Extension Configuration Service and
  sent to viewers through Twitch, so anyone who can view your channel's extension can see it. It
  never contains your API key, your account name or anything else from your account.

## Viewers

- The extension doesn't ask for your Twitch identity and never sends any information about you;
  what it keeps in your browser is listed below. Twitch gives every extension your language, the light or dark theme and the state of
  the video player; GW2 Armoury uses these only to show the build in your language and theme and to
  stay out of the way of the player's controls.
- To show item, trait, skill, skin and dye names, icons and colours (and, when the streamer shows the character line,
  race and title names and the guild's name and tag), your browser downloads public game data from
  `api.guildwars2.com` and images from `render.guildwars2.com`, both run by ArenaNet. Like any
  website, those servers can see your IP address; see ArenaNet's privacy policy.
- That public game data and the streamer's last build are cached in your browser's local storage so the
  extension loads faster and makes fewer requests. The video overlay also keeps there today's date and
  the ID numbers of the channels where it has reminded you of the streamer's build today, so it does that
  only once a day per channel; an older day's list is ignored and replaced. None of this leaves your browser, and you
  can clear it at any time by clearing your browser's site data.
- **Copy build code** writes the in-game build code to your clipboard only when you click it. The
  extension never reads your clipboard.

## Third parties

The extension runs inside Twitch and uses ArenaNet's public API:

- Twitch: [privacy notice](https://www.twitch.tv/p/legal/privacy-notice/)
- ArenaNet: [privacy policy](https://www.arena.net/en/legal/privacy-policy)

GW2 Armoury is an unofficial fan extension. It isn't affiliated with, endorsed, sponsored or approved
by ArenaNet or NCSOFT. Guild Wars 2 names, images and data belong to ArenaNet, LLC.

## Children

The extension doesn't knowingly collect data from anyone, including children under 13.

## This page

This policy describes GW2 Armoury as it is today. The date at the top is the last time it was
checked against the extension.

## Contact

Questions: email [mewleaf1@gmail.com](mailto:mewleaf1@gmail.com).

{% include gw2-notice.html %}
