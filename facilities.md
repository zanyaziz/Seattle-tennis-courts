# Seattle + Eastside Tennis Facilities Database

Researched Dec 29, 2026. **279 facilities, ~869 courts** (where counts known). Data: `facilities.json` (same folder). Lat/lng approximate (`lat_lng_approx: true`) — good for map dots, not navigation.

## Counts

- Seattle: 70
- Bellevue: 39
- Renton: 16
- Sammamish: 15
- Redmond: 13
- Kirkland: 12
- Issaquah: 9
- Shoreline: 9
- Mercer Island: 8
- Edmonds: 7
- Bothell: 7
- Everett: 7
- Woodinville: 6
- Kent: 6
- Federal Way: 6
- Tukwila: 5
- Mill Creek: 5
- Snoqualmie: 4
- Lynnwood: 4
- Mountlake Terrace: 3
- Lake Forest Park: 3
- Kenmore: 3
- Burien: 3
- SeaTac: 3
- North Bend: 2
- Brier: 2
- White Center: 2
- Normandy Park: 2
- Des Moines: 2
- Duvall: 2
- Snohomish: 2
- Newcastle: 1
- Carnation: 1

- Indoor only: 10; both indoor+outdoor: 11; outdoor only: 258
- Lighted: 66; unlighted: 64; partial: 5; unknown: 144

## How booking / cost works
- **Cost categories (`cost_category` in JSON, used by map filter; simplified Dec 29, 2026):** only three values — `free` 216, `paid` 11, `private` 52. Map dropdown: **Free or paid** (default; shows Free + Paid = 227, Private clubs hidden until selected), **Free**, **Paid**, **Private clubs**.
  - **Free** = truly free walk-on courts, including school / community-college / university outdoor courts (unless a city requires booking them) and public parks where a paid reservation is only optional (e.g. Seattle Parks outdoor courts, free walk-on with optional $16/hr reservation).
  - **Paid** = a reservation/payment is required to play, via a city website or a pay-per-use club, with no monthly/yearly subscription required: Amy Yee Tennis Center (indoor), Gorin Bellevue/Redmond/Tukwila, Eastside TC, Robinswood, Woodinville Sports Club (pass), BETC guest play, Nordstrom Tennis Center UW (affiliates), Aubrey Davis Park and Homestead Park (Mercer Island city sport-court reservations, $25/hr; free drop-in unconfirmed).
  - **Private clubs** = paid plus a monthly/yearly membership/subscription, or HOA/residents-only access (incl. private-school courts with no public access): e.g. Seattle Tennis Club, Central Park, Bellevue Club, Bay Club, TCSP, Mercer Island CC, Columbia Pine Lake/Silver Lake, Edgebrook, Forest Crest, Mill Creek TC, swim/tennis and HOA clubs.
- **Seattle Parks outdoor (most Seattle entries):** free walk-on when not reserved; optional reservation $16/hr via ActiveNet/Amy Yee (206) 684-4764, at least 24h ahead, no same-day outdoor reservations. Official court-by-court table (surface, lights, backboard): https://atomicdesign.seattle.gov/parks/reserve/tennis-courts
- **Amy Yee indoor:** paid public, 10 indoor, reserve 1-6 days ahead.
- **Gorin Bellevue/Redmond:** paid public, CourtReserve. **Gorin Tukwila:** paid public, AccuSportView. **Eastside TC:** paid public, RacquetDesk, max 2 days ahead. **Robinswood:** paid public city, phone-only 425-452-7690, 6 days ahead.
- **Private-club indoor:** Central Park, Bellevue Club, Bay Club Bellevue/Harbor Square, TCSP, Seattle Tennis Club, Mercer Island CC, Columbia Pine Lake, Edgebrook, Forest Crest. (Woodinville Sports Club pass and Nordstrom UW are categorized Paid.)
- **No verified indoor tennis** in Shoreline, Renton, Bothell, Issaquah (pickleball only at Issaquah CC), or Mercer Island parks — nearest options are in the JSON notes / indoor list.
- Excluded: Cowen Park (under construction), Seattle parks with no verified tennis in official table (Dahl, Golden Gardens, Interbay, Judkins, Maple Leaf, Northacres, Queen Anne Bowl, Ross, Van Asselt, View Ridge, etc.).

## Indoor / both (map priority)
| Facility | City | Courts | Cost | Booking |
|---|---|---|---|---|

