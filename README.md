The web-platform-tests Project

==============================



\[!\[Taskcluster CI Status](https://community-tc.services.mozilla.com/api/github/v1/repository/web-platform-tests/wpt/master/badge.svg)](https://community-tc.services.mozilla.com/api/github/v1/repository/web-platform-tests/wpt/master/latest)

\[!\[documentation](https://github.com/web-platform-tests/wpt/workflows/documentation/badge.svg)](https://github.com/web-platform-tests/wpt/actions?query=workflow%3Adocumentation+branch%3Amaster)

\[!\[manifest](https://github.com/web-platform-tests/wpt/workflows/manifest/badge.svg)](https://github.com/web-platform-tests/wpt/actions?query=workflow%3Amanifest+branch%3Amaster)

\[!\[Python 3](https://pyup.io/repos/github/web-platform-tests/wpt/python-3-shield.svg)](https://pyup.io/repos/github/web-platform-tests/wpt/)



The \*\*web-platform-tests (WPT)\*\* project is a cross-browser test suite for the

Web Platform stack. Writing tests that can run in all browsers gives browser

projects confidence that they are shipping software compatible with other

implementations, and that future implementations will remain interoperable.

This in turn gives Web authors and developers confidence that the Web platform

delivers on its promise: working consistently across browsers and devices

without requiring additional abstraction layers.



The most important sources of information and activity are:



\- \[github.com/web-platform-tests/wpt](https://github.com/web-platform-tests/wpt):

&nbsp; the canonical location of the project's source code, revision history,

&nbsp; and the discussion forum for proposed changes.

\- \[web-platform-tests.org](https://web-platform-tests.org):

&nbsp; the documentation website, describing how to set up the project,

&nbsp; write and review tests, and contribute as an administrator.

\- \[wpt.live](https://wpt.live):

&nbsp; a public deployment of the test suite, allowing anyone to run tests

&nbsp; directly in their browser.

\- \[wpt.fyi](https://wpt.fyi):

&nbsp; an archive of test results collected from various browsers on a regular basis.

\- \[Matrix chat room](https://app.element.io/#/room/#wpt:matrix.org):

&nbsp; the `#wpt:matrix.org` channel includes participants around the world and

&nbsp; is most active during European working hours.

\- \[Mailing list](https://lists.w3.org/Archives/Public/public-test-infra/):

&nbsp; a public, low-traffic discussion list.

\- \[RFCs](https://github.com/web-platform-tests/rfcs):

&nbsp; a repository for requesting comments on substantial changes impacting

&nbsp; other stakeholders or users.



If you’d like clarification about anything, please ask in the chat room or on

the mailing list.



Setting Up the Repo

===================



Clone or otherwise obtain the repository from

<https://github.com/web-platform-tests/wpt>.



Because branches are frequently created and deleted, it’s recommended to

\*\*prune stale branches\*\* when fetching updates:

```bash

git pull --prune

\# or

git fetch --prune \&\& git merge

```



