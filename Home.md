[Home] | [GettingStarted] | [Contributing] | [Development Instructions] | [Code of Conduct]

# xml2rfc

The [IETF] uses a specific format for the standards and other documents it publishes as [RFCs], and for the draft documents which are produced when developing documents for publications. There exists a number of different tools to facilitate the formatting of drafts and RFCs according to the existing rules, and this tool, **xml2rfc**, is one of them. It takes as input an xml file that contains the text and meta-information about author names etc., and transforms it into suitably formatted output. The input xml file should follow the grammars in [RFC7749] *(for v2 documents)* or [RFC7991] *(for v3 documents)*. Note that the grammar for v3 is still being refined, and changes will eventually be captured in the [bis draft for 7991]. Changes not yet captured can be seen in the xml2rfc source [v3.rng], or in the [documentation xml2rfc produces] with its `--doc` flag.

**xml2rfc** provides a variety of output formats. See the command line help for a full list of formats. It also provides conversion from v2 to v3, and can run the [preptool] on its input.

[Home]: https://github.com/ietf-tools/xml2rfc/wiki/Home
[GettingStarted]: https://github.com/ietf-tools/xml2rfc#getting-started
[Contributing]: https://github.com/ietf-tools/.github/blob/main/CONTRIBUTING.md
[Development Instructions]: https://github.com/ietf-tools/xml2rfc/wiki/Development-Instructions
[Code of Conduct]: https://github.com/ietf-tools/.github/blob/main/CODE_OF_CONDUCT.md
[IETF]: https://www.ietf.org/
[RFCs]: https://www.rfc-editor.org/
[RFC7749]: https://www.rfc-editor.org/info/rfc7749
[RFC7991]: https://www.rfc-editor.org/info/rfc7991
[bis draft for 7991]: https://datatracker.ietf.org/doc/draft-iab-rfc7991bis/
[v3.rng]: xml2rfc/data/v3.rng
[documentation xml2rfc produces]: https://xml2rfc.tools.ietf.org/xml2rfc-doc.html
[preptool]: https://www.rfc-editor.org/info/rfc7998

