LUMIÈRE

=======



A dark-mode movie showtime & live seat-availability aggregator with a Stremio/Plex-inspired UI.

Zero API keys required — compare local cinemas, ticket prices, best center seats, IMDb ratings, trailers, and Google reviews in one place.



--------------------------------------------------------------------------------



FEATURES

--------

* 100% Keyless Metadata: Works out of the box with zero TMDB, OMDb, or Google Places API keys. Automatically fetches high-res posters, widescreen backdrops, cast, synopses, IMDb ratings, and YouTube trailers.

* Live Showtimes, Pricing & Seat Availability: Compare showtimes, screen formats (2D, 3D, IMAX, Atmos), ticket tiers, and real-time seat counts across cinemas without hopping between websites.

* "Best Seats Together" Finder: Pick your group size (1–6) and instantly highlight showtimes that still have consecutive center seats available.

* One-Click Deep Link to Book: Jump straight to the exact showtime's seat-selection page on the cinema's official website.

* Google Cinema Reviews: View star ratings, review counts, addresses, and direct Google Maps links for every cinema.

* WhatsApp-Ready "Copy Plan": Copy a clean, formatted summary (Movie • Cinema • Date & Time • Price • Seats Left + Maps Link) in one click.

* Global & Modular: Auto-detects your city (with a manual city switcher) and uses a config-driven Vista Cinema engine so new cities and chains can be added without rewriting scraper logic.

* Cinematic Dark UI: Built on true obsidian dark mode (#09090B), hairline borders, ambient hero glow, Cmd+K / Ctrl+K instant search, skeleton-to-content handoff animations, and a full Settings panel (including Reduced Motion and Hide Sold-Out toggles).



--------------------------------------------------------------------------------



SUPPORTED CINEMAS

-----------------

Flagship Region — Lahore, Pakistan (Full Live Seat Maps & Pricing):

* CineStar (Xinhua Mall, Township, DHA Raya)

* CUE Cinemas (Gulberg)

* Universal Cinemas (Emporium Mall)

* Cinepax (Packages Mall, Amanah Mall, Lake City)

* Super Cinema (Vogue Tower, Royal Palm)

* Raiha CineGold Plex & The Arena



Worldwide:

* Config-Driven Vista Engine: Any cinema chain globally running on the Vista Web platform (/browsing/) can be added via a simple config file.

* Universal Fallback: Cities without a custom seat-map adapter yet still display "Now Showing" movies, ratings, trailers, and local cinema lookup.



--------------------------------------------------------------------------------



QUICK START

-----------

1. Clone the repository:

   git clone https://github.com/<your-username>/lumiere.git

   cd lumiere



2. Install & Run:

   npm install

   npm run dev



   (If running a separate Python backend, start it first:)

   cd backend

   pip install -r requirements.txt

   uvicorn main:app --reload



3. Build for Production:

   npm run build



Note: No .env API keys are required to run Lumière. Check .env.example only if you want to customize ports, cache TTLs, or CORS origins.



--------------------------------------------------------------------------------



ADDING YOUR CITY / CINEMA ADAPTER

---------------------------------

Lumière uses a modular adapter architecture so anyone can add their local cinemas:



1. Check if your local cinema uses the Vista Web platform (URLs containing /Browsing/ or /Ticketing/visSelectTickets.aspx).

2. If yes, add a new entry to the cinema config registry with the cinema name, city, and base URL — the shared Vista adapter handles the rest.

3. For custom booking portals, implement the base adapter interface (getMovies, getShowtimes, getSeatAvailability) and register it under your city.



See CONTRIBUTING.md for the full adapter guide.



--------------------------------------------------------------------------------



SECURITY & PRIVACY

------------------

* Zero API Keys Stored: No user keys or third-party tokens required.

* Strict Domain Allowlist: Backend fetchers only communicate with explicitly allowlisted cinema and public metadata domains.

* Local-First Preferences: Watchlists, city selection, and settings are stored locally in your browser/app with zero tracking.



--------------------------------------------------------------------------------



ROADMAP

-------

[x] Core PC App (Windows / Web)

[x] Keyless IMDb + Cinemeta metadata & trailer pipeline

[x] Lahore flagship cinema adapters + live seat availability

[x] Universal city switcher + config-driven Vista engine

[x] Settings panel, Google cinema reviews & micro-interactions

[ ] Android APK release

[ ] Additional global city configs (Karachi, Islamabad, UK, US, UAE)

[ ] Optional booking-open push notifications



--------------------------------------------------------------------------------



LICENSE

-------

Distributed under the MIT License. See LICENSE for more information.
