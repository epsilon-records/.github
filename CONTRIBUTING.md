# Contributing to Epsilon projects

Start with the project's README, license and local contribution guide. Local instructions take precedence. Our [Engineering handbook](https://madebyepsilon.com/handbook/engineering/) explains how we review, test and release software.

## Make a first contribution

- Try a documented example and point out the first step that confused you. A small correction, translation, diagram description or test result can be a complete contribution.
- Search existing issues and pull requests. Look for a good first issue if the project labels them. Ask whether someone is already working on it.
- Describe the problem and how you would check a fix. Discuss large changes with maintainers first, especially changes to file formats, public APIs and hardware layouts.
- For help choosing a task, see [Support](https://github.com/epsilon-records/.github/blob/main/SUPPORT.md). Respect the project's code of conduct or the [shared conduct guide](https://github.com/epsilon-records/.github/blob/main/CODE_OF_CONDUCT.md).

Keep vulnerabilities and private data out of public threads, commits and pull requests. Use the affected project's security policy or the [private reporting instructions](https://github.com/epsilon-records/.github/blob/main/SECURITY.md).

## Prepare and test a change

1. Branch from the current default branch in a fork or authorized checkout. Keep private code in approved private workspaces. Follow local style and keep each pull request focused.
2. Run the affected project's documented checks. For a bug, reproduce it first and add a regression test where practical. For documentation, follow the steps from a clean starting point and check the links.
3. For an interface, try the keyboard alone, visible focus, zoom and screen reader labels. Give images useful text alternatives. Describe a barrier in words so a screenshot is optional.
4. For audio changes, compare at matched levels and record the host, format and sample rate. For boards, include design checks and distinguish simulation from bench results.
5. Update the documentation. Link the issue or discussion, explain who benefits, and list checks, results, risks and anything untested. Credit sources and check permission to share examples and assets.
6. Respond to feedback with evidence. Ask for clarification if a request is unclear. Explain any trade-offs and rerun affected checks after edits.

## Licenses and upstream work

Check the license and notices for the exact component, including bundled code, fonts, media and hardware. Public visibility alone grants no general permission to reuse or redistribute work. If the terms are missing or unclear, ask the maintainers before copying or publishing. This guide changes no license.

If a defect also affects an upstream project, verify it on an appropriate upstream version, search existing reports and follow that project's contribution rules. Offer a minimal example, documentation or a focused fix. Link related public work and preserve attribution. Coordinate sensitive reports privately.
