
# .github open to sharifi 
curl -L \
  -X POST \
  -H "Accept: application/vnd.github+json" \
  -H "Authorization: Bearer <YOUR-TOKEN>" \
  -H "X-GitHub-Api-Version: 2026-03-10" \
  https://api.github.com/repos/OWNER/REPO/check-runs \
  -d '{"name":"mighty_readme","head_sha":"ce587453ced02b1526dfb4cb910479d431683101","status":"in_progress","external_id":"42","started_at":"2018-05-04T01:14:52Z","output":{"title":"Mighty Readme report","summary":"","text":""}}'
Default templates and guidelines for Creative Commons repositories on GitHub.


## Overview

This repository contains defaults for:

- Issue templates
  - [`.github/ISSUE_TEMPLATE/bug_report.md`][bug_report]
  - [`.github/ISSUE_TEMPLATE/feature_request.md`][feature_request]
- Pull request template
  - [`.github/PULL_REQUEST_TEMPLATE.md`][pull_request]
- Code of Conduct
  - [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md)
- Contribution guidelines
  - [`CONTRIBUTING.md`](CONTRIBUTING.md)
- Support guidelines
  - [`SUPPORT.md`](SUPPORT.md)

For additional context and information, see [GitHub Repo Guidelines — Creative
Commons on GitHub][guidelines].

[bug_report]: .github/ISSUE_TEMPLATE/bug_report.md
[feature_request]: .github/ISSUE_TEMPLATE/feature_request.md
[pull_request]: .github/PULL_REQUEST_TEMPLATE.md
[guidelines]: https://opensource.creativecommons.org/contributing-code/github-repo-guidelines/


## Copying

[![CC0 1.0 Universal (CC0 1.0) Public Domain Dedication
button][cc-zero-png]][cc-zero]

[`COPYING`](COPYING): All the content within
this repository is dedicated to the public domain under the [CC0 1.0 Universal
(CC0 1.0) Public Domain Dedication][cc-zero].

[cc-zero-png]: https://licensebuttons.net/l/zero/1.0/88x31.png "CC0 1.0 Universal (CC0 1.0) Public Domain Dedication button"
[cc-zero]: https://creativecommons.org/publicdomain/zero/1.0/
