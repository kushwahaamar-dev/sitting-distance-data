# Sitting Distance data

Map data for [Sitting Distance](https://github.com/kushwahaamar-dev/sitting-distance), a web page that lights the streets a person can reach when they need a seat every so many metres. For each of 162 cities the folder holds the walkable streets, the mapped seats (878,386 in all) and everyday places such as pharmacies and bus stops, cut into small files that the page loads one at a time.

It is published as a GitHub Pages site, https://kushwahaamar-dev.github.io/sitting-distance-data/, from a repository with one commit. The code that makes and reads it is in https://github.com/kushwahaamar-dev/sitting-distance, under the MIT licence. The data is under the Open Database Licence 1.0 (see LICENSE).

## Attribution

Please credit the data like this:

> Contains data from OpenStreetMap contributors, available under the Open Database Licence 1.0, and from the city lists named in SOURCES.md. Changed: merged, filtered and cut into cells by Sitting Distance.

SOURCES.md has the publisher, licence, link and date of every list, and the credit line each one asks for.

## The files

- `index.json`: the cities. Each has its name in its own language and in English, its country, time zone, box, a good place to start from (`start`, with its name in Latin letters as well where it needs one) and its counts.
- `CITY.json`, for example `madrid.json`: one city. Its sources with dates, every tile with its size and counts, the seats kept and the seats dropped with the reason, and the ways dropped.
- `cells/13/X/Y.cell`: the cell for web map tile X, Y at zoom 13, about 3 to 3.7 km across. Cities share this folder; a tile belongs to one city. The biggest is 0.65 MiB.
- `SOURCES.md`, `LICENSE`: where the data comes from, and the licence.
- `index.html`, `404.html`, `.nojekyll`: the page of the site, its not-found page, and the file that tells GitHub Pages to serve every file as it is.

The whole folder is 315 MiB before gzip, and no file is above 50 MB.

## The cell format

```
"SDC", version 1 (1 byte), body length (4 bytes, little endian), body, CRC-32 of the body (4 bytes)
body:  the tile key, the day it was made, the sources (name, licence, link, date)
       the street names that ways and places point to
       nodes: count, OpenStreetMap ids (left out where they can be worked out), longitudes, latitudes
       ways: count, ids, then for each its kind (path, square, street, road, main, steps), flags, name, nodes
       seats: position, the way and piece it is joined to, place along it, distance off it,
              kind (bench, stop, shelter, picnic, wall), back and arms (yes, no, unknown), sources, OSM id, date
       places: position, the way it is joined to, kind (pharmacy, food, doctor, cafe, toilet, ...), name, OSM id
numbers have variable length; positions and ids are stored as the step from the one before
positions are kept to 1e-6 degree (11 cm); the file is not compressed, so serve it with gzip or brotli
cells next to each other share ways by OpenStreetMap id, and the page merges them
```

`src/cells/format.ts` in the code repository reads and writes it.

## How it was made

The folder was written by `data/rebuild.ts` on 2026-12-26. For each city it downloaded the Geofabrik extract of its region (the extracts are from 2026-12-24 to 2026-12-26) and read the streets, seats and places inside the city's box. Where the city publishes a list of its seats, it downloaded that and merged it with what OpenStreetMap has, keeping one seat where both name the same spot. Each seat then went through the same rules:

- It counts only if it is at street level and open to anyone. Indoor, underground, other levels, private, customers only and disused seats are dropped.
- Leaning bars are not seats. Picnic tables are kept and marked as picnic tables, so the page can leave them out.
- A seat must be within 20 m of a walkable way (60 m inside a square), and the short way to it must not cross a wall, fence, railway or water. Otherwise it is dropped.
- Benches in a square join the ways into the square.

Every dropped seat is counted by reason in the city file. A seat missing from the map says nothing about whether there is a seat: it may be unmapped, broken or taken.

## Make one city again

You need Node 22.18 or later, curl and uv. In a copy of the code repository:

```
npm install
node data/rebuild.ts --out PATH_TO_THIS_FOLDER bordeaux
node data/check.ts PATH_TO_THIS_FOLDER
```

With no city name it makes all of them. It downloads each extract, reads it, makes the cells and deletes the extract. A city whose new build kept 30% fewer seats than the one in the folder is not replaced, and the run ends with an error. The places to start from are in `data/cities.ts`.

## Sizes

Every cell takes at most 500 KiB gzipped.

## The cities

| City | Seats | Cells | Made |
| --- | --- | --- | --- |
| Aarhus | 2418 | 12 | 2026-12-26 |
| Adelaide | 3959 | 16 | 2026-12-26 |
| Amsterdam | 8423 | 25 | 2026-12-26 |
| Annecy | 2136 | 9 | 2026-12-26 |
| Antwerp | 3838 | 16 | 2026-12-26 |
| Athens | 5381 | 12 | 2026-12-26 |
| Auckland | 2427 | 12 | 2026-12-26 |
| Augsburg | 3397 | 16 | 2026-12-26 |
| Barcelona | 34889 | 18 | 2026-12-26 |
| Basel | 2396 | 9 | 2026-12-26 |
| Bath | 1188 | 9 | 2026-12-26 |
| Bergen | 1664 | 16 | 2026-12-26 |
| Berlin | 23435 | 36 | 2026-12-26 |
| Bern | 2671 | 6 | 2026-12-26 |
| Bilbao | 1759 | 6 | 2026-12-26 |
| Birmingham | 1786 | 20 | 2026-12-26 |
| Bologna | 1924 | 12 | 2026-12-26 |
| Bonn | 3680 | 16 | 2026-12-26 |
| Bordeaux | 6841 | 16 | 2026-12-26 |
| Boston | 6630 | 16 | 2026-12-26 |
| Bratislava | 5756 | 12 | 2026-12-26 |
| Breda | 2851 | 16 | 2026-12-26 |
| Bremen | 3260 | 20 | 2026-12-26 |
| Brighton | 1201 | 11 | 2026-12-26 |
| Brisbane | 4107 | 12 | 2026-12-26 |
| Bristol | 2732 | 16 | 2026-12-26 |
| Brno | 6902 | 12 | 2026-12-26 |
| Bruges | 1395 | 6 | 2026-12-26 |
| Brussels | 8778 | 20 | 2026-12-26 |
| Budapest | 11359 | 20 | 2026-12-26 |
| Calgary | 6084 | 24 | 2026-12-26 |
| Cambridge | 1495 | 9 | 2026-12-26 |
| Canberra | 4732 | 20 | 2026-12-26 |
| Cardiff | 1235 | 14 | 2026-12-26 |
| Christchurch | 1759 | 9 | 2026-12-26 |
| Cologne | 6763 | 25 | 2026-12-26 |
| Copenhagen | 6764 | 16 | 2026-12-26 |
| Dijon | 1815 | 9 | 2026-12-26 |
| Dortmund | 3461 | 16 | 2026-12-26 |
| Dresden | 6567 | 20 | 2026-12-26 |
| Dublin | 1827 | 12 | 2026-12-26 |
| Dundee | 1765 | 20 | 2026-12-26 |
| Düsseldorf | 4716 | 16 | 2026-12-26 |
| Edinburgh | 3139 | 23 | 2026-12-26 |
| Edmonton | 6192 | 30 | 2026-12-26 |
| Eindhoven | 4362 | 15 | 2026-12-26 |
| Essen | 4451 | 20 | 2026-12-26 |
| Florence | 1465 | 12 | 2026-12-26 |
| Frankfurt | 6140 | 20 | 2026-12-26 |
| Freiburg | 2040 | 9 | 2026-12-26 |
| Galway | 347 | 7 | 2026-12-26 |
| Gdańsk | 7619 | 16 | 2026-12-26 |
| Geneva | 3697 | 12 | 2026-12-26 |
| Genoa | 1717 | 7 | 2026-12-26 |
| Ghent | 2488 | 9 | 2026-12-26 |
| Glasgow | 1861 | 15 | 2026-12-26 |
| Gothenburg | 4933 | 20 | 2026-12-26 |
| Granada | 1995 | 6 | 2026-12-26 |
| Graz | 3879 | 12 | 2026-12-26 |
| Grenoble | 6093 | 9 | 2026-12-26 |
| Groningen | 2390 | 20 | 2026-12-26 |
| Hamburg | 9381 | 25 | 2026-12-26 |
| Hanover | 5110 | 20 | 2026-12-26 |
| Heidelberg | 3068 | 9 | 2026-12-26 |
| Helsinki | 12603 | 49 | 2026-12-26 |
| Innsbruck | 3315 | 9 | 2026-12-26 |
| Karlsruhe | 3763 | 16 | 2026-12-26 |
| Kraków | 12059 | 20 | 2026-12-26 |
| Kyoto | 2544 | 9 | 2026-12-26 |
| Lausanne | 2773 | 6 | 2026-12-26 |
| Leeds | 752 | 6 | 2026-12-26 |
| Leipzig | 5134 | 20 | 2026-12-26 |
| Leuven | 1876 | 6 | 2026-12-26 |
| Lille | 5063 | 16 | 2026-12-26 |
| Linz | 2032 | 12 | 2026-12-26 |
| Lisbon | 4323 | 11 | 2026-12-26 |
| Liverpool | 1203 | 16 | 2026-12-26 |
| Ljubljana | 3135 | 12 | 2026-12-26 |
| Łódź | 6712 | 16 | 2026-12-26 |
| London | 18473 | 42 | 2026-12-26 |
| Lübeck | 1428 | 12 | 2026-12-26 |
| Lucerne | 1917 | 6 | 2026-12-26 |
| Luxembourg | 2005 | 6 | 2026-12-26 |
| Lyon | 10801 | 16 | 2026-12-26 |
| Madison | 930 | 9 | 2026-12-26 |
| Madrid | 75638 | 30 | 2026-12-26 |
| Málaga | 3282 | 8 | 2026-12-26 |
| Malmö | 2046 | 12 | 2026-12-26 |
| Manchester | 1581 | 12 | 2026-12-26 |
| Marseille | 3144 | 15 | 2026-12-26 |
| Melbourne | 8083 | 20 | 2026-12-26 |
| Milan | 29550 | 24 | 2026-12-26 |
| Minneapolis | 2165 | 9 | 2026-12-26 |
| Montpellier | 1972 | 9 | 2026-12-26 |
| Montreal | 14481 | 25 | 2026-12-26 |
| Munich | 14823 | 20 | 2026-12-26 |
| Münster | 2061 | 9 | 2026-12-26 |
| Nantes | 5909 | 16 | 2026-12-26 |
| New York | 16425 | 22 | 2026-12-26 |
| Newcastle | 1733 | 20 | 2026-12-26 |
| Nice | 1426 | 6 | 2026-12-26 |
| Norwich | 746 | 9 | 2026-12-26 |
| Nottingham | 1759 | 16 | 2026-12-26 |
| Nuremberg | 3789 | 12 | 2026-12-26 |
| Odense | 1018 | 9 | 2026-12-26 |
| Oslo | 4972 | 12 | 2026-12-26 |
| Ottawa | 4660 | 8 | 2026-12-26 |
| Oxford | 1188 | 12 | 2026-12-26 |
| Palma | 772 | 6 | 2026-12-26 |
| Paris | 24778 | 28 | 2026-12-26 |
| Perth | 1670 | 6 | 2026-12-26 |
| Portland | 2210 | 16 | 2026-12-26 |
| Porto | 1952 | 12 | 2026-12-26 |
| Potsdam | 2599 | 12 | 2026-12-26 |
| Poznań | 7734 | 16 | 2026-12-26 |
| Prague | 13656 | 20 | 2026-12-26 |
| Quebec City | 1765 | 12 | 2026-12-26 |
| Regensburg | 1686 | 9 | 2026-12-26 |
| Rennes | 3728 | 9 | 2026-12-26 |
| Reykjavík | 1384 | 18 | 2026-12-26 |
| Riga | 5181 | 20 | 2026-12-26 |
| Rome | 3625 | 20 | 2026-12-26 |
| Rostock | 4971 | 25 | 2026-12-26 |
| Rotterdam | 5765 | 24 | 2026-12-26 |
| Salzburg | 1545 | 9 | 2026-12-26 |
| San Francisco | 6274 | 17 | 2026-12-26 |
| San Sebastián | 892 | 4 | 2026-12-26 |
| Seattle | 2877 | 16 | 2026-12-26 |
| Seville | 2106 | 9 | 2026-12-26 |
| Sheffield | 1947 | 20 | 2026-12-26 |
| Singapore | 2343 | 11 | 2026-12-26 |
| Stockholm | 6397 | 24 | 2026-12-26 |
| Strasbourg | 3114 | 9 | 2026-12-26 |
| Stuttgart | 5854 | 16 | 2026-12-26 |
| Sydney | 6825 | 12 | 2026-12-26 |
| Tallinn | 6449 | 19 | 2026-12-26 |
| Tampere | 1558 | 20 | 2026-12-26 |
| The Hague | 9538 | 17 | 2026-12-26 |
| Tokyo | 1424 | 4 | 2026-12-26 |
| Toronto | 9120 | 30 | 2026-12-26 |
| Toulouse | 5065 | 12 | 2026-12-26 |
| Tours | 4045 | 16 | 2026-12-26 |
| Trieste | 514 | 6 | 2026-12-26 |
| Trondheim | 1833 | 19 | 2026-12-26 |
| Turin | 3077 | 12 | 2026-12-26 |
| Turku | 1759 | 16 | 2026-12-26 |
| Utrecht | 8832 | 16 | 2026-12-26 |
| Valencia | 9166 | 12 | 2026-12-26 |
| Vancouver | 6179 | 19 | 2026-12-26 |
| Venice | 1280 | 14 | 2026-12-26 |
| Verona | 1511 | 12 | 2026-12-26 |
| Victoria | 2582 | 6 | 2026-12-26 |
| Vienna | 21617 | 25 | 2026-12-26 |
| Vilnius | 2454 | 15 | 2026-12-26 |
| Warsaw | 15794 | 20 | 2026-12-26 |
| Washington | 2426 | 9 | 2026-12-26 |
| Wellington | 3316 | 9 | 2026-12-26 |
| Wrocław | 8273 | 12 | 2026-12-26 |
| York | 2096 | 16 | 2026-12-26 |
| Zagreb | 5644 | 15 | 2026-12-26 |
| Zaragoza | 1170 | 9 | 2026-12-26 |
| Zurich | 12189 | 16 | 2026-12-26 |

Tried and left out:

- Chicago: OpenStreetMap has 1,457 benches in the 21 cells we made, 3,243 seats with bus stops, which is 31 seats for every 100 km of street. The rule was to leave out a city below 40.
- Zurich (the city's own list) and Washington (its bus stop list): the list's licence or data could not be read, or the list is retired. See data/lists/LICENCES.md in the code repository. Both are published from OpenStreetMap alone, as is Antwerp, whose own list was dropped for the same reason.
- Savannah: OpenStreetMap gives 72 seats in the 6 cells we made, 4.2 for every 100 km of street, below the 40 we ask for.
- Denver: OpenStreetMap gives 1,284 seats in the 16 cells we made, 15.8 for every 100 km of street, below the 40 we ask for.
- Pittsburgh: OpenStreetMap gives 941 seats in the 12 cells we made, 20.5 for every 100 km of street, below the 40 we ask for.
- Taipei: OpenStreetMap gives 1,129 seats in the 8 cells we made, 22.9 for every 100 km of street, below the 40 we ask for. A tighter box on the centre did not lift it to 40.
- Hong Kong: OpenStreetMap gives 881 seats in the 8 cells we made, 24.1 for every 100 km of street, below the 40 we ask for. A tighter box on the centre did not lift it to 40.
- Philadelphia: OpenStreetMap gives 1,373 seats in the 16 cells we made, 24.7 for every 100 km of street, below the 40 we ask for.
- Cork: OpenStreetMap gives 452 seats in the 9 cells we made, 24.7 for every 100 km of street, below the 40 we ask for.
- San Diego: OpenStreetMap gives 1,319 seats in the 16 cells we made, 25.8 for every 100 km of street, below the 40 we ask for.
- Belfast: OpenStreetMap gives 694 seats in the 16 cells we made, 27.5 for every 100 km of street, below the 40 we ask for. A tighter box on the centre did not lift it to 40.
- Naples: OpenStreetMap gives 824 seats in the 12 cells we made, 29.6 for every 100 km of street, below the 40 we ask for. A tighter box on the centre did not lift it to 40.
- Osaka: OpenStreetMap gives 1,751 seats in the 9 cells we made, 29.7 for every 100 km of street, below the 40 we ask for. A tighter box on the centre did not lift it to 40.
- Los Angeles: OpenStreetMap gives 2,558 seats in the 16 cells we made, 30.0 for every 100 km of street, below the 40 we ask for. A tighter box on the centre did not lift it to 40.
- Alicante: OpenStreetMap gives 423 seats in the 7 cells we made, 31.3 for every 100 km of street, below the 40 we ask for. A tighter box on the centre did not lift it to 40.
- Austin: OpenStreetMap gives 1,327 seats in the 9 cells we made, 31.7 for every 100 km of street, below the 40 we ask for. A tighter box on the centre did not lift it to 40.
- Baltimore: OpenStreetMap gives 1,320 seats in the 9 cells we made, 32.5 for every 100 km of street, below the 40 we ask for. A tighter box on the centre did not lift it to 40.
- Ann Arbor: OpenStreetMap gives 912 seats in the 9 cells we made, 33.8 for every 100 km of street, below the 40 we ask for. A tighter box on the centre did not lift it to 40.
- Hobart: OpenStreetMap gives 359 seats in the 6 cells we made, 35.9 for every 100 km of street, below the 40 we ask for. A tighter box on the centre did not lift it to 40.
- Exeter: OpenStreetMap gives 444 seats in the 9 cells we made, 38.0 for every 100 km of street, below the 40 we ask for. A tighter box on the centre did not lift it to 40.
- Padua: OpenStreetMap gives 833 seats in the 9 cells we made, 39.7 for every 100 km of street, below the 40 we ask for. A tighter box on the centre did not lift it to 40.
