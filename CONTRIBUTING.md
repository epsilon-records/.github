# Contributing to Epsilon projects

Read the project README, license and local contribution instructions first. Search existing issues and pull requests before starting. Discuss large changes with maintainers first, especially changes to file formats, public APIs or hardware layouts.

Our [Engineering handbook](https://madebyepsilon.com/handbook/engineering/) explains how we review, test and release changes. Follow the project’s own instructions where they differ.

1. Branch from the current default branch in a fork or authorized checkout. Keep private code in approved private workspaces.
2. Make one focused change. Follow local style and include a regression test when practical. Update documentation for changed behavior.
3. Run the checks listed in the repository. For audio changes, compare at matched levels and record the host, format and sample rate. For board changes, include design checks and distinguish simulation from bench results.
4. Open a pull request with the motivation, validation steps and any untested platforms. Link related issues, credit sources and confirm you can share included assets.

Keep secrets, personal data and vulnerability details out of issues, commits and pull requests. Follow the project security policy for private reports. Respect the code of conduct during review. These guidelines do not change project licenses.
