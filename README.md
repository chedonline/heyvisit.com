# heyvisit.com

A walking loop through Toronto that starts and ends at Union Station. The day opens as a paragraph; every place in it is a street sign you can open.

One page, no build step: everything is in `index.html`. Stops, streets and the words the paragraph uses are in `STOPS`; the loops are in `LOOPS`, one for every mix of interests, for half a day and a full day.

The map is real: `MAP` holds streets, shoreline and parks, and `LEGS` the streets walked between every pair of stops, both as encoded polylines from OpenStreetMap (© OpenStreetMap contributors, ODbL). `WALK` holds the same walks in metres. Each loop was checked against opening and closing times at every start time on offer, so check them again if a stay, a stop or its hours change. If a stop moves, change its `at` and measure its row in `WALK` and its lines in `LEGS` again. Fonts (Fraunces, Overpass, both SIL Open Font License) are served from `fonts/`.
