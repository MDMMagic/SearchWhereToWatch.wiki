# Privacy and Security

Search Where to Watch has **no account, no analytics, no ads and no tracking**. There is no MDM Magic server: the app talks to TMDB directly.

## What the app stores

| What | Where |
|---|---|
| Your TMDB key | The device **keychain**, readable only by this app. It is not saved in UserDefaults, so it stays out of unencrypted backups |
| Your chosen country | The app's own settings on the device |

Nothing else is kept. Searches aren't saved.

## Who the app talks to

| Server | Why |
|---|---|
| `api.themoviedb.org` | Searches and where-to-watch lists. **Your key is only ever sent here** |
| `image.tmdb.org` | Posters and service logos |

TMDB's own [privacy policy](https://www.themoviedb.org/privacy-policy) covers what they do with requests.

All requests use HTTPS. **Open links for each service** opens a TMDB page in your browser, which then takes you to the service you choose.

## Removing your data

Open **Settings** and tap **Remove key**, or delete the app.

## Data source

Availability data provided by JustWatch, via TMDB. This product uses the TMDB API but is not endorsed or certified by TMDB.
