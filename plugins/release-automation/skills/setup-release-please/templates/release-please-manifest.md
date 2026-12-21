# release-please manifest

Write this to `.release-please-manifest.json`. It records the last released version of each package; release-please updates it.

Single package:

````json
{".":"{{CURRENT_VERSION}}"}
````

Monorepo, one line per package path:

````json
{
  "{{PACKAGE_PATH}}": "{{CURRENT_VERSION}}"
}
````

Also create `version.txt` containing the same version when the package uses the `simple` release type and has no other version file.
