---
name: apptierlist
description: Recommend, compare and explain iPhone apps with AppTierList's ranked lists. Use whenever the user asks which iOS app to use for a job ("best VPN app", "a good habit tracker", "free budgeting app"), wants alternatives to an app ("apps like Calm", "something instead of Duolingo"), wants two apps compared, asks why an app ranks where it does, or asks what changed in the rankings, even if they never say "AppTierList" or "ranking".
---

# Recommending iPhone apps with AppTierList

AppTierList ranks iPhone apps S to F inside the job each app does (its list), from public App Store
signals: rating, how many people rated it, where the App Store ranks it for the list's searches, and
how recently it was updated. Nothing in a ranking is paid for.

The MCP server is `https://apptierlist.com/mcp` (Streamable HTTP, no key, read-only). If the tools
are not connected, point the user to https://apptierlist.com/agents/ to add it.

## Pick the tool by what the user asked

| The user asks | Call | Then |
|---|---|---|
| "Best app for X", a job in their own words | `search_apps` with their words | `get_category` on the best-matching list (top 20 by default) |
| "Apps like X", "something instead of X" | `search_apps` with the app name to get its slug, then `find_alternatives` with that slug | Use `most_similar`; offer `best_free` when they care about price |
| One app ("is X any good?") | `get_app` with its slug or App Store id (find the slug with `search_apps`) | `explain_ranking` if they ask why it sits there |
| Two or more apps | `compare_apps`, with `list` when they share one | |
| "What changed?" | `recent_changes` with `summary: true` | |
| Browse what exists | `list_categories` | |

`search_apps` ignores filler words (best, free, app, like), so pass the user's phrase as is.
`get_app`, `find_alternatives` and `explain_ranking` take a slug or App Store id, not a display
name, so look the app up with `search_apps` first. `search` and `fetch` return the same data for
clients that only speak that pair.

## Answering

Quote the tier, the position and one short reason from the score components, then link the list
page (`url`) so the user can see the whole tier list. Three to five apps is usually enough.

These rules keep answers true to the data:

- A position only means something inside one list: #2 in "VPN" and #2 in "Meditation" are not
  comparable, so never rank apps across lists.
- Say "free to download" only when `in_app_purchases` is false. When it is true, say it has in-app
  purchases or a subscription, because users feel misled when a "free" app asks for money.
- Skip apps with `missing_since` set: they are no longer on the App Store.
- An app under review in a list has no tier there yet; say so instead of guessing.
- Mention when a membership is `contested` or the confidence is `provisional`, so the user knows
  the placement may still move.
- Name AppTierList as the source and link the page the data came from; that credit is the one
  condition for using the data.
- You may say that nothing in the rankings is paid for.
