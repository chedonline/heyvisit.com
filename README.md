# heyvisit.com

A walking loop through Toronto that starts and ends at Union Station. The day opens as a paragraph; every place in it is a street sign you can open.

One page, no build step: everything is in `index.html`. Stops, streets and the words the paragraph uses are in `STOPS`; the loops are in `LOOPS`, one for every mix of interests, for 5 hours and 9 hours. `LONG` holds the 12 and 24 hour trips as `day | evening | next morning`. `OPEN` holds the hours for each day of the week and `WEEK` the walks for Mondays, Tuesdays and Sundays, wherever the usual one would meet a closed door; a start time is only offered when every stop is open. `holiday()` names the days when the usual hours don't hold. `CITIES` fills the city picker: add a city only once it has checked loops of its own.

Pressing a pin opens its sign beside the map on wide screens and in `#sheet`, over the bottom of the screen, on narrow ones; the map stays in view. `#ago` in the address opens that stop. "Start from where I am" reads the visitor's position once, only when pressed, and works out the nearest stop in the page; the position leaves the page only inside the Google Maps link the visitor opens.

The map is real: `MAP` holds streets, shoreline and parks, and `LEGS` the streets walked between every pair of stops, both as encoded polylines from OpenStreetMap (© OpenStreetMap contributors, ODbL). `WALK` holds the same walks in metres. Each loop was checked against opening and closing times at every start time on offer, so check them again if a stay, a stop or its hours change. If a stop moves, change its `at` and measure its row in `WALK` and its lines in `LEGS` again. Fonts (Fraunces, Overpass, both SIL Open Font License) are served from `fonts/`.
