# 美比拌飯 map

Places from @mabimbap's TikTok captions, on a map with a category filter.

- Videos read: 268 (268 TikToks (all of them)).
- Places: 335. Categories: Food 309, Sights 16, Stays 6, Shopping 4.
- Cities: Taipei 228, New Taipei 45, Yilan 20, Taoyuan 15, Keelung 10, Nantou 6, Tainan 6, Kaohsiung 4, Chiayi 1.
- Pins: exact 297, street level 34, no pin 4.

## How it was made
1. Video list collected from the TikTok profile page (signed out).
2. Each video page downloaded; caption read from its embedded JSON.
3. Places taken from captions: addresses plus the shop name next to them; for captions that only list shop names, the name alone.
4. Pins from OpenStreetMap (Nominatim). "Exact" = house number matched; "street level" = right street; "found by name" = no address in the caption, pin came from searching the shop's name, so check it.
5. Category (Food, Shopping, Sights & activities, Stays) guessed from the name and caption words.

The same place in several videos is one entry, noted as "Also in N other videos".