| Amy Yee Tennis Center | Seattle | 16 | Paid indoor; free outdoor walk-on, $16/hr outdoor reservation | ActiveNet via Amy Yee (206) 684-4764; https://www.seattle.gov/parks/rentals-and-permits/tennis-courts |
| Gorin Tennis Bellevue (Bellevue Tennis Academy) | Bellevue | 4 | Paid public, no membership; CourtReserve rentals 30-min increments | CourtReserve https://app.courtreserve.com/Online/Reservations/Bookings/7306?sId=17100 ; https://www.gorintennis.com/our-washington-locations/bellevue |
| Gorin Tennis Redmond (RTC) | Redmond | 9 | Paid public, no membership; CourtReserve | CourtReserve https://app.courtreserve.com/Online/Reservations/Bookings/7306?sId=17101 ; https://www.gorintennis.com/our-washington-locations |
| Gorin Sports Tukwila | Tukwila | 5 | Paid public, no membership; AccuSportView, account balance/top-up | https://tukwila.my.accusportview.com/ ; https://www.gorintennis.com/ |
| Eastside Tennis Center (TOPs Kirkland) | Kirkland | 6 | Paid public; 75-min reservations, doubles from $14/person, singles from $22/person +10.3% tax | RacquetDesk https://estc.racquetdesk.net/login/index.html ; https://www.topskirkland.org/eastsidetenniscenter |
| Robinswood Tennis Center | Bellevue | 8 | Paid public City of Bellevue, no membership; indoor singles 60min $36, outdoor singles $18, doubles higher | Phone only 425-452-7690, up to 6 days ahead from 8:30am; https://bellevuewa.gov/city-government/departments/parks/sports-and-athletics/robinswood-tennis-center |
| Mercer Island Country Club | Mercer Island | 15 | Private membership | https://www.mercerislandcc.com/Our_Club |
| Central Park Tennis Club | Kirkland | 18 | Private member-owned | http://www.centralparktennisclub.com/ |
| Bellevue Club | Bellevue | 6 | Private membership | https://www.bellevueclub.com/move/tennis/ |
| Columbia Athletic Clubs - Pine Lake | Sammamish | 4 | Private membership | https://www.columbiaathletic.com/pine-lake/ |
| Tennis Center Sand Point (TCSP / Bay Club) | Seattle | 10 | Membership required to reserve; guest fee with member | https://www.bayclubs.com/clubs/tennis-center-sand-point |
| Seattle Tennis Club | Seattle | 19 | Private club, members/reciprocal only | https://www.seattletennisclub.org/ |
| Nordstrom Tennis Center (UW) | Seattle | 6 | Restricted paid, UW affiliates | https://gohuskies.com/sports/2013/4/18/208237533 |
| Bay Club Harbor Square | Edmonds | unknown | Private membership | https://www.bayclubs.com/clubs/harborsquare |
| Bay Club Bellevue (formerly PRO Club) | Bellevue | 6 | Private membership | https://www.bayclubs.com/clubs/bellevue |
| Woodinville Sports Club | Woodinville | 9 | Paid pass/membership, CourtReserve 7-day window | https://www.woodinvillesportsclub.com/tennis |
| Edgebrook Club | Bellevue | 4 | Private member-owned, waitlist | http://www.edgebrookclub.org/ |
| Forest Crest Athletic Club | Mountlake Terrace | 5 | Private membership | http://www.forestcrest.com |
| Boeing Employees Tennis Club (BETC) | Kent | 9 | Paid public guest play + memberships | http://www.betconline.net/ |

