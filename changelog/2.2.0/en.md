---
version: 2.2.0
date: 2026-12-21
channel: stable
title: All the way down
github: https://github.com/SummaCristian/poliaule/releases/tag/2.2.0
---
- The Campus sheet now reaches all the way to the bottom of the screen, under Safari's toolbar on iPhone
- Small fixes for the Christmas decorations, the classroom page's glass, the Date picker and the language switch
- Updated Vitrium to 0.11
<!-- more -->
This one is about a detail that had been bugging me for a while: the Campus tab's sheet stopped right above Safari's toolbar, leaving a strip of map under it, as if it had run out of glass halfway down.

I finally found out how to draw under there without Safari going crazy. The sheet now goes all the way to the bottom edge of the screen in Safari, and the building cards slide under the tab bar and the toolbar, blurred behind the glass.

![The Campus sheet before](media/sheet-before.webp "Before: the sheet stops above the toolbar") ![The Campus sheet after](media/sheet-after.webp "After: it reaches the bottom of the screen")

## Other changes
- A few small fixes: the banner's Christmas garland no longer spills out of its box when the box changes width, the glass in the classroom page is lighter again after Vitrium 0.10 made it a bit too heavy, the Today badge steps aside while the Date picker is open, and switching language while the changelog is open from Settings now updates it properly
- Updated Vitrium, the UI library behind PoliAule, to 0.11
- The backend (the scrapers that collect the data from PoliMi and the API that serves it to the app) has moved out to a home of its own, [PoliAule-Backend](https://github.com/SummaCristian/PoliAule-Backend), and this repository is now just the app. Nothing changes for you, but everything is much tidier now (moving out is always a good excuse to clean up)
