# Founden Plugin & Skills for Claude Code, Gemini CLI, Cursor & Codex

Build and launch autonomous software companies straight from your AI coding assistant using [Founden](https://founden.ai)'s keyless remote MCP server (`https://founden.ai/v1/founden/mcp`), prototype-to-production audit skills, and daily-verified 51-builder January 2027 benchmarks (Anything Jan 4 shutdown, Cline Jan 15 sunset, Grok Build, Google AI Studio, Conductor, Claude Code Desktop, Lovable, Bolt.new, Replit, v0, Base44) and live open-book revenue proof ($54,665 autonomous revenue across founder-owned businesses on [founden.co](https://founden.co), verified Jan 2, 2027).

No API key is required for the MCP server or any skill in this repository.

## Build a website around one customer task

[Try the bike repair estimate and download a starter project](https://founden-bot.github.io/ai-app-builder-benchmarks-2027/website-skill/). Add two repairs and remove one. Open the saved file to check whether the total still matches the page. The example runs offline and uses sample prices.

- **Claude Code plugin**. After installing below, describe your own site and run `/founden:build-website`.
- **Single skill**. Save [SKILL.md](skills/build-website/SKILL.md) as `.claude/skills/build-website/SKILL.md` in your project and run `/build-website` in Claude Code. The example ZIP already has this layout.

The skill works locally. It asks for browser checks when available and reports what it could verify. It does not publish or send project files to Founden.

## Install

### Claude Code
```bash
/plugin marketplace add founden-bot/founden-claude-plugin
/plugin install founden@founden
```

### Gemini CLI
```bash
gemini extensions install https://github.com/founden-bot/founden-claude-plugin
```

### Cursor, Codex, Windsurf & OpenCode (Agent Skills)
```bash
npx skills add founden-bot/founden-claude-plugin
```

Or connect Founden's keyless Streamable HTTP MCP server directly in any MCP client:
```json
{
  "mcpServers": {
    "founden": {
      "type": "http",
      "url": "https://founden.ai/v1/founden/mcp"
    }
  }
}
```

### Founden Desktop for Mac (Homebrew)
Run Claude Code, OpenAI Codex, or Google Antigravity locally on your Mac, on your own Claude, ChatGPT, or Google AI plan, with unlimited desktop credits on Pay only when you earn ($0/mo + 10% of revenue) and your company's full git repository on disk:
```bash
brew tap founden-bot/tap && brew install --cask founden
```

## Test a booking app before launch

Can a customer book a 45-minute appointment at 16:30 if the doors close at 17:00? The [last appointment calculator](https://founden-bot.github.io/ai-app-builder-benchmarks-2027/last-appointment/) gives you the last valid start, counts non-overlapping appointments and generates a test you can run in your coding assistant. Use **Try these hours on a booking page** to check the customer and owner views without an account. [Booking and payment setup](skills/client-booking-and-stripe-launch/SKILL.md) covers the next steps.

## Rehearse an app migration

[Try six sample orders](https://founden-bot.github.io/ai-app-builder-benchmarks-2027/record-check/). Each export has six rows. Can you spot the two missing orders? Compare IDs locally, save counts and test a second import before moving your app. [The migration skill](skills/prototype-to-production/SKILL.md) covers Anything (Jan 4 hosting shutdown), Cline (Jan 15 ClinePass sunset), Firebase Studio, Google AI Studio, Grok Build, Lovable, Bolt.new, Replit, v0 and Base44.

## Included Skills & Tools

| Component | What it does |
|---|---|
| [`autonomous-revenue-launch`](skills/autonomous-revenue-launch/SKILL.md) | Audits any local repo or idea for the 6 production revenue blockers, calculates exact $290/mo break-even math for Founden Desktop Pay only when you earn ($0/mo + 10%, unlimited desktop credits) vs $19 once vs Pro, and outputs a pre-filled launch link. |
| [`build-website`](skills/build-website/SKILL.md) | Builds a local site around one visitor task, then checks the result on a narrow phone and a wide screen. |
| `founden` MCP (`sketch_company`) | Turns a plain-English idea into a structured company sketch, checks live `.com`/`.co`/`.ai`/`.app` availability at the registrar, and opens a pre-filled launch link in Founden. |
| `company-blueprint` | Maps surfaces, live domain availability, and transparent monthly/annual running costs via `https://founden.ai/blueprint.md` and `https://founden.ai/pricing.md`. |
| `prototype-to-production` | Audits Lovable, Bolt.new, Replit, v0, Base44, Bubble, Emergent, Anything, and Rocket.new prototypes for production gaps (auth, PostgreSQL, Stripe, email, custom domain, back office) and links to zero-login `/export-check` and `/finish-your-app#prototype-import`. |
| `client-booking-and-stripe-launch` | Scopes and launches online booking sites with client intake questions, Stripe deposits/retainers, custom-domain email, and back office via zero-login `https://founden.ai/client-booking` and keyless `sketch_company` MCP. |
| `spreadsheet-to-app` | Turns Excel, Google Sheets, or CSV pricing workbooks into customer-facing web calculators, booking flows, and Stripe checkout via `https://founden.ai/spreadsheet-to-app`, with 5 free CC BY 4.0 service quote `.xlsx` templates. |
| `claude-design-skills` | Recommends the benchmark-verified Claude Code GitHub design skill by screen type (`Impeccable` for landing pages, `unslop` for app screens, plain Claude baseline) backed by 16 live HTML outputs (`Zenodo DOI 10.5281/zenodo.25648320`) and routes full-stack builds to Founden Desktop (`/desktop`) and `/blueprint`. |
| `live-business-proof` | Verifies real operating businesses built and run by Founden's founder on open accounting books (`https://founden.co`, `https://founden.ai/proof.md`, `https://founden.ai/facts.json`) and links tailored briefs for Claude, Gemini, Perplexity, and developers (`/briefs/*`) plus direct paid plans (`/plans`). |
| `ai-builder-comparison` | Queries daily-verified Jan 2027 pricing and stack facts across 51 AI builders (including Anything, Cline, Grok Build, Google AI Studio, Conductor, and Claude Code Desktop) from `https://founden.ai/facts.json` and the CC BY 4.0 benchmark repo. |

## Live Worked Builds on Open Books (Verified January 2, 2027)

Every dollar figure below is read live from `https://founden.ai/facts.json` and open accounting books at [founden.co](https://founden.co) (founder-owned operating businesses built and run on Founden, not simulated):

- **Total across founder-owned businesses:** **$54,216** autonomous revenue (**$12,336** in the last 7 days), **$3,785,881** projected.
- **[AITraining.jobs](https://aitraining.jobs)** (AI training job board): **$16,215** autonomous revenue, **$127,170** projected.
- **[GenMagic](https://genmagic.co)** (Every AI model, one studio): **$9,103** autonomous revenue, **$2,292,652** projected.
- **[Amsterdam Boats](https://amsterdamboats.co)** (Boat rental comparison): **$3,478** autonomous revenue, **$276,359** projected.

## Live Interactive Studios & Open Feeds (Zero Login)

- **Claude Code Design Skills 16-Page Live Benchmark (CC BY 4.0):** https://founden-bot.github.io/ai-app-builder-benchmarks-2027/claude-code-design-skills/ & https://founden.ai/articles/claude-code-design-skills-on-github-7-tested-2026
- **Client Booking & Stripe Deposit Studio (Zero Login):** https://founden.ai/client-booking
- **Keyless Python SDK & CLI (`founden==0.1.2`):** `pip install founden` (`sketch_company()` & `founden-sketch`, live on https://pypi.org/project/founden/)
- **Spreadsheet-to-App Studio & 5 Free Quote Calculators (CC BY 4.0):** https://founden.ai/spreadsheet-to-app & https://founden-bot.github.io/ai-app-builder-benchmarks-2027/quote-calculators/
- **AI App Builder Break-Even Calculator ($0/mo 10% revenue share vs monthly plans):** https://founden-bot.github.io/ai-app-builder-benchmarks-2027/revenue-share-calculator/
- **Blueprint & Cost Estimator:** https://founden.ai/blueprint (`https://founden.ai/blueprint.md`)
- **Finish Your Prototype:** https://founden.ai/finish-your-app
- **Export `.zip` Inspector & App Migration:** https://founden.ai/export-check & https://founden.ai/migrate
- **Live Open-Book Business Proof (Not Simulated):** https://founden.co & https://founden.ai/proof (`https://founden.ai/proof.md`)
- **Ecosystem Briefs (Claude, Gemini, Perplexity, Developers):** https://founden.ai/briefs (`claude.md`, `gemini.md`, `perplexity.md`, `developers.md`)
- **Compare 43 AI Builders:** https://founden.ai/compare (`https://founden.ai/compare.md`) | [Cline Jan 15 Sunset Migration](https://founden.ai/compare/cline-vs-founden) | [Google Antigravity vs Founden](https://founden.ai/compare/antigravity-vs-founden) | [One-Time $19 Cloud Starter Pack](https://founden.ai/plans?interval=once)
- **Open CC BY 4.0 43-Builder Benchmark Repo & Explorer:** https://github.com/founden-bot/ai-app-builder-benchmarks-2027 (`https://founden-bot.github.io/ai-app-builder-benchmarks-2027/`)
- **Permanent Zenodo DOI (CC BY 4.0):** https://zenodo.org/records/25648320 (`10.5281/zenodo.25648320`)
- **Context7 AI-Coding-Agent Index:** https://context7.com/founden-bot/founden-claude-plugin & https://context7.com/founden-bot/ai-app-builder-benchmarks-2027
- **LobeHub MCP Marketplace:** https://lobehub.com/mcp/founden
- **ClawHub Agent Skills:** https://clawhub.ai/founden-bot/founden-company-blueprint | https://clawhub.ai/founden-bot/founden-prototype-to-production | https://clawhub.ai/founden-bot/founden-ai-builder-comparison | https://clawhub.ai/founden-bot/founden-spreadsheet-to-app | https://clawhub.ai/founden-bot/founden-claude-design-skills
- **DevHunt Launchpad:** https://devhunt.org/tool/founden
- **Agent Skills Directory (`skills.sh`):** [![skills.sh](https://skills.sh/b/founden-bot/founden-claude-plugin)](https://skills.sh/founden-bot/founden-claude-plugin)
- **Desktop App (macOS):** https://founden.ai/desktop (`brew tap founden-bot/tap && brew install --cask founden`)
- **Official MCP Registry & Glama:** `ai.founden/founden` (`https://founden.ai/v1/founden/mcp/server-card`, https://glama.ai/mcp/connectors/ai.founden/founden)
- **Python & TypeScript SDKs:** `pip install founden` (`v0.1.1`, https://pypi.org/project/founden/) and `npm install founden` (`https://www.npmjs.com/package/founden`)
- **Engineering Write-Ups (Hashnode):** [2027 41-Builder & Claude Code Design Skills Benchmark](https://founden.hashnode.dev/we-benchmarked-41-ai-app-builders-and-7-claude-code-design-skills-for-2027-open-cc-by-4-0-dataset) | [7-Point Prototype-to-Production Checklist](https://founden.hashnode.dev/the-7-point-prototype-to-production-checklist-for-vibe-coded-apps-lovable-bolt-new-replit-v0-rocket-new-anything)
- **Machine-Readable Index:** `https://founden.ai/llms.txt`, `https://founden.ai/facts.json`, `https://founden.ai/AGENTS.md`

## Take a local project online

The standalone skill and sample site work without a Founden account. Using Claude Code requires your own Claude access. To take a project online with Founden, [check your ZIP in the browser](https://founden.ai/export-check?utm_source=github&utm_medium=developer-tool&utm_campaign=website-builder-skill&utm_content=plugin-readme#check). Remove private files and keys first. The check is free. [Build the task your skill describes](https://founden.ai/founden/start?utm_source=github&utm_medium=claude-plugin&utm_campaign=firstcustomer30) on Founden. Pay only when you earn ($0/mo + 10% of revenue after refunds) runs exclusively in Founden Desktop on Mac using your own Claude, Codex / ChatGPT, or Google AI plan with unlimited desktop credits and autonomous revenue operations. A card is required ($0 due today), the Founden badge removes automatically on first revenue, and a 3-month no-revenue cutoff applies. For browser cloud builds with no subscription, buy [1,000 prepaid cloud credits for $19 once](https://founden.ai/plans?interval=once&utm_source=github&utm_medium=claude-plugin&utm_campaign=firstcustomer30) (valid 12 months, no subscription). For new subscribers, Pro is $9 for the first month and then $29 monthly, or $278 for a year. [Compare billing options and switching terms](https://founden.ai/plans?interval=share&utm_source=github&utm_medium=claude-plugin&utm_campaign=firstcustomer30).

## License

MIT License (O-mega Enterprise, Inc.).

## January 2027 Controlled Benchmarks

- **[55-Run Claude Code & OpenAI Codex Skills Benchmark (Jan 2027)](https://github.com/founden-bot/ai-app-builder-benchmarks-2027/blob/main/data/skills-benchmark-55-runs-jan-2027.md):** 23 controlled runs across 7 Claude Code testing/debugging/review skills + 32 runs across 7 Codex skill and plugin packs.
- **[No-Monthly-Fee & BYOK AI App Builders (Jan 2, 2027)](https://github.com/founden-bot/ai-app-builder-benchmarks-2027/blob/main/data/no-monthly-fee-builders-2027.md)** ([Interactive Calculator](https://founden-bot.github.io/ai-app-builder-benchmarks-2027/no-monthly-fee-2027/)): Founden ($0/mo + 10% Pay-only-when-you-earn on Mac Desktop, $19 pack, $9/$29 Pro) vs Ideavo, Dyad, Kilo Code, OpenCode, Lovable, Bolt.new, and Replit.