## All facilities
| Facility | City | Type | Courts | Lighted | Free/Paid | Address |
|---|---|---|---|---|---|---|
| Bay Club Bellevue (formerly PRO Club) | Bellevue | indoor | 6 | True | Private membership | 4455 148th Ave NE, Bellevue, WA 98007 |
| Bellevue Club | Bellevue | indoor | 6 | True | Private membership | 11200 SE 6th St, Bellevue, WA 98004 |
| Cherry Crest Park | Bellevue | outdoor | 3 | unknown | Free/public park (reservations where noted) | 12404 NE 32nd St, Bellevue, WA |
| Crossroads Community Park | Bellevue | outdoor | 3 | unknown | Free/public park (reservations where noted) | 16000 NE 10th St, Bellevue, WA |
| Edgebrook Club | Bellevue | indoor | 4 | True | Private member-owned, waitlist | 13454 SE Newport Way, Bellevue, WA 98006 |
| Gorin Tennis Bellevue (Bellevue Tennis Academy) | Bellevue | indoor | 4 | True | Paid public, no membership; CourtReserve rentals 30-min increments | 13203 NE 16th St, Bellevue, WA 98005 |
| Hidden Valley Sports Park | Bellevue | outdoor | 1 | True | Free/public park (reservations where noted) | 1901 112th Ave NE, Bellevue, WA |
| Highland Community Park | Bellevue | outdoor | 2 | unknown | Free/public park (reservations where noted) | 14224 NE Bel-Red Road, Bellevue, WA |
| Lakemont Community Park | Bellevue | outdoor | 2 | unknown | Free/public park (reservations where noted) | 5170 Village Park Drive SE, Bellevue, WA |
| Robinswood Tennis Center | Bellevue | both | 8 | True | Paid public City of Bellevue, no membership; indoor singles 60min $36, outdoor singles $18, doubles higher | 2400 151st Pl SE, Bellevue, WA 98007 |
| Bothell High School | Bothell | outdoor | 6 | unknown | Free/public park (reservations where noted) | 8989 NE 185th St, Bothell, WA |
| Bay Club Harbor Square | Edmonds | both | unknown | True | Private membership | 160 W Dayton St, Edmonds, WA 98020 |
| Black Nugget Park | Issaquah | outdoor | 2 | unknown | Free/public park (reservations where noted) | 1981 24th Ave NE, Issaquah, WA |
| Central Park Issaquah | Issaquah | outdoor | 2 | unknown | Free/public park (reservations where noted) | 1907 NE Park Drive, Issaquah, WA |
| Tibbetts Valley Park | Issaquah | outdoor | 4 | unknown | Free/public park (reservations where noted) | 965 12th Ave NW, Issaquah, WA |
| Inglemoor High School | Kenmore | outdoor | 6 | unknown | Free/public park (reservations where noted) | 16000 90th Ave NE, Kenmore, WA |
| Boeing Employees Tennis Club (BETC) | Kent | indoor | 9 | True | Paid public guest play + memberships | 6727 S 199th Pl, Kent, WA 98032 |
| Central Park Tennis Club | Kirkland | both | 18 | True | Private member-owned | 5820 125th Ln NE, Kirkland, WA 98033 |
| Eastside Tennis Center (TOPs Kirkland) | Kirkland | indoor | 6 | True | Paid public; 75-min reservations, doubles from $14/person, singles from $22/person +10.3% tax | 10822 117th Pl NE, Kirkland, WA 98033 |
| Forbes Creek Park | Kirkland | outdoor | 2 | unknown | Free/public park (reservations where noted) | 11615 NE 106th Lane, Kirkland, WA |
| Heritage Park | Kirkland | outdoor | 2 | unknown | Free/public park (reservations where noted) | 111 Waverly Way, Kirkland, WA |
| Juanita Beach Park | Kirkland | outdoor | 2 | unknown | Free/public park (reservations where noted) | 9703 NE Juanita Dr, Kirkland, WA |
| Horizon View Park | Lake Forest Park | outdoor | 1 | unknown | Free/public park (reservations where noted) | 19805 47th Ave NE, Lake Forest Park, WA |
| Aubrey Davis Park (Lid Park) | Mercer Island | outdoor | 2 | False | Free drop-in unknown; paid reservations | 7000 SE 22nd St, Mercer Island, WA |
| Homestead Park | Mercer Island | outdoor | unknown | unknown | Free drop-in unknown; paid reservations | 8100 SE 40th St, Mercer Island, WA |
| Island Crest Park | Mercer Island | outdoor | 2 | True | Free/public park (reservations where noted) | 5500 Island Crest Way, Mercer Island, WA |
| Mercer Island Country Club | Mercer Island | both | 15 | True | Private membership | 8700 SE 71st St, Mercer Island, WA 98040 |
| Forest Crest Athletic Club | Mountlake Terrace | both | 5 | True | Private membership | 4901 238th St SW, Mountlake Terrace, WA 98043 |
| Lake Boren Park | Newcastle | outdoor | 2 | unknown | Free/public park (reservations where noted) | 13058 SE 84th Way, Newcastle, WA |
| Gorin Tennis Redmond (RTC) | Redmond | both | 9 | True | Paid public, no membership; CourtReserve | 10600 231st Way NE Suite B, Redmond, WA 98053 |
| Grass Lawn Park | Redmond | outdoor | 6 | True | Free/public park (reservations where noted) | 7031 148th Avenue NE, Redmond, WA |
| Hartman Park | Redmond | outdoor | 2 | unknown | Free/public park (reservations where noted) | 17300 NE 104th Street, Redmond, WA |
| Marymoor Park | Redmond | outdoor | 4 | True | Free/public park (reservations where noted) | 6046 West Lake Sammamish Pkwy NE, Redmond, WA |
| Perrigo Park | Redmond | outdoor | 2 | True | Free/public park (reservations where noted) | 9011 196th Avenue NE, Redmond, WA |
| Gene Coulon Memorial Beach Park | Renton | outdoor | 2 | unknown | Free/public park (reservations where noted) | 1201 Lake Washington Blvd N, Renton, WA |
| Highlands Park | Renton | outdoor | 2 | unknown | Free/public park (reservations where noted) | 800 Edmonds Ave NE, Renton, WA |
| Liberty Park | Renton | outdoor | unknown | True | Free/public park (reservations where noted) | 1101 Bronson Way N, Renton, WA |
| Columbia Athletic Clubs - Pine Lake | Sammamish | indoor | 4 | True | Private membership | 2930 228th Ave SE, Sammamish, WA 98075 |
| East Sammamish Park | Sammamish | outdoor | 2 | unknown | Free/public park (reservations where noted) | 21300 NE 16th St, Sammamish, WA |
| Ebright Creek Park | Sammamish | outdoor | 1 | unknown | Free/public park (reservations where noted) | 1317 212th Ave SE, Sammamish, WA |
| Northeast Sammamish Park | Sammamish | outdoor | 2 | unknown | Free/public park (reservations where noted) | 21210 NE 36th St, Sammamish, WA |
| Alki Playground | Seattle | outdoor | 2 | True | Free walk-on; $16/hr reservation | 5817 SW Lander St, Seattle, WA 98116 |
| Amy Yee Tennis Center | Seattle | both | 16 | partial | Paid indoor; free outdoor walk-on, $16/hr outdoor reservation | 2000 Martin Luther King Jr Way S, Seattle, WA 98144 |
| Beacon Hill Playground | Seattle | outdoor | 2 | False | Free walk-on; $16/hr reservation | 1902 13th Ave S, Seattle, WA 98144 |
| Bitter Lake Playfield | Seattle | outdoor | 4 | True | Free walk-on; $16/hr reservation | 13035 Linden Ave N, Seattle, WA 98133 |
| Bobby Morris at Cal Anderson Park | Seattle | outdoor | 1 | True | Free walk-on; $16/hr reservation | 1635 11th Ave, Seattle, WA 98122 |
| Brighton Playfield | Seattle | outdoor | 2 | False | Free walk-on; $16/hr reservation | 6000 39th Ave S, Seattle, WA 98118 |
| Bryant Neighborhood Playground | Seattle | outdoor | 2 | False | Free walk-on; $16/hr reservation | 4103 NE 65th St, Seattle, WA 98115 |
| Chief Sealth / Nino Cantu Southwest Athletic Complex | Seattle | outdoor | 6 | False | Free walk-on; $16/hr reservation | 2600 SW Thistle St, Seattle, WA 98126 |
| Cleveland Playfield | Seattle | outdoor | 3 | False | Free walk-on; $16/hr reservation | 5511 15th Ave S, Seattle, WA 98108 |
| David Rodgers Park | Seattle | outdoor | 3 | False | Free walk-on; $16/hr reservation | 2800 1st Ave W, Seattle, WA 98119 |
| Dearborn Park | Seattle | outdoor | 2 | False | Free walk-on; $16/hr reservation | 2919 S Brandon St, Seattle, WA 98108 |
| Delridge Playfield | Seattle | outdoor | 2 | False | Free walk-on; $16/hr reservation | 4458 Delridge Way SW, Seattle, WA 98106 |
| Discovery Park | Seattle | outdoor | 2 | False | Free walk-on; $16/hr reservation | 3801 Discovery Park Blvd, Seattle, WA 98199 |
| Froula Playground | Seattle | outdoor | 2 | False | Free walk-on; $16/hr reservation | 7200 12th Ave NE, Seattle, WA 98115 |
| Garfield Playfield | Seattle | outdoor | 2 | True | Free walk-on; $16/hr reservation | 537 25th Ave, Seattle, WA 98122 |
| Georgetown Playfield | Seattle | outdoor | 1 | False | Free walk-on; $16/hr reservation | 750 S Homer St, Seattle, WA 98108 |
| Gilman Playground | Seattle | outdoor | 2 | False | Free walk-on; $16/hr reservation | 923 NW 54th St, Seattle, WA 98107 |
| Green Lake Park East | Seattle | outdoor | 3 | False | Free walk-on; $16/hr reservation | 7201 E Green Lake Dr N, Seattle, WA 98115 |
| Green Lake Park West | Seattle | outdoor | 2 | False | Free walk-on; $16/hr reservation | W Green Lake Dr N, Seattle, WA 98103 |
| Hiawatha Playfield | Seattle | outdoor | 3 | True | Free walk-on; $16/hr reservation | 2700 California Ave SW, Seattle, WA 98116 |
| Highland Park Playground | Seattle | outdoor | 1 | False | Free walk-on; $16/hr reservation | 1100 SW Cloverdale St, Seattle, WA 98106 |
| Hutchinson Playground | Seattle | outdoor | 2 | False | Free walk-on; $16/hr reservation | 5801 S Pilgrim St, Seattle, WA 98118 |
| Ingraham High School | Seattle | outdoor | 6 | unknown | Free walk-on; $16/hr reservation | 1819 N 135th St, Seattle, WA 98133 |
| Jefferson Park | Seattle | outdoor | 4 | True | Free walk-on; $16/hr reservation | 3801 Beacon Ave S, Seattle, WA 98108 |
| Kinnear Park | Seattle | outdoor | 1 | False | Free walk-on; $16/hr reservation | 899 W Olympic Pl, Seattle, WA 98119 |
| Laurelhurst Playfield | Seattle | outdoor | 4 | True | Free walk-on; $16/hr reservation | 4544 NE 41st St, Seattle, WA 98105 |
| Leschi Park | Seattle | outdoor | 1 | False | Free walk-on; $16/hr reservation | 201 Lakeside Ave S, Seattle, WA 98144 |
| Lincoln Park | Seattle | outdoor | unknown | unknown | Free | 8011 Fauntleroy Way SW, Seattle, WA 98136 |
| Lowman Beach Park | Seattle | outdoor | 1 | False | Free walk-on; $16/hr reservation | 7017 Beach Dr SW, Seattle, WA 98136 |
| Madison Park | Seattle | outdoor | 2 | True | Free walk-on; $16/hr reservation | 4201 E Madison St, Seattle, WA 98112 |
| Madrona Playground | Seattle | outdoor | 2 | True | Free walk-on; $16/hr reservation | 3211 E Spring St, Seattle, WA 98122 |
| Magnolia Park | Seattle | outdoor | 2 | False | Free walk-on; $16/hr reservation | 3500 28th Ave W, Seattle, WA 98199 |
| Magnolia Playfield | Seattle | outdoor | 4 | False | Free walk-on; $16/hr reservation | 2518 34th Ave W, Seattle, WA 98199 |
| Meadowbrook Playfield | Seattle | outdoor | 6 | True | Free walk-on; $16/hr reservation | 10533 35th Ave NE, Seattle, WA 98125 |
| Miller Playfield | Seattle | outdoor | 2 | True | Free walk-on; $16/hr reservation | 330 19th Ave E, Seattle, WA 98112 |
| Montlake Playfield | Seattle | outdoor | 2 | False | Free walk-on; $16/hr reservation | 1618 E Calhoun St, Seattle, WA 98112 |
| Mount Baker Park | Seattle | outdoor | 2 | True | Free walk-on; $16/hr reservation | 2521 Lake Park Dr S, Seattle, WA 98144 |
| Nordstrom Tennis Center (UW) | Seattle | indoor | 6 | True | Restricted paid, UW affiliates | 3833 Walla Walla Rd NE, Seattle, WA 98105 |
| Observatory Courts | Seattle | outdoor | 2 | False | Free walk-on; $16/hr reservation | 1405 Warren Ave N, Seattle, WA 98109 |
| Rainier Beach Playfield | Seattle | outdoor | 4 | True | Free walk-on; $16/hr reservation | 4707 S Cloverdale St, Seattle, WA 98118 |
| Rainier Playfield | Seattle | outdoor | 4 | True | Free walk-on; $16/hr reservation | 3700 S Alaska St, Seattle, WA 98118 |
| Ravenna Park | Seattle | outdoor | 2 | False | Free walk-on; $16/hr reservation | 5520 Ravenna Ave NE, Seattle, WA 98105 |
| Ravenna-Eckstein Park | Seattle | outdoor | 1 | False | Free walk-on; $16/hr reservation | 6535 Ravenna Ave NE, Seattle, WA 98115 |
| Riverview Playfield | Seattle | outdoor | 2 | False | Free walk-on; $16/hr reservation | 7226 12th Ave SW, Seattle, WA 98106 |
| Rogers Playground | Seattle | outdoor | 2 | False | Free walk-on; $16/hr reservation | 2516 Eastlake Ave E, Seattle, WA 98102 |
| Sam Smith Park | Seattle | outdoor | 2 | False | Free walk-on; $16/hr reservation | 1400 Martin Luther King Jr Way S, Seattle, WA 98144 |
| Seattle Tennis Club | Seattle | both | 19 | True | Private club, members/reciprocal only | 922 McGilvra Blvd E, Seattle, WA 98112 |
| Seward Park | Seattle | outdoor | 2 | False | Free walk-on; $16/hr reservation | 5900 Lake Washington Blvd S, Seattle, WA 98118 |
| Solstice Park | Seattle | outdoor | 6 | True | Free walk-on; $16/hr reservation | 7400 Fauntleroy Way SW, Seattle, WA 98136 |
| Soundview Playfield | Seattle | outdoor | 2 | False | Free walk-on; $16/hr reservation | 1590 NW 90th St, Seattle, WA 98117 |
| South Park Playground | Seattle | outdoor | 1 | False | Free walk-on; $16/hr reservation | 8319 8th Ave S, Seattle, WA 98108 |
| Tennis Center Sand Point (TCSP / Bay Club) | Seattle | indoor | 10 | True | Membership required to reserve; guest fee with member | 7135 Sportsfield Dr NE, Seattle, WA 98115 |
| University Playground | Seattle | outdoor | 2 | False | Free walk-on; $16/hr reservation | 4745 9th Ave NE, Seattle, WA 98105 |
| Victory Heights Playground | Seattle | outdoor | 1 | False | Free walk-on; $16/hr reservation | 1737 NE 106th St, Seattle, WA 98125 |
| Volunteer Park | Seattle | outdoor | 4 | partial | Free walk-on; $16/hr reservation | 1247 15th Ave E, Seattle, WA 98112 |
| Wallingford Playfield | Seattle | outdoor | 2 | False | Free walk-on; $16/hr reservation | 4219 Wallingford Ave N, Seattle, WA 98103 |
| Walt Hundley Playfield | Seattle | outdoor | 2 | False | Free walk-on; $16/hr reservation | 6920 34th Ave SW, Seattle, WA 98126 |
| Warren G. Magnuson Park | Seattle | outdoor | 6 | False | Free | 7400 Sand Point Way NE, Seattle, WA 98115 |
| Woodland Park - Lower Woodland | Seattle | outdoor | 10 | True | Free walk-on; $16/hr reservation | 5500 W Green Lake Way N, Seattle, WA 98103 |
| Woodland Park - Upper Woodland | Seattle | outdoor | 4 | False | Free walk-on; $16/hr reservation | 1000 N 50th St, Seattle, WA 98103 |
| Richmond Beach Community Park | Shoreline | outdoor | unknown | unknown | Free/public park (reservations where noted) | 2201 NW 197th St, Shoreline, WA |
| Shoreline Park | Shoreline | outdoor | 2 | unknown | Free/public park (reservations where noted) | 19030 1st Ave NE, Shoreline, WA |
| Shoreview Park | Shoreline | outdoor | 4 | unknown | Free/public park (reservations where noted) | 700 NW Innis Arden Way, Shoreline, WA |
| Twin Ponds Park | Shoreline | outdoor | unknown | unknown | Free/public park (reservations where noted) | 15401 1st Ave NE, Shoreline, WA |
| Gorin Sports Tukwila | Tukwila | indoor | 5 | True | Paid public, no membership; AccuSportView, account balance/top-up | 5830 Segale Park Drive C, Tukwila, WA 98188 |
| Joseph Foster Memorial Park | Tukwila | outdoor | 1 | unknown | Free/public park (reservations where noted) | 13919 53rd Avenue S, Tukwila, WA |
| Tukwila Park | Tukwila | outdoor | unknown | unknown | Free/public park (reservations where noted) | 15460 65th Ave S, Tukwila, WA |
| Woodin Creek Park | Woodinville | outdoor | 1 | unknown | Free/public park (reservations where noted) | 13201 NE 171st St, Woodinville, WA |
| Woodinville Sports Club | Woodinville | both | 9 | True | Paid pass/membership, CourtReserve 7-day window | 15327 140th Pl NE, Woodinville, WA 98072 |

