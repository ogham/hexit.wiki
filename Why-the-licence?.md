Hexit’s source code and associated periphery (examples, documentation, plugins, etc) are all licenced `CC0-1.0/MIT` — that is, dual-licenced under the [CC0](https://creativecommons.org/share-your-work/public-domain/cc0/) and [MIT](https://opensource.org/licenses/MIT) licences. You can choose which licence you wish to use.

This is a bit of an “oddball” licencing choice, but it has been chosen to reflect Hexit’s triple role as software, data format, and language reference implementation.


### Hexit as Reference Implementation

Hexit-the-software can be thought of being an interpreter for Hexit-the-language. As of right now, the language has not been formally specified, but with luck, it one day will be. A language deserves a reference implementation that’s both free-to-use and free-to-study, to make it as easy as possible to create another implementation of Hexit-the-language, and to compare it against Hexit-the-software.

For this reason, Hexit’s source code is (dual) licenced under the CC0 Licence and the MIT Licence, to ensure there are as few hurdles as possible for someone to create alternative implementations of Hexit.


### Hexit as Data Decoder

Hexit’s raison d’être is to provide a quick way to describe small strings of data, such as samples of network packets or file formats. This data may be placed in the public domain by its author, in order to maximise its utility and reach. Hexit could be used to describe this data, but the author of the data would almost certainly intend the _output_ of the Hexit program to be in the public domain as well, not merely the program itself — and as such, it should be possible to decode the data without ever reading _another_ licence.

Considering this case, Hexit’s source code is (dual) licenced under the CC0 Licence so it can be used to encode public domain or CC0 data, _without_ that data needing to rely on software under a _non_-public-domain licence to be fully appreciated.


### Hexit as Software

Of course, Hexit is still software that can be distributed, downloaded, and run on your computer. This includes the computers of people who have no interest in language specifications or distributing data, and just want a quick and easy way to write some hexadecimal bytes.

Because the CC0 licence is applicable to _works_, rather than just software, there may be particular legal obstacles associated with being a _user_ of CC0-licenced software (rather than, say, someone who merely _views_ the source code as one would a photograph) that are handled by licences explicitly intended for software.

With this in mind, Hexit’s source code is (dual) licenced under the MIT Licence, which gives permission for anybody to run, copy, or distribute the software, without warranty or liability of any kind.


