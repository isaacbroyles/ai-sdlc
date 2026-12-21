# release-please config

Write this to `release-please-config.json`.

````json
{
  "release-type": "simple",
  "include-v-in-tag": true,
  "include-component-in-tag": false,
  "bump-minor-pre-major": true,
  "bump-patch-for-minor-pre-major": false,
  "draft": true,
  "force-tag-creation": true,
  "packages": {
    ".": {
      "package-name": "{{APP_SLUG}}",
      "changelog-path": "CHANGELOG.md"
    }
  }
}
````