| E.J. Roberts Park | North Bend | outdoor | 2 | unknown | Free/public park (reservations where noted) | 500 Thrasher Ave NE, North Bend, WA 98045 |
| Carmichael Park | Snoqualmie | outdoor | 1 | unknown | Free/public park (reservations where noted) | 34700 SE Sorenson St, Snoqualmie, WA 98065 |
| Jeanne Hansen Community Park | Snoqualmie | outdoor | 1 | unknown | Free/public park (reservations where noted) | 34226 SE Jacobia St, Snoqualmie, WA 98065 |
| Mount Si High School | Snoqualmie | outdoor | 6 | True | School courts; restricted access reported (key card for local residents), public access/hours not confirmed | 8651 Meadowbrook Way SE, Snoqualmie, WA 98065 |
| Snoqualmie Community Park | Snoqualmie | outdoor | 3 | False | Free/public park (reservations where noted) | 35016 SE Ridge St, Snoqualmie, WA 98065 |

## Caveats
- Court counts/lighted for Seattle derived by aggregating official Seattle Parks reservable-court table; Magnuson/Ingraham/Sealth are walk-up/joint-use, secondary-verified.
- Eastside outdoor lighted/free status often not published by cities — marked `unknown`, not guessed. Most city park courts are free drop-in unless a reservation system is noted.
- Gorin Bellevue is indoor only (no outdoor courts; confirmed by local player Dec 29, 2026 — Gorin website copy mentioning outdoor courts there is incorrect): 4 full-size indoor courts BTA 1-4 verified live Dec 2026, plus smaller hitting courts excluded. Gorin Redmond has indoor + outdoor courts (9 full courts RTC 1-6,8,9,10; indoor/outdoor split not verified) and Tukwila 5 main full indoor courts, verified live Dec 2026, correcting aggregator counts.
- School courts (Bothell/Inglemoor/Mount Si HS) public access unverified; Mount Si HS courts are lighted (confirmed by local resident Dec 29, 2026).
- Snoqualmie/North Bend added Dec 29, 2026: Jeanne Hansen (1), Snoqualmie Community Park (3, same courts sometimes listed as Cascade View Elementary), Carmichael Park (1), Mount Si HS (6), E.J. Roberts Park North Bend (2 per city; OSM maps 3 incl. multi-use). Si View Park/Neighborhood Park courts are basketball/pickleball multi-use per City of North Bend 2026 Parks Element (tennis total = E.J. Roberts 2), so not listed as tennis.
- Hours are park/club hours where court-specific hours unpublished; verify before visiting, especially holidays/seasonal light shutoffs (Seattle turns most outdoor lights off in winter except year-round sites like Lower Woodland, Jefferson, Meadowbrook, Miller, Rainier, Solstice, Cal Anderson).



