# Book Store

Smart watch book browser on top of the Google Books API. After an animated splash, a home menu opens a book of the day, a book list, search, favorites, viewing history and reading stats; the detail page shows cover, authors, publisher and description and lets the user mark a reading status and add a favorite. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `Navigation` with a route map |
| SDK | HarmonyOS 5.1.0(18) compatible, 6.0.0(20) target (`build-profile.json5`) |
| Kits | Remote Communication Kit (`rcp`), ArkUI, Ability Kit, Core File Kit (backup extension), Performance Analysis Kit |
| Permissions | `ohos.permission.INTERNET` |
| Third-party packages | None |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Splash animation; owns the `NavPathStack` (`@Provide('mainStack')`) and pushes `HomePage` after 3 s |
| `entry/src/main/ets/pages/HomePage.ets` | Menu: Book of the day, Books, Search, Favorites, History, Stats |
| `entry/src/main/ets/pages/BooksPage.ets`, `BookDetailPage.ets` | Book list and detail with reading status and favorite toggle |
| `entry/src/main/ets/pages/BookOfDayPage.ets` | One book picked by date hash (`HomeViewModel`) |
| `entry/src/main/ets/pages/SearchPage.ets` | `TextInput` query against `volumes?q=` |
| `entry/src/main/ets/pages/FavoritesPage.ets`, `BookHistoryPage.ets`, `StatsPage.ets` | Saved books, recently opened books, counts per reading status |
| `entry/src/main/ets/model/BookService.ets` | Fetch and search, maps `RSPModel`/`volModel` to `BookModel`, falls back to the cached list, user-facing error texts for HTTP 400/403/429 |
| `entry/src/main/ets/model/*Service.ets` | Singletons for cache, favorites, history, reading status (`None`, `To Read`, `Reading`, `Read`) and stats |
| `entry/src/main/ets/utils/RCP.ets` | `rcp.createSession` GET helper, throws on non-2xx |
| `entry/src/main/ets/utils/Constants.ets` | Builds base URL, list URL and API key from string resources |
| `entry/src/main/resources/base/profile/route_map.json` | `Navigation` routes for the eight pages |

## Before it runs

- Google Books API key: set `api_key` in `entry/src/main/resources/base/element/string.json` (empty in the repo). Never commit a real key.
- The URL is assembled from the string resources `name` (`googleapis`), `baseurl` and `url` as `https://www.<name><path>&key=<api_key>`; the list query and requested `fields` live in `url`.
- The watch needs internet access.

## Storage

- Only favorites survive a restart (`PersistentStorage.persistProp('favorites')`). The book cache, history and reading statuses are JSON strings in `AppStorage` and are lost when the app process ends.
- Book of the day uses `yyyymmdd % books.length`, so it changes daily but depends on the list the API returned.

## Build and run

1. Open the repository root in DevEco Studio 6.0 or later (target SDK 6.0.0(20)); the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch or the emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- Keep API keys out of git; the `api_key` resource stays empty in commits.
- The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
