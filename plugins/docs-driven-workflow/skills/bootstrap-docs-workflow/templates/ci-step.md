# CI step

Write this to `.github/workflows/ci.yml`. Add this step first in the existing pull request job; if there is no CI yet, create the workflow with this step plus the repository's own checks.

````yaml
- name: Docs consistency
  run: tools/check-docs.sh
````
