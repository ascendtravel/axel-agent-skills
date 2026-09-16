# Axel Flights

A skills-only package for checking Axel flight prices with an agent that can browse public pages. Start from [Axel’s guide](https://helloaxel.com/en/ai) or [choose a trip](https://helloaxel.com/en/flights/choose).

## What it provides

The `check-axel-flights` skill guides trip selection, comparable fare interpretation, and an itinerary-link handoff. It follows the website’s own links and explains pricing conditions. It includes no API client, MCP endpoint, credentials, installation script, or booking automation.

Example request: “Check Axel flight prices for my trip. I’ll give you the route, dates and traveler details.” If the host lacks web browsing, the skill supplies the public link and does not claim to have checked fares.

## Package formats

- `plugin.json`: portable Agent Plugins 1.0.0 manifest, with OpenAI presentation metadata.
- `.codex-plugin/plugin.json`: Codex compatibility manifest.
- `.claude-plugin/plugin.json`: Claude plugin manifest.
- `.cursor-plugin/plugin.json`: Cursor plugin manifest.
- `skills/check-axel-flights/SKILL.md`: shared workflow.

For a host that accepts standalone skills, use the `check-axel-flights` folder. Claude Code authors can validate this plugin with `claude plugin validate /absolute/path/to/axel-flights`. Use the host’s documented installation flow; directory publication and host installation are separate steps.

## Status and compatibility

Prepared September 16, 2026 against Axel’s public guide dated September 14. The Agent Plugins schema, Codex plugin validator, skill validator and Claude plugin validator passed. An independent synthetic pricing review also passed. Live fare searches and runtime behavior across agent products have not yet been tested.

The source is published at [ascendtravel/axel-agent-skills](https://github.com/ascendtravel/axel-agent-skills). Marketplace review and installation are separate from repository publication. The included icon was downloaded unmodified from Axel’s public website; its source is recorded in `assets/SOURCE.md`. No license grant is inferred for Axel’s trademarks. Prices and service conditions are read from current pages rather than fixed in this package.

[Support](https://help.helloaxel.com/) · [Privacy](https://helloaxel.com/en/privacy) · [Terms](https://helloaxel.com/en/terms)
