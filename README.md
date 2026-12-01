# HaulPath

A simple route planner for car haulers. Works on iPhone (Safari → Share → Add to Home Screen).

- Paste your loads in English or Portuguese, for example:
  ```
  PEGAR SONATA IAA
  IAA Dallas/Ft. Worth, 4226 E Main St, Grand Prairie, TX 75050
  ```
  Each block becomes one car. A block starting with ENTREGAR or DELIVER becomes the drop-off.
- Puts the pickups in the shortest order and shows them on a map with a color and number per car.
- Shows miles, diesel cost, pay and profit for the trip.

Trips are saved only on your own phone. Addresses are found with [OpenStreetMap](https://www.openstreetmap.org/copyright) (Nominatim).

**Not yet:** low bridge and truck restriction checks. Use a truck GPS for driving.

Map outlines: [us-atlas](https://github.com/topojson/us-atlas) (U.S. Census Bureau data).
