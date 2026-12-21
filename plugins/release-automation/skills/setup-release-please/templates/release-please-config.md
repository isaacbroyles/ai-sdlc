# release-please config

Write this to `release-please-config.json`. Pick one variant and fill every double-brace placeholder.

## Single package

````json
{
  "release-type": "simple",
  "include-v-in-tag": true,
  "include-component-in-tag": false,
  "bump-minor-pre-major": true,
  "bump-patch-for-minor-pre-major": false,
  "draft": {{DRAFT}},
  "force-tag-creation": true,
  "packages": {
    ".": {
      "package-name": "{{PACKAGE_NAME}}",
      "changelog-path": "CHANGELOG.md"
    }
  }
}
````

Use `"draft": true` only when another job attaches assets before publishing, and add `"force-tag-creation": true` with it. Otherwise set `"draft": false` and remove `force-tag-creation`. Add `"extra-files"` to the package for any other file that carries the version (see below).

## Monorepo

One entry per package. Components appear in tags, for example `{{PACKAGE_NAME}}-v1.2.3`.

````json
{
  "release-type": "simple",
  "include-v-in-tag": true,
  "include-component-in-tag": true,
  "bump-minor-pre-major": true,
  "bump-patch-for-minor-pre-major": false,
  "packages": {
    "{{PACKAGE_PATH}}": {
      "package-name": "{{PACKAGE_NAME}}",
      "changelog-path": "CHANGELOG.md",
      "extra-files": [
        {
          "type": "json",
          "path": ".claude-plugin/plugin.json",
          "jsonpath": "$.version"
        }
      ]
    }
  }
}
````

`extra-files` paths are relative to the package path. Use `type` `json` with a `jsonpath` for JSON files, and drop the block when no other file carries a version.
