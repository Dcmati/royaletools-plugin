# Changelog

## 0.1.9

The skills and route catalog now match RoyaleTools after its December 2026 tool merges. Publish after the website deploy that ships these pages.

- One Deck Finder at `/deck-finder`: a Player Tag result is now `/deck-finder?tag={tag}` (it was Top Deck Finder at `/top-decks`), where picked cards, Without cards and the Most played order narrow the same shortlist.
- Card stats live at `/cards/stats`, with the side-by-side comparison at `/cards/stats?cards={card},{card}` (it was `/cards/compare`).
- The clan finder is `/clan?view=discover` (it was `/clan-discovery`), Saved is `/saved` (it was `/saved-decks`), and the Pros directory is `/creators?show=pros`.
- New in the route catalog: Deck Matchups, Tower Skins, Banner Showcase, Everything, 2026 Wrapped, Card Detective, Card Grid, Elixir Clock, Pixel Spells, Does It Kill and the Creator Studio link (another RoyaleTools site, shared as a link).
- The wording kept from 0.1.6 to 0.1.8 stays: card pages describe the card screen's level 11 stats, community pages are described by what they show, and Sound Bite, Sound Mimic and `/ai-plugins` stay out.
- The route catalog lists 87 destinations, up from 71.

## 0.1.8

The plugin no longer contains an image. The Claude plugin directory refused 0.1.5, 0.1.6 and 0.1.7 with "Text changed in a plugin with images": its automated review can't check text changes in a plugin that has images or fonts. The skills and route catalog are the same as 0.1.7.

- `assets/logo.png` is removed, with the `icon` field in `.claude-plugin/plugin.json` and the `logo` field in `.cursor-plugin/plugin.json`. Claude Code never read the icon when loading the plugin, and the directory listing icon is managed on the listing.

## 0.1.7

More wording changes after the Claude plugin directory's automated policy review refused 0.1.6 without naming a rule. No new routes.

- The learn-and-practice skill describes card pages as showing the in-game card screen's level 11 stats, without advertising hidden values the game leaves out.
- Sound Bite, which plays card sounds from the game, is no longer suggested and has left the route catalog.
- The learn-and-practice skill no longer points to `/ai-plugins`, and the route catalog no longer lists it.
- The learn-and-practice skill says to read how an activity is played on its page, instead of reading the page's instructions.
- The creators skill's description says it is for directory lookup, without the words about supporting a creator.
- The route catalog lists 71 destinations, down from 73.

## 0.1.6

Wording changes after the Claude plugin directory's automated policy review refused 0.1.5. No new routes.

- The decks skill's description says when to use it, without claiming it activates when RoyaleTools isn't mentioned.
- Sound Mimic, the microphone minigame, is no longer suggested and has left the route catalog. Sound Bite stays.
- The community skill says a Balance Proposals player name is not verified, instead of explaining how a name gets attached.
- Route catalog descriptions for Balance Changes, Balance Proposals and Card Toxicity describe what the page shows instead of telling the reader to vote. Voting stays the user's own choice.
- The route catalog no longer names the Giveaways source file, and lists 73 destinations, down from 74.

## 0.1.5

The skills and route catalog now match RoyaleTools as of November 14, 2026.

- Head-to-Head Tracker is no longer offered. RoyaleTools stashed the tool, so its pages now lead to Leaderboards. The competitive-data skill says there is no head-to-head comparison at the moment and offers player profiles or Leaderboards instead.
- Giveaways is no longer offered while it is paused on the website.
- The decks skill covers the Crown Series Deck Builder, `/crown-series-decks`: a Duel Deck of three or four decks that share no card, fitted to a league's card level cap.
- The decks skill knows that a card of a suggested deck can be changed in Top Deck Finder, the War Deck Builder and the Crown Series Deck Builder, that War and Crown Series sets offer Swap deck, Change all decks and Save set, and that Deck Finder by Cards has a Without choice for cards no result may use.
- The learn-and-practice skill covers card pages, `/cards/{card-name}`, and Compare Card Stats, `/cards/compare`, with level 11 stats. It also suggests the Mystery Push puzzle and the Sound Bite and Sound Mimic minigames, and points to `/ai-plugins` for install steps.
- The community skill covers Balance Proposals, `/community/balance-proposals`, a public board of published Balance Planner plans. Voting and publishing stay with the user. Balance Planner keeps up to three plans in a browser.
- The progression skill covers Saved Decks folders, search, and saved War and Crown Series sets.
- The competitive-data skill covers Card Usage movers.
- The route catalog lists 74 destinations, up from 68.

## 0.1.4

Version bump only, with no skill changes. It lets the Claude plugin directory check the plugin again under its current rules.

## 0.1.3

The skills and route catalog now match RoyaleTools 0.1.3 for the OpenAI plugin directory, which gathers the website's plugin updates of October 24, 27 and 30, 2026. The adaptations listed under 0.1.2 are kept.

- Added Claude plugin manifests, `.claude-plugin/plugin.json` and `.claude-plugin/marketplace.json`, so the same skills install in Claude.
- README.md and TESTING.md now cover installing in Claude as well as Grok Bot.
- The progression skill covers Collection Level rewards. `/collection-level-rewards` lists every reward from Level 20 to 2,500. With a Player Tag, it shows which milestones the player's level has reached and the next reward, but it cannot tell whether a reward was collected in game.
- The community skill can help with a personal balance proposal in Balance Planner, `/community/balance-planner`, by changing the level 11 stats on a card's screen with the page's own controls. The plan saves in the browser used, and it is the visitor's opinion, not an official change.
- The community skill can point players to RoyaleTools Giveaways, a separate site, through `/giveaways?from=plugin`. The agent only shares the link. It does not solve the site's puzzles, claim rewards, or enter draws for the player, and it never promises a win. The navigator sends giveaway requests to the community skill.
- The learn-and-practice skill suggests Stat Showdown, a minigame at `/minigames/stat-showdown` that compares level 11 card stats, and the Spell Check puzzle at `/puzzles/spell-check` for spell interactions.
- The route catalog lists 68 destinations, up from 63. Collection Level Rewards, Balance Planner, Giveaways, Stat Showdown, and Spell Check are new, and the All Puzzles description now mentions spell damage.

## 0.1.2 (Grok Bot edition, unreleased)

First release from this repository. It has the same nine skills, website contract, and route catalog as RoyaleTools 0.1.2 for the OpenAI plugin directory, adapted for Grok Bot and other hosts that read the Cursor plugin format.

- The manifest is `.cursor-plugin/plugin.json`. OpenAI-only metadata, `extensions.com.openai` and each skill's `agents/openai.yaml`, is not included.
- Browser-state wording no longer assumes the user's own browser is Chrome. It explains that a cloud or agent browser cannot read the user's own saved decks, and that values saved in a persistent agent browser stay there.
- The website contract tells the agent to hand security checks and human verification to the user. On October 15, 2026, `/head-to-head` showed a Cloudflare "Verify you are human" page to an automated browser.
- The manifest description includes the unofficial fan-made disclaimer.
- The logo is the existing 512x512 RoyaleTools app icon, `public/pwa/icon-512-v2.png` on the website, the same artwork as the OpenAI package's 192x192 icon.
