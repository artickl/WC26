# WC26

WC26 is a circular World Cup 2026 knockout map presented as a single-page,
static web experience. Instead of a traditional left-to-right tree, the bracket
is drawn as concentric rings, with the early rounds on the outside and the
final at the center. Teams are represented by circular flag icons, and the
winning path moves inward like a maze, guiding each successful team toward the
final as results become available.

## Idea

The project is built around a simple visual idea: turn the full knockout stage
into a radial bracket that feels like a circular tournament map. As matches
resolve, the winning team advances through the structure like a maze, finding a
clear route toward the trophy in the middle and making the full path to the
title visible at a glance.

Because the app is fully static, it can be hosted anywhere that serves files.
All updates happen in the browser, which fetches match data and redraws the
state of the bracket without requiring a backend or build pipeline.

## Live Version

The project is available here:

[https://wc26.zavyalov.site/](https://wc26.zavyalov.site/)

## Description

- Single-page static widget
- Circular World Cup knockout map for the 2026 FIFA World Cup
- Match results update in the browser
- Winning sections are highlighted in bold
- Losing teams are greyed out after elimination
- The final winner remains colored through a maze-like path of victories between rounds
- Winners advance inward toward the center
- Designed to be lightweight and easy to host

## Credits

This version is based on the original WC26 repository by ShadyMccoy:
[https://github.com/ShadyMccoy/WC26](https://github.com/ShadyMccoy/WC26)

Flags are provided by Flagpedia through their free flag CDN service:
[https://flagpedia.net](https://flagpedia.net)
[https://flagcdn.com](https://flagcdn.com)

Result information comes from openfootball, specifically from the 2026 World Cup feed:
[https://github.com/openfootball](https://github.com/openfootball)
[https://raw.githubusercontent.com/openfootball/worldcup.json/master/2026/worldcup.json](https://raw.githubusercontent.com/openfootball/worldcup.json/master/2026/worldcup.json)

Big thanks to Flagpedia and openfootball for making this project possible.