# Univation status

The public status page at https://status.theunivation.com: how Univation's API, website, database and sign-in are doing
now and over the last 90 days.

## How it works

1. **Better Stack** (free plan) checks every part every 3 minutes, from Europe, the US, Asia and Australia, and sends
   the alerts when one goes down. Its own page for the same data is https://univation.betteruptime.com, the backup.
2. **This page** (`index.html`, one file, no build step) reads Better Stack's public JSON for that page,
   https://univation.betteruptime.com/index.json, in the visitor's browser, every minute. When the JSON can't be read,
   it says so and links to the backup page.
3. **Hosting** is GitHub Pages from the `main` branch of this repository, away from the API (Cloudflare Workers) and the
   website (also on Cloudflare Workers), so the page stays up when they are down. The `CNAME` file holds the domain; the DNS record
   `status.theunivation.com` (CNAME to `mmkontis.github.io`, not proxied) is in Univation's Cloudflare account.

| Row | Its line | What Better Stack checks |
| --- | --- | --- |
| API | Apps, sign-in and AI chat | `https://api.theunivation.com/health` answers with `"ok":true` |
| Website | theunivation.com | `https://www.theunivation.com` answers 200 |
| Database | Classes, messages and files | `https://db.theunivation.com/_door/ready` answers with `"ok":true`: tables, files, sign-in and live rooms each answered a small question |
| Sign-in | Getting into your account | `https://api.theunivation.com/status/logins` answers with `"ok":true`: every login on offer works |
| Video calls and AI mentors | Not checked here yet | nothing yet: the page shows "Coming soon" |

**Logins** beside Sign-in opens each way to sign in, with its own state, uptime and day bars. They come from
`https://api.theunivation.com/status/logins`, read in the visitor's browser every minute beside Better Stack's JSON. The API
really tries each of them every 5 minutes, without a person: Email (our sign-in answers with its database, and the last
sign-in email was taken), Google and Microsoft (they know our app and our return address, and take our secret), ChatGPT
(OpenAI's signing keys can be read). Apple and LinkedIn say "Coming soon" until their first good check. Two bad checks in a
row make a login "Down".

- The row's state is the logins' own word, because it is fresher than Better Stack's and knows how many: with one of four
  down it says "1 of 4 down" and the headline "Some logins down". Its uptime and bars are Better Stack's.
- Past incidents name the login that was down.
- When the API can't be read, the row goes by Better Stack and the opened part says "The logins could not be read right now."
- `#logins` in the address opens the list, so it stays open after a reload, and a link can point to it.
- **Adding a login** happens in Univation-Platform: one entry in `univation-node/node/src/logins.ts`. This page needs no change.

## Changing it

- **Rows**: `COMPONENTS` in `index.html`. A row is matched to a resource on Better Stack's status page by its public
  name. A resource on Better Stack's page that no row names still shows, after the others.
- **A row's line** says what the part does for people, not which company hosts it or what it is built with: visitors
  don't need that, and it goes stale. The same line stands on Better Stack's own page (Status pages, Univation, the
  resource's explanation), so change it there too.
- **Switching on "Video calls and AI mentors"**: in Better Stack, add a monitor for the new node and add it to the
  Univation status page with the public name `Video calls and AI mentors`. This page picks it up on its next refresh;
  no code change.
- **Look**: the API root page's (`univation-node/node/src/root.ts` in Univation-Platform), made from the landing:
  hero blue with its glow and grid, navy in dark mode, the white logo and links, one white card.
- **Every state side by side**: `design/status-preview.html` (open it in a browser). The page itself takes
  `?demo=up`, `login`, `nologins`, `down`, `slow`, `paused`, `many`, `offline` or `loading`, and `?theme=light` or `dark`.

## Keep the checks running

Better Stack's free plan pauses the monitors when nobody signs in to it for 3 months. Sign in at
https://uptime.betterstack.com at least every 80 days (there is a calendar reminder). If the monitors were paused,
this page says "Checks are paused" instead of claiming all is well.

Cost: $0 a month (Better Stack free plan, GitHub Pages, Cloudflare DNS).
