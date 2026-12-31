Title: Python packages
license: https://www.apache.org/licenses/LICENSE-2.0

Package | Description | Repository
--- | --- | ---
asfauthz | Support for inter-service communication | [tooling-authz](https://github.com/apache/tooling-authz/)
[asfcycle](https://pypi.org/project/asfcycle) | Publishing lifecycle for ASF tooling packages to PyPi | [tooling-asfcycle](https://github.com/apache/tooling-asfcycle/)
[asfexample](https://pypi.org/project/asfexample/) | Example test package | [tooling-asf-example](https://github.com/apache/tooling-asf-example/)
[asfpy](https://pypi.org/project/asfpy/) | ASF Infrastructure Common Library for Python functions | [infrastructure-asfpy](https://github.com/apache/infrastructure-asfpy/)
[asfquart](https://pypi.org/project/asfquart/) | a Quart framework for the ASF | [infrastructure-asfquart](https://github.com/apache/infrastructure-asfquart/)
[asfreleases]((https://pypi.org/project/(https://pypi.org/project/asfreleases) | ATR python client | [tooling-releases-client](https://github.com/apache/tooling-releases-client/)
[noisysecrets](https://pypi.org/project/noisysecrets/) | Noisy secrets | [tooling-noisy-secrets](https://github.com/apache/tooling-noisy-secrets/)

## Releasing with asfcycle

[asfcycle](https://github.com/apache/tooling-asfcycle#readme) releases ASF Python packages to PyPI through Apache Trusted Releases. In a package that uses it, the version on `main` between releases ends in `.dev0+dev`, such as `0.0.3.dev0+dev`.

To release, run this on an up to date `main`. It changes the version to `0.0.3`, commits, tags the commit `v0.0.3`, and pushes.

```shell
uv run --frozen --only-group release asfcycle release
```

The tag starts the publish workflow, which uploads to PyPI once its checks pass and two members of ASF Tooling approve the release at https://releases.apache.org/gates. Without waiting for that, run this to commit and push `0.0.4.dev0+dev`:

```shell
uv run --frozen --only-group release asfcycle develop
```

If the checks fail or the release is not approved, `0.0.3` is spent. Fix the problem and release again.

asfexample and noisysecrets refuse merge commits on `main`, so rebase your branch onto `main` instead of merging `main` into it.
