[Home] | [GettingStarted] | [Contributing] | [Development Instructions] | [Code of Conduct]

# Making a new release

## Preparing a new release

* On **GitHub Actions** goto **[Publish Python Package](https://github.com/ietf-tools/xml2rfc/actions/workflows/pypi-publish.yml)** GHA.
* Run the workflow with **Create Production Release** checked.

This workflow will create a new release and update the Changelog.

## Publishing to PyPI

* Install [PyPI Publish](https://github.com/ietf-tools/pypi-publish).
```
npm install -g @ietf-tools/pypi-publish
```
* First publish and test on [test PyPI](https://test.pypi.org/).
* Run the following command and select the appropriate options.
```
npx pypi-publish --target testpypi
```
* After confirming the test PyPI release, you can publish the new version to PyPI production with the following command and selecting the appropriate options.
```
npx pypi-publish
```
* Verify that the new release works as it should.

## Informing the community

* After publishing the new version to PyPI, send an email to the following mailing lists with the new release information.
```
TO: xml2rfc-dev@ietf.org, xml2rfc@ietf.org, tools-discuss@ietf.org
CC: rfc-markdown@ietf.org
SUBJECT: New xml2rfc release: vX.Y.Z
```

[Home]: https://github.com/ietf-tools/xml2rfc/wiki/Home
[GettingStarted]: https://github.com/ietf-tools/xml2rfc#getting-started
[Contributing]: https://github.com/ietf-tools/.github/blob/main/CONTRIBUTING.md
[Development Instructions]: https://github.com/ietf-tools/xml2rfc/wiki/Development-Instructions
[Code of Conduct]: https://github.com/ietf-tools/.github/blob/main/CODE_OF_CONDUCT.md
[Makefile]: https://github.com/ietf-tools/xml2rfc/blob/main/Makefile