## Bothell-area audit additions (Dec 29, 2026)

Added Bothell/Kenmore/Brier/Mill Creek/Lynnwood/Mountlake Terrace/north Kirkland/Woodinville school, park, and club courts verified in web research; pickleball-only sites excluded (Brickyard Road, Conifer View, William Penn, Royal Oaks, Rhododendron, Gateway MS, Cottage Lake unverified). School public access/hours marked unverified where not confirmed; Evergreen Playfield renovation status flagged.

| Facility | City | Type | Courts | Lighted | Free/Paid | Address |
|---|---|---|---|---|---|---|
| North Creek High School | Bothell | outdoor | 6 | unknown | Free walk-on evenings/weekends when not reserved; paid NSD rental for reserved use | 3613 191st Place SE, Bothell, WA 98012 |
| Canyon Park Middle School | Bothell | outdoor | 4 | unknown | Free walk-on evenings/weekends when not reserved; paid NSD rental for reserved use | 23723 23rd Avenue SE, Bothell, WA 98021 |
| Skyview Middle School | Bothell | outdoor | 4 | unknown | Free walk-on evenings/weekends when not reserved; paid NSD rental for reserved use | 21404 35th Avenue SE, Bothell, WA 98021 |
| Northshore Middle School | Bothell | outdoor | 4 | unknown | Free walk-on evenings/weekends when not reserved; paid NSD rental for reserved use | 12101 NE 160th Street, Bothell, WA 98011 |
| Lynnwood High School | Bothell | outdoor | 5 | True | School courts; public access unverified | 18218 North Rd, Bothell, WA 98012 |
| UW Bothell / Cascadia College ARC Sports & Recreation Complex | Bothell | outdoor | 2 | True | Restricted: UW Bothell/Cascadia students free; staff/faculty via ARC membership | 18345 Campus Way NE, Bothell, WA 98011 |
| Kenmore Middle School | Kenmore | outdoor | 3 | unknown | Free walk-on evenings/weekends when not reserved; paid NSD rental for reserved use | 20323 66th Avenue NE, Kenmore, WA 98028 |
| Agua Club | Kenmore | outdoor | 2 | False | Private membership | 18282 58th Ave NE, Kenmore, WA 98028 |
| Brier Park | Brier | outdoor | 2 | False | Free/public park | 2435 228th St SW, Brier, WA 98036 |
| Bobcat Park | Brier | outdoor | 1 | unknown | Free/public park | 3140 236th St SW, Brier, WA 98036 |
| Heron Park | Mill Creek | outdoor | 1 | unknown | Free, first-come | 2701 155th St SE, Mill Creek, WA 98012 |
| Highlands Park | Mill Creek | outdoor | 1 | unknown | Free, first-come | 16123 Highlands Blvd SE, Mill Creek, WA 98012 |
| Mill Creek Tennis Club | Mill Creek | both | 6 | True | Paid members only; guest $28+tax with member | 15505 Country Club Dr, Mill Creek, WA 98012 |
| Henry M. Jackson High School | Mill Creek | outdoor | 8 | True | School courts; public access unverified | 1508 136th St SE, Mill Creek, WA 98012 |
| Heatherwood Middle School | Mill Creek | outdoor | 4 | False | School courts; public access unverified | 1419 Trillium Blvd SE, Mill Creek, WA 98012 |
| Lynndale Park | Lynnwood | outdoor | 4 | True | Free/public park | 18927 72nd Avenue West, Lynnwood, WA 98036 |
| South Lynnwood Park | Lynnwood | outdoor | 2 | unknown | Free/public park | 20915 61st Avenue West, Lynnwood, WA 98036 |
| Pioneer Park | Lynnwood | outdoor | 2 | unknown | Free/public park | 18400 36th Ave W, Lynnwood, WA 98037 |
| Meadowdale High School | Lynnwood | outdoor | 5 | unknown | School courts; public access unverified | 6002 168th St SW, Lynnwood, WA 98037 |
| Evergreen Playfield Complex | Mountlake Terrace | outdoor | 3 | True | Free/public park | 22205 56th Ave W, Mountlake Terrace, WA 98043 |
| Mountlake Terrace High School | Mountlake Terrace | outdoor | 5 | True | School courts; public access unverified | 21801 44th Ave W, Mountlake Terrace, WA 98043 |
| Juanita High School | Kirkland | outdoor | 6 | unknown | School courts; casual free reported, organized rental paid | 10601 NE 132nd St, Kirkland, WA 98034 |
| Finn Hill Middle School | Kirkland | outdoor | 4 | False | School courts; rental paid, casual fee unknown | 8040 NE 132nd St, Kirkland, WA 98034 |
| Kamiakin Middle School | Kirkland | outdoor | 4 | False | School courts; casual free reported, organized rental paid | 14111 132nd Ave NE, Kirkland, WA 98034 |
| Lake Washington High School | Kirkland | outdoor | 6 | False | School courts; casual free reported, organized rental paid | 12033 NE 80th St, Kirkland, WA 98033 |
| Woodinville High School | Woodinville | outdoor | 6 | True | Free walk-on evenings/weekends when not reserved; paid NSD rental for reserved use | 19819 136th Ave NE, Woodinville, WA 98072 |
| Leota Middle School | Woodinville | outdoor | 3 | False | Free walk-on evenings/weekends when not reserved; paid NSD rental for reserved use | 19301 168th Ave NE, Woodinville, WA 98072 |
| Timbercrest Middle School | Woodinville | outdoor | 4 | False | Free walk-on evenings/weekends when not reserved; paid NSD rental for reserved use | 19115 215th Way NE, Woodinville, WA 98077 |


## Dec 29, 2026 city-by-city sweep

Added 136 facilities (total 279). Searched every city/area on map individually; see facilities.json notes for access/count caveats. Excluded pickleball-only, duplicates, apartment/condo resident courts, and out-of-commission courts.
