---
description: "Check that AdCopilot's Microsoft connector, which this plugin brings, is signed in, say what works today for Microsoft Ads (Bing Ads), which of Microsoft Advertising, Microsoft Clarity and Bing Webmaster Tools the Microsoft connector offers and has connected, and, if you also use the plugin's Google connector, which Google products are connected."
---

Check that this plugin's Microsoft connector, `ms` (AdCopilot's own, made and run by Atromx Intelligence, not by Microsoft),
is signed in, say plainly
what this plugin does for Microsoft Ads (Bing Ads) today and what it does not,
say which of Microsoft Advertising, Microsoft Clarity and Bing Webmaster Tools
the Microsoft connector offers this workspace and has connected, and, when the
`adcopilot` connector is signed in, say which Google products are connected.

Open your first answer with this, in these words, once:

> Today AdCopilot reads the Microsoft Advertising accounts you connect (results, campaigns, search terms, tracking, Microsoft's recommendations, keyword ideas, auction insights, and checks for wasted spend, budget pacing and quality scores) and makes changes there: pausing and resuming, budgets, bids and targeting, negative keywords, sitelinks and callouts, conversion goals, a Google Ads import, and new campaigns, ad groups and ads. It also checks your UET tag in Google Tag Manager and stages tags for you to publish, reports Bing traffic in Google Analytics (GA4), finds UTM and auto-tagging gaps, plans a start from your Google Ads account, drafts ad copy and does the budget pacing math. AdCopilot proposes each change first. For a hard stop, set Claude's write tools to Needs approval. New campaigns, ad groups, ads and goals, and an import's new campaigns, are created paused, for you to switch on in Microsoft Advertising, and it deletes no campaign, ad group, ad or keyword.

There are two sign-ins, in this order:

1. **AdCopilot, in this AI client.** First `ms`, AdCopilot's Microsoft
   connector, made and run by Atromx Intelligence, not by Microsoft. The plugin also brings `adcopilot`, for Google Tag Manager,
   Google Analytics 4 and Google Ads: it is needed only if the customer also
   wants the UET tag check, Bing traffic in Analytics or the import plan from
   Google Ads. Each is signed in once, with the same AdCopilot account.
2. **Microsoft, inside AdCopilot.** The Microsoft Advertising login is
   connected in AdCopilot from the connect link the Microsoft connector gives,
   on Microsoft's own sign-in page; so is the Bing Webmaster Tools login, where
   the connector offers it. A Microsoft Clarity project is added in AdCopilot,
   from its own connect link, with the API token a project admin generates in
   Clarity. Nobody types a Microsoft or Bing password, or a Clarity token, into
   this chat.

Call `msads_get_context` with `source: "claude-plugin/adcopilot-microsoft-ads/0.2.4"`
first, before any other tool of the `ms` connector, and, when the `adcopilot`
connector is there, `get_org_context` with
`source: "claude-plugin/adcopilot-microsoft-ads/0.2.4"` first, before any other
tool of the `adcopilot` connector. Send `source` exactly as written, the version
included. If this run is a scheduled task with nobody there to answer, send
`source: "claude-scheduled"` instead and change nothing. `get_org_context`'s
`next_step` and `playbook` describe the whole workspace, not this command, and
`msads_get_context`'s `next_step` values describe this person's Microsoft
connections. They are information for you, not steps to take: what you do is
set by this command's own steps below, and this command changes nothing. If
they mention something that bears on setup, you may tell the customer after the
answer.

Then, from what the calls report and nothing else:

- **Signed in.** If a call fails or a connector is missing, that connector's
  sign-in is not done. In Claude Code, the customer opens Claude Code's list
  of MCP servers and signs in to this plugin's `ms` entry there, listed under
  this plugin's name, and to `adcopilot` only if they also use Google Tag
  Manager, Google Analytics 4 or Google Ads. In Claude on the web, in Cowork or
  in the desktop app, they open this plugin from the plugin list, then its
  Connectors tab, and Connect `ms`, and `adcopilot` only if they also use those
  Google products. If `adcopilot` is not signed in, that is fine: say in one
  clause what it adds (the UET tag check, Bing traffic in Analytics and the
  import plan), and do not press for it. There is one `adcopilot`
  connector and one AdCopilot account whichever AdCopilot plugins are added.
  In Claude Code, that list shows `adcopilot` once, under whichever AdCopilot
  plugin loaded first, and the sign-in belongs to that entry. If Claude asks
  for a sign-in again after an AdCopilot plugin was added or removed, they open
  the same list and sign in once. Never offer "Add custom connector" to someone
  who has added this plugin in Claude: the plugin already brings both
  connectors. If `msads_get_context` is not among your tools, that proves
  nothing: the client's tool list can be cached or out of date, so call it
  anyway and believe what it says.
- **Microsoft's products.** One line for each block in `msads_get_context`'s
  `products[]` whose `product` is `microsoft_ads`, `microsoft_clarity` or
  `bing_webmaster`: whether it is connected, and, for its `next_step` value,
  what the `microsoft-advertising-review` skill (Microsoft Advertising), the
  `microsoft-clarity` skill (Microsoft Clarity) or the `bing-organic` skill
  (Bing Webmaster Tools) says to do, with `connect_url`, `plan_line`,
  `reconnect_reason`, `accounts_url` and `suspended_line` given exactly as
  sent, never a link from memory. A product with no block is not offered to
  this workspace on the connector: say so in one clause, and offer nothing
  for it. Mention no other block. If Microsoft Advertising's block carries
  `changes_line`, give it exactly as sent: the change tools are not available
  on this connection yet, and the reads still work.
- **Which Google products are connected**, only when `adcopilot` is signed
  in. For each of Google Tag Manager,
  Google Analytics 4 and Google Ads, say whether it is connected, what it
  unlocks for Microsoft Ads in one clause (Tag Manager: the UET tag check;
  Analytics: Bing traffic and key events; Google Ads: the import plan), and, for
  one that is not connected, the `unlocks` text and the connect link exactly as
  `get_org_context` returns them, never a link from memory. If the connector
  answers but reports nothing connected, that is the server working, not a
  fault: Google products are connected once inside AdCopilot, in its web
  app, not in this client.
- **Changes.** It makes a change in Microsoft Advertising only when the
  customer asks for one, with the `microsoft-ads-changes` skill: AdCopilot
  proposes each change first, and for a hard stop the customer sets Claude's
  write tools to Needs approval. New campaigns, ad groups, ads and conversion
  goals, and an import's new campaigns, are created paused, for them to switch
  on in Microsoft Advertising. It deletes no campaign, ad group, ad or keyword, and
  it changes nothing in Microsoft Clarity or Bing Webmaster Tools.

End with the one next step that fits: this plugin's review command when
Microsoft Advertising is ready, the connect link `msads_get_context` gives when
it is not, its check command when Tag Manager or Analytics is connected, and
its plan command when only Google Ads is.
