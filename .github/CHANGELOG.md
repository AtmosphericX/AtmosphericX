# Changelogs

## December 5th, 2026 - 8.0.0.9

**Fix**
- fix(spotternetwork): Fixed an issue where the SpotterNetwork feed was not being updated properly due to a caching issue. The feed will now update every 29 seconds as intended.
- fix(parser): Fixed an issue where the parser was not correctly handling certain edge cases in the NWS API feed, which could lead to duplicate or missing events. The parser has been updated to handle these cases more robustly.

------------------------------------------------------------------------------------------------------------------------

## November 9th, 2026 - 8.0.0.8

**Features**
- feat(sfx): SFX pack has been completely revamped for `8.1` including and not limited to multiple TTS voiceovers, new intro/outro sounds, sequencies, and more. You can see pack [here](https://scriptkitty.cafe/files/atmosx/sfx). Pack includes:
    - Fire Weather Warnings (Including PDS Tags)
    - Flash Flood (Emergency, Considerable, and Standard + Watches)
    - Marine & Costal (Huricane, Special Marine + Waterspout, Storm Surge, Tropical, Tsunami)
    - Servere Thunderstorm (EDS, Destructive, Considerable, Torprob, Standard)
    - Special Events (Fallback Audio)
    - Special Weather Statements (Convective + Non Convective Statements)
    - Storm Prediction Center (SPC DAY 1-3 Outlooks, Discussions, TOR/SVR Watches (PDS), WOPC Precip Discussions)
    - Tornado (Emergency, PDS, Confirmed, Radar Indicated)
    - Winter Weather (Lake Effect, Advisory, Blizzard + SIG, Ice Storm + SIG, Snow Squall + SIG)

**Fixes**
- fix(sound): Now has `await` for SFX playback (Optional)

**Documentation**
- docs(logo): Updated logo to reflect new branding and design for `8.1` release.

------------------------------------------------------------------------------------------------------------------------


## November 5th, 2026 - 8.0.0.7-a

**Documentation**
- docs(url): Change `/ftp` -> `/files`

------------------------------------------------------------------------------------------------------------------------


## October 28th, 2026 - 8.0.0.7

**Removed**
- Backend(pulsepoint): Removed ingestion for pulsepoint.
- Backend(tempest): Removed ingestion for tempestwx stations. (Fallback to METAR data)
- Configurations(placefiles): Removed support for pulsepoint
- Widgets(alerts): Removed `setPulsePoint` parameter and related functionality.

------------------------------------------------------------------------------------------------------------------------

## September 19th, 2026 - 8.0.0.65

**Adding**
- Widgets(paramters): New `setBorderByTheme` parameter for widgets

**Fixes**
- Widgets(strings): `getNearbyEvents` now correctly picks up the closest event.
- Backend(events): `ignored` events are no longer filtered out completely from the cache.

------------------------------------------------------------------------------------------------------------------------


## July 27th, 2026 - 8.0.0.64

[DEVELOPER NOTE]: All dashboard features will be revised for `v8.1.0`. As of right now, I have added the bare minimum. So expect bugs with the dashboard.

**Added**:
dashboard(events): Poorly implemented event page.
dashboard(lsrs): Poorly implemented local storm reports page.
dashboard(discussions): Poorly implemented discussions page.
dashboard(cimss): Poorly implemented CIMSS ProbSevere page.

**To Do**
- ~~frontend(dashboard): Ability to dynamically create data and stat cards through JS~~
- backend(spotter-network): Ability to POST `location` and `reports` through AtmosphericX.
- backend(rewrite): v8.1.0 

------------------------------------------------------------------------------------------------------------------------

## July 4th, 2026 - 8.0.0.63

**Documentation**
- docs(Github): Updated paths for changelogs, security, and contributing to reflect new repository structure. This will now be held in the `.github` folder for better organization and accessibility.

**Updating**
- backend(cameras): Removed WeatherFront streaming support due to backend changes. Workaround available through `streaming.scriptkitty.cafe` for those who wish to see feeds properly.


**To Do**
- frontend(dashboard): Ability to dynamically create data and stat cards through JS
- ~~backend(cameras): Add support for getting camera feeds from `scriptkitty.cafe` instead of `RO`~~
- ~~backend(tempest): Add the ability to monitor multiple tempest stations at once.~~
- ~~backend(global): Refactor backend into modules that can be imported into other modules. (Maintainability)~~
- ~~backend(streaming): Implement `WeatherFront` streaming urls through `scriptkitty.cafe`~~
- backend(spotter-network): Ability to POST `location` and `reports` through AtmosphericX.

------------------------------------------------------------------------------------------------------------------------


## May 20th, 2026 - 8.0.0.6 (.1, .2)

**Features**
- backend(discord-rpc): Ability to connect to Discord's rich pressence through the publicly available bot id.
- backend(packages): Added `discord-rpc` npm package.
- frontend(dashboard): Added an additional toggle under `toggles` for notifications.
- configuration(events): Added `Considerable Flash Flood Warning` to themes.

**Updating**
- backend(cameras): Updated camera feed integration to use `scriptkitty.cafe` instead of `SDS`
- ~~backend(outages): Updated outages integration to use `scriptkitty.cafe` instead of `SDS`~~
- frontend(notifications): Better stylying and removed sidebar.
- config(events): Fix order for dashboard priority
- frontend(dashboard): Fixed distance retrieval for event popups.
- frontend(dashboard): Improve `feature not available` text string for clarity.

**Fixes**
- atmosx(parser): Fixed an issue where events were not being expired.
- atmosx(webhooks): Fixed tags from showing a blank string instead of `--` if no value is assigned.
- buildtools(autobuild): Improved automated build processes.
- buildtools(dist): Remove dist upon upgrading

**Documentation**
- docs(location-tracking-nodes): Improve tracking node documentation
- docs(introduction): Fix version number

**To Do**
- frontend(dashboard): Ability to dynamically create data and stat cards through JS
- ~~backend(cameras): Add support for getting camera feeds from `scriptkitty.cafe` instead of `RO`~~
- backend(tempest): Add the ability to monitor multiple tempest stations at once.
- backend(global): Refactor backend into modules that can be imported into other modules. (Maintainability)
- backend(streaming): Implement `WeatherFront` streaming urls through `scriptkitty.cafe`
- backend(spotter-network): Ability to POST `location` and `reports` through AtmosphericX.

------------------------------------------------------------------------------------------------------------------------

## May 10th, 2026 - 8.0.0.5

**Updating**
- backend(parsing): Replaced deprecated parsing methods with updated PlacefileManager methods in CIMSS and GibsonX report parsing.
- backend(sonde): Removed unused sonde-rise26 parsing module.
- backend(imports): Enhanced mesoscale event parsing with new TextParser and PlacefileManager imports.
- backend(rtirl): Ability to have more than `one` RTIRL subscription through firebase.
- package(express-rate-limit): Update express-rate-limit dependency to version 8.5.1 (Vuln)
- package(axios): Remove and use `fetch` on all packages relating to @atmosx
- tracking(node): Added city property to tracking nodes

**Refactoring**
- backend(global): Refactored `imports` for packages.
- backend(imports): Removed unused `packages` and `imports`


**To Do**
- ~~frontend(dashboard): Work on other dashboard sections and use a similar design style for all.~~
- ~~frontend(dashboard): Improve script performance and maintainability.~~
- ~~packages(axios): Remove `axios` dependency and replace with `fetch`~~ with the ability to use `proxies` configured within `core.jsonc`

------------------------------------------------------------------------------------------------------------------------

## May 6th, 2026 - 8.0.0.4

**Features**
- frontend(dashboard): Dashboard redirect now actually goes to a proper dashboard landing page. (In Developement)
- frontend(dashboard): Handles the primary dashboard user experince design.
- widgets(cards): Added `nosleep.js` (local) to prevent iOS and other mobile devices from sleeping.
- frontend(dashboard): Ability to dynamically create notification pop ups.
- frontend(dashboard): `dashboard.username` and other important settings are now dynamically created upon loading the dashboard.
- frontend(dashboard): Enhance dashboard event handling and UI updates with new features and styles

**Updating**
- dict(strings): Changed dashboard direction for both dev and home routes.
- frontend(login): Upon a successful login, the `dashboard.username` storage key is set to the username used.
- frontend(dashboard): Updated dashboard navigation logic.
- frontend(styles): `app.css` now includes additional `span` and `row` values
- frontend(utils): `getEventColor` now includes the event name in the table.
- widgets(cards): Added setPolywarnTTS parameter values to announce polywarn updates.
- backend(login): Added result username and role to the login response.
- backend(login): Changed `guest` -> `Guest`
- frontend(dashboard): If no name is found within `dashboard.username` default to Guest
- frontend(css): Updated CSS styles for better visual consistency (No more roundness)

**Fixes**
- issue(74): Fixed `project/src/@dictionaries/@configurations/streamer-bot.ts` (See: https://github.com/AtmosphericX/AtmosphericX/issues/74)

**To Do**
- frontend(dashboard): Work on other dashboard sections and use a similar design style for all.
- frontend(dashboard): Improve script performance and maintainability.
- frontend(dashboard): Ability to dynamically create data and stat cards through JS
- backend(cameras): Add support for getting camera feeds from `scriptkitty.cafe` instead of `RO`
- backend(tempest): Add the ability to monitor multiple tempest stations at once.

------------------------------------------------------------------------------------------------------------------------

## Apr 20th, 2026 - 8.0.0.3

**Features**
- widget(strings): Added `getCIMSS` string widget type to get values from the CIMSS data. This allows users to get highest value from the CIMSS ProbSevere data within a specified radius of a tracking node. The widget can be customized with the `setParameter` parameter to specify which CIMSS parameter to obtain (e.g. tornado, hail, wind, etc.) and the `setRadius` parameter to specify the radius for searching nearby cells.
- frontend(subscriptions.js): Added `CIMSS` subscription topic for real-time updates related to CIMSS data.
- vscode(settings): Force TS version to the node_modules version instead of using default VSCode version.
- backend(websockets): Added hash checks to make sure we aren't sending duplicated data to the clients to reduce unnecessary traffic.
- dashboard(dev): Added `createPrompt`
- dashboard(dev): Added `home`
- dashboard(dev): Status code `200` checks for page switching (`/dashboard`)

**Updating**
- frontend(utils.js): Fix and replace `&gt` for animation rendering. 
- widgets(global): Remove `:root` from all widgets as it wasn't needed.
- widgets(global): Added `subscriptions.js` static script to easily get subscription value types.
- widgets(watchdog): Instead of specifying a list for `setWatchdogList` do comma seperated.
- pages(global): Update metadata and formatting for PWA and settings.
- tracking(data): Seperate county, state, and address (road) in the location tracking field.
- widgets(cards): Switching to gps route now requires a `double click`.
- event-product-parser(shapefiles): Updated to 2026 shapefiles for missing UGC queries.
- dashboard(dev): Using `boilerplate` html feature.
- dashboard(css): Modified `css` file for prompts and cards.

**Refactoring**
- widgets(global): Redo all widget code (html only).
- placefiles(tracking): Refactor TrackingType properties to replace location with county and state in description formatting

**Fixes**
- configuration(sources): Fix trailing commas (Optional config update)
- frontend(events.js): Improve audio context for iOS devices (Semifix)
- api(create_event): Added the ability to remove manual events
- frontend(themes): Fixed theme not using manual events.
- frontend(events.js): Fixed event queue process for manual events
- event-product-parser(events): Fixed `Special Marine Warnings` showing Tornadic when it's not `tornadic`
- widgets(cards): Fixed invalid spotter data from erroring out the widget. 

**Current Bugs**
- frontend(audio-context): iOS likes to suspend all context and hault all operations when not focused.
- ~~widget(parameters): setValuePath likes to spit out `null` when the value doesn't exist.~~ [Fixed]

------------------------------------------------------------------------------------------------------------------------


## Apr 4th, 2026 - 8.0.0.2

**Updating**
- widgets-strings: getNearbyEvents now uses the `getEventPriority` utility function to determine event priority by index (order) in the theme configuration array. This allows for more flexible and dynamic event prioritization based on the configuration rather than relying on hardcoded logic.
- widgets-strings: getNearbyEvents now has "Entered" if within the event polygon instead of showing 0.0 distance.
- middleware: Add `/docs` to routing list

**Documentation**
- index: Replace `kiyowx` with `atmosx_wx`


------------------------------------------------------------------------------------------------------------------------

## Mar 28, 2026 - 8.0.0.1 (release)

** ALPHA RELEASED **

**Updating**
- express-rate-limit: Update to `8.2.2` due to security vulnerabilities in previous versions
- axios: Update to `1.13.5` due to security vulnerabilities in previous versions
- configurations: Hash update
- configurations: Change `beta` -> `main` branch for stable release
- Set packages.json for `atmosx` packages to be first published under the `@atmosx` org for better organization and future scalability.

**Fixes**
- cards: Fix card sorting by issued data (Latest first)

**Documentation**
- README: Updated README with new features and information about the project
- README: Switch Nodei badges and docs sidebar entries to new scoped/wrapper
- CONTRIBUTING: Updated contributing guide with new information about the project and how to contribute
- CODE_OF_CONDUCT: Updated code of conduct with new information about the project and how to contribute
- SECURITY: Updated security policy with new information about the project and how to report security vulnerabilities
- HOME: Set npm link to @atmosx org.

------------------------------------------------------------------------------------------------------------------------

## Mar 27, 2026 - 8.0.0.035 (beta-testing)

**Features**
- node-tracking Ability to disable/enable mesonet information gathering from node-tracking
- cimss: Added threshold settings for CIMSS data
- widgets-global: setTextTimeRelative to use a more human readable format for times (e.g. "5 minutes ago" instead of "2026-01-01 12:00:00")
- getTimeRelative: Added `getTimeRelative` function to calculate relative time differences in a human-readable format for both backend and frontend use

**Updating**
- node-tracking: `pin_by_name` is no longer case sensitive
- node-tracking: Lon/Lat checks are now implemented to prevent tracking spam for stationary nodes
- atmosx-nwws-parser: Parser now fully works in UTC rather than local time
- atmsx.tempest: Removed "OBS" text from the reporting line.
- misc.streaming: Hardcoded the streamer.bot to use `youtube`
- changelogs: Changelogs are now located in `CHANGELOGS.md` for better visibility and accessibility rather than being burried in the storage store.

**Documentation**
- generic: Improved documentation
- css: arranged and colored documentation elements

**Refactoring**
node-tracking: refactored node tracking for better maintainability by adding a string reference `tracking_node_message` 
parsing-utils: Refactored all parsing file names to be more consistent and easier to understand
structure.parse: Refactored `structure.parse` to be more maintainable and easier to understand with a defined `cache_keys` list
generic: Improved type safety in the backend and type issues.

**Bug Fixes**
fix: Mobile device detection using useragent strings instead of device window size for better accuracy

**Testing / Future**
- atmosx-tempest-station: Refactor and redo codebase for maintainability
- atmosx-placefile-parser: Refactor and redo codebase for maintainability


------------------------------------------------------------------------------------------------------------------------


## Mar 13, 2026 - 8.0.0.034 (dashboard-creation-build)

**Features**
- nwws-parser: Tornadic Special Marine Warning
- configurations: Added SPC / Discussions configurable options.
- dashboard: Landing page state handling
- dashboard: Browser history push support for dashboard navigation
- dashboard: Socket onUpdate handler for real-time updates
- dashboard: Helper methods for Dashboard state management
- dev: Include dashboard.js on development page

**Updating**
- nwws-parser: Updated NWWS Parser to `v1.0.3178@beta` (PLEASE DELETE YOUR SHAPEFILES DB TO USE NEW DATABASE STRUCTURE)
- dashboard: Improve dashboard behavior and responsiveness
- css: Improve scrolling behavior and mobile responsiveness
- css: Mobile grid adjustments (single-column spans for widgets)
- css: Header sizing improvements on smaller displays
- scripts: Defer script loading across multiple pages for improved performance

**Removing / Deprecated**
- nwws-parser: Disk cache for NWWS Parsing
- widgets: Unused Wise instantiation from widget examples


------------------------------------------------------------------------------------------------------------------------

## Mar 11, 2026 - 8.0.0.033 (beta-pre-dashboard-testing)

**Features**
- frontend: implement `getEventMetadata` function to centralize event metadata retrieval

**Fixes**
- calculations: distance is now `float(2)`
- configurations: tornado watch (`events.jsonc`) entry
- backend: update property access to use optional chaining for better safety across various modules
- frontend: update filtering logic to handle undefined properties gracefully
- frontend: improve event handling in PulsePoint updates to prevent errors
- parameters: simplify get function logic for parameter retrieval
- middleware: refactor configuration access for web hosting settings

**Refactoring**
- structure: remove client data as that can be grabbed directly from the config endpoint
- utils: rename `isMobileDevice` to `getMobileDevice` for clarity and consistency
- widgets: enhance `applyElementSettings` and `applyGlobalSettings` with error handling
- events: improve null checks and use optional chaining for safer property access

------------------------------------------------------------------------------------------------------------------------

## Mar 9, 2026 - 8.0.0.031/8.0.0.032 (beta-pre-dashboard-testing)

**Features**
- themes: `themes` folder for public themes
- parser: implement `getPolygonMetadata` method to retrieve polygon metadata and enhance event processing
- parser/locations: implement location-based filtering
- parser/expires: implement expiration logic for parsed events
- dashboard: add development route and new dashboard styles

**Updating**
- widget-fetch: replace `widgetFetch.js` filename to `parameters.js`
- parameters: `setValuePath` replaces `setRoute` for clarity
- parsing/probability: update parsing logic to GeoJSON
- atmosx-nwws-parser: v1.0.3176 - set `null` instead of `N/A`  

**Fixes**
- utils: update content handling to use `innerHTML` for dynamic updates
- parsing: update properties to use `null` instead of `'N/A'` for better data consistency
- tracking: add `source` parameter to `setCurrentCoordinates` for better context in logs
- manifest: remove `start_url` from manifest for improved PWA compliance
- widgets: add `cards-test.html` for widget display and functionality
- parsing: update parse function signatures to use `Record` types for better type safety

**Removing / Deprecated**
- global.css: display flex for widget-container
- notifications.css: remove display remaining bar

**Refactoring**
- index: remove promise from `index.ts` as it was not needed
- parameters: refactor code structure for improved readability and maintainability
- general: remove `handlers.js` and integrate event handling into `events.js`

------------------------------------------------------------------------------------------------------------------------

## Mar 6, 2026 - 8.0.0.030 (beta-pre-dashboard-testing)

**Features**
- parser: implement `getPolygonMetadata` method to retrieve polygon metadata and enhance event processing
- parser/locations: implement location-based filtering
- parser/expires: implement expiration logic for parsed events

**Updating**
- widget-fetch: replace `widgetFetch.js` filename to `parameters.js`

**Removing / Deprecated**
- global.css: display flex for widget-container

**Refactoring**
- index: remove promise from `index.ts` as it was not needed

## Past Updates
Past updates can be found in the `/storage/store/changelog` file, which is updated with every repository update. You can see these updates by going to the "Code" tab, then navigating to `storage/store/changelog`. This file is updated with every repository update and contains a detailed changelog of all past updates.