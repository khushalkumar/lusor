# Signed out cold start and intent state on Android

Use this on Android when Maps starts signed out, or when a place or
directions link was opened outside the app and you must prove which
screen is showing before you read anything from it. Checked on Google
Maps 11.71.0300, Android 14, emulator, no account signed in.

## Signed out is a working state

- The Explore screen shows a "Sign in" control beside "Voice search".
  Its presence does not mean the app is blocked. Do not tap it unless
  the task needs the person's account.
- "Re-center map to your location" can be present even when nobody is
  signed in. Its presence does not prove the phone location is known,
  and it is not a reason to grant location access.
- The screen title can read "Layers" while the visible content is the
  Explore feed. Judge the screen by its controls and content, not by
  the title alone.

## A full scrape scrolls the Explore feed

A scrape of the app package from a cold start scrolls the feed under
Explore, including "Updates" and photo cards for places near the map
centre. In the checked run it read 10 screens, did not reach the end,
and took about two minutes. That output is feed content, not evidence
about a place, a route, or the person's saved places.

- Do not use a full package scrape to verify a place sheet or a
  directions preview. It can spend its whole budget scrolling the
  feed and still return no place or route text.
- Do not report feed cards, such as nearby photo updates, as search
  results for the task.
- When a scrape reports that it did not reach the end, say the read
  was partial. Never present it as a complete list.

## Prove intent state before reading

A geo search intent or a directions link can be delivered to the
already running Maps instance instead of opening a fresh screen. The
intent being accepted does not prove the place or route is showing.

1. Open the intent or link.
2. Read the current screen state once, without scrolling, before any
   full scrape.
3. Check for the place name, or for the origin and destination, in
   that state read. If they are absent and Explore controls such as
   "Sign in" and "Voice search" are showing, the intent did not land
   on the screen you need. Say so, and open Maps first, wait for
   "Search here", then open the link again.
4. Only after the state read proves the right screen, read the place
   details or route times. Stop at the directions preview. Never tap
   Start unless the task asks for turn by turn navigation.

## Back can make the screen unreadable

After Back from a directions preview, a screen read can fail with a
UI tree error instead of returning the previous screen. Treat that as
an unreadable screen, not as proof that Maps closed or that the route
was cleared. Wait, read the state once more, and report only what the
new read actually shows.
