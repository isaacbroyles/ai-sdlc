# Claude Code project settings

Write this to `.claude/settings.json` so every clone of the repository gets the same Claude Code behaviour. If the file already exists, merge these keys into it and keep everything else.

````json
{
  "extraKnownMarketplaces": {
    "ai-sdlc": {
      "source": {
        "source": "github",
        "repo": "isaacbroyles/ai-sdlc"
      }
    }
  },
  "enabledPlugins": {
    "docs-driven-workflow@ai-sdlc": true
  },
  "attribution": false
}
````

What each key does:

- `extraKnownMarketplaces` and `enabledPlugins`: Claude Code offers to install the workflow skills from the marketplace when someone opens the repository, so the skills are not copied into it.
- `attribution: false`: Claude Code adds no `Co-Authored-By` trailer, pull request footer, or claude.ai session link to commits and pull requests. This keeps private session links out of the repository history, as the `AGENTS.md` conventions require. It needs Claude Code v2.1.281 or later; an older version rejects the value and skips the whole file. For older versions, set `"attribution": {"commit": "", "pr": "", "sessionUrl": false}` instead.

Commit the file. Plugins and marketplaces declared here apply once each person trusts the folder.
