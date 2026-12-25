# Google Maps API

<!-- Generated from Clair's API catalog. Do not edit by hand. -->

Local businesses from Google Maps: phone, website, coordinates, ratings, hours, and the emails and social profiles their websites publish. Docs: https://clair.im/docs/search-api/google-maps

## Places: `GET /v1/google-maps/search`

MCP tool: `google_maps_search`. Usually 1 to 5 s.

One Maps results list per request: 20 places, or up to 120 with places, the most Google lists for one search; Google ends some lists sooner. Repeats removed. Put the area in q, or pass latitude and longitude to search around a point. Phone and website come with most places, storefronts (cafés, restaurants, dentists) included; price, the week's hours, and reviews are on GET /v1/google-maps/place. For more than one list holds, Area Search (GET /v1/google-maps/area) searches a square as a grid of tiles.

| Parameter | Required | Description |
| --- | --- | --- |
| `q` | yes | What and where, as typed into Maps: `coffee in Austin TX`. |
| `country` | no | ISO 3166-1 alpha-2 country the search is made from. Default `us`. Results are in English. |
| `latitude` | no | Center the map here. Send with `longitude`. |
| `longitude` | no | Center the map here. Send with `latitude`. |
| `zoom` | no | Map zoom 3 to 21 when `latitude` is set. Default 14. |
| `places` | no | How many places to load, 1 to 120, and the most returned. Fewer come back when Google ends the list sooner. Default 20. |

Example: `GET /v1/google-maps/search?q=plumbers+in+Denver&country=us`

Returns: count, total_results (null), results[], next_cursor (null). results[]: position, title, place_id, data_id, cid, latitude, longitude, rating, reviews_count, category, price, address, open_state, phone, website, description, wheelchair_accessible, action_links[]{label, url}, thumbnail, sponsored, url.

## Area Search: `GET /v1/google-maps/area`

MCP tool: `google_maps_area`. Usually 2 to 20 s.

Searches a square around latitude and longitude, radius_km to each side, as a grid of Maps searches, and returns each place inside the square once. The square is searched first; a part whose list was full is split into four and searched again closer in, twice at most, so a call searches 1 to 21 map tiles. A sparse area is one tile. Put only the category in q (dentist, not dentist in Chicago): a q that names a place searches that place from every tile. Phone and website come with most places. tiles says how many tiles were searched and how many did not load.

| Parameter | Required | Description |
| --- | --- | --- |
| `q` | yes | The category, as typed into Maps, without a place name: `dentist`, `coffee`. |
| `latitude` | yes | The square's center. Send with `longitude`. |
| `longitude` | yes | The square's center. Send with `latitude`. |
| `radius_km` | no | From the center to each side of the square, 0.5 to 20 km. Default 5: a 10 x 10 km square. |
| `country` | no | ISO 3166-1 alpha-2 country the search is made from. Default `us`. Results are in English. |

Example: `GET /v1/google-maps/area?q=coffee&latitude=47.6101&longitude=-122.3344&radius_km=1.5`

Returns: area {north, south, east, west}, tiles {searched, failed}, count, total_results (null), results[] (as Places: position, title, place_id, data_id, cid, latitude, longitude, rating, reviews_count, category, price, address, open_state, phone, website, description, wheelchair_accessible, action_links[], thumbnail, sponsored, url; action_links and sponsored can be null), next_cursor (null).

## Place Details: `GET /v1/google-maps/place`

MCP tool: `google_maps_place`. Usually 1 to 3 s.

place_id comes from a search result or any Google Places source. place.view is full or limited: the limited view has no review count, histogram, or reviews. reviews are up to five Google shows first, with their full text, the minute they were posted, and the owner's reply. review_topics is usually empty.

| Parameter | Required | Description |
| --- | --- | --- |
| `place_id` | yes | Google place id, such as `ChIJszGcvzV0bIcR3_6j5Gru8sM`, from a search result or any Google Places source. |
| `country` | no | ISO 3166-1 alpha-2 country the page is loaded from. Default `us`. |

Example: `GET /v1/google-maps/place?place_id=ChIJszGcvzV0bIcR3_6j5Gru8sM`

Returns: place: view, title, place_id, data_id, cid, latitude, longitude, rating, reviews_count, rating_distribution[{stars, reviews_count, percent}], category, price, address, located_in, plus_code, phone, phone_e164, website, hours[]{day, hours}, attributes[], wheelchair_accessible, review_topics[]{topic, mentions}, reviews[]{review_id, author, author_url, local_guide, author_reviews_count, rating, date_text, text, owner_response}, thumbnail, url.

## Leads: `GET /v1/google-maps/contacts`

MCP tool: `google_maps_contacts`. Usually 5 to 15 s.

Searches Maps for q in location and returns up to 20 places, each with its listing (title, place_id, coordinates, rating, category, address, phone, website) and what its website publishes: emails, other phone numbers, and links to its Facebook, Instagram, LinkedIn, X, TikTok, and YouTube. A place whose website lists no email still comes, with emails empty.

| Parameter | Required | Description |
| --- | --- | --- |
| `q` | yes | What to search Maps for: `dentist`, `plumber`, `coffee`. |
| `location` | yes | Where, as text: a city and its country, such as `Denver, USA`. |

Example: `GET /v1/google-maps/contacts?q=dentist&location=Denver%2C+USA`

Returns: count, total_results (null), results[]: position, title, place_id, cid, latitude, longitude, rating, reviews_count, category, categories[], address, phone, website, domain, emails[], phones[], social[] {network, url}, url; next_cursor (null).
