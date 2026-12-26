# Shadyy Inc

Free marketing help for small businesses, inside Claude. Describe what you need in plain words and Claude picks the right skill from the 53 included. There is no account to create, no key to add and nothing to pay.

## Install in Claude Code

```
/plugin install shadyy-inc --marketplace shady-gif/shadyy-inc
```

## Try asking

- "Here is my offer. Why isn't it selling, and how would you rewrite it?"
- "Look at my landing page and tell me the first three things to fix."
- "Write a three-email sequence to win back customers who haven't bought in 90 days."
- "Version A got 40 orders from 1,000 emails and version B got 52. Is that a real difference?"

## What it covers

| Goal | Skills |
|------|--------|
| Win new customers | ads, ad-creative, seo-audit, ai-seo, programmatic-seo, schema, content-strategy, social, video, image, influencer-marketing, public-relations, link-building, directory-submissions, events, community-marketing, co-marketing, free-tools, lead-magnets, aso |
| Close more sales | offers, copywriting, copy-editing, cro, popups, signup, paywalls, pricing, prospecting, cold-email, sales-enablement, revops |
| Keep customers | emails, sms, onboarding, churn-prevention, referrals |
| Decide with evidence | ab-testing, analytics, attribution, conversion-tracking, customer-research, competitors, competitor-profiling, reverse-engineer-marketing |
| Plan the work | marketing-plan, marketing-ideas, marketing-loops, marketing-council, marketing-psychology, product-marketing, launch, site-architecture |

The skills advise, write and analyse. They do not send emails, publish posts or spend ad money on their own.

## What it runs, sends and fetches

The plugin is a set of instruction files, plus templates and a few small scripts. It has no background hooks, no MCP servers and no tracking. **Nothing is sent to Shadyy Inc.**

Claude may do the following, only when your request calls for it:

- **Read public web pages.** `ai-seo/scripts/check-ai-crawlers.mjs` reads the website you name. `reverse-engineer-marketing/scripts/teardown.mjs` reads the public website you name and its past versions on web.archive.org.
- **Search public sources.** Some skills include example commands for Google News, Hacker News, Reddit, Bluesky and YouTube feeds. Your search words go to the site being searched.
- **Work on local files.** `cro/scripts/screen-counts.mjs` counts words in a text file. `conversion-tracking/scripts/build_recipe.py` and `check_recipes.py` build and check a Google Tag Manager file on your computer.
- **Save notes in your project.** Several skills keep your product details in a `.agents/` folder so you don't have to repeat them. Delete it whenever you like.
- **Use tools you already have.** Some guides mention outside services, such as ad platforms, video tools or ElevenLabs voices. These are optional, need your own account and follow their own terms and prices.

The website code snippets in `conversion-tracking/assets` run only if you add them to your own site.

## Support

[Open an issue](https://github.com/shady-gif/shadyy-inc/issues) for questions, bugs or security concerns.

## Licence

MIT. Built on open source work by Corey Haines and other contributors. See [LICENSE](LICENSE) and the notices inside individual files.
