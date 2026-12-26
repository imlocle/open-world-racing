# Licensing and asset rights

Status is Proposed. The owner has not selected a license. The examples carry pending rights metadata and grant no license. License texts and organization guidance were reviewed on 2026-12-26. Confidence is high for the general terms below. Compatibility of a specific distribution requires review of its actual components and agreements.

| Option | Redistribution and adaptations | Source |
| --- | --- | --- |
| MIT | Commercial use and proprietary derivatives permitted. Retain copyright and permission notice. No express patent grant. | [OSI license text](https://opensource.org/license/mit) |
| Apache-2.0 | Permissive with express patent grant and termination conditions. Preserve required notices, provide the license, and mark modified files. | [ASF license text](https://www.apache.org/licenses/LICENSE-2.0) |
| GPL-3.0 | Commercial distribution permitted. Conveying covered works triggers copyleft and corresponding-source obligations; evaluate installation information where applicable and combination with proprietary SDKs. | [GNU GPLv3 text](https://gcc.gnu.org/onlinedocs/libstdc++/manual/appendix_gpl.html) |
| MPL-2.0 | Commercial distributions can combine separate files under other terms. Covered files and modifications have source and notice obligations on distribution. | [Mozilla license text](https://www.mozilla.org/en-US/MPL/2.0/) |
| CC0 1.0 | Public-domain dedication with fallback where applicable, permitting broad reuse. Track provenance regardless. | [Creative Commons CC0](https://creativecommons.org/publicdomain/zero/1.0/) |
| CC BY 4.0 | Allows commercial redistribution and adaptation with attribution, license identification and change indication. | [Creative Commons legal code](https://creativecommons.org/licenses/by/4.0/legalcode.en) |
| CC BY-SA 4.0 | CC attribution obligations plus compatible share-alike licensing for shared adaptations. Review effects by asset rather than presuming blanket application to a bundle. | [Creative Commons license](https://creativecommons.org/licenses/by-sa/4.0/) |

## Recommendation for owner review

Consider Apache-2.0 for first-party source and native extensions, MIT if minimal license administration is the priority, and MPL-2.0 if keeping modifications to covered files open matters more. Consider CC BY 4.0 for first-party documentation and distributable original vehicles, maps, audio and art. CC0 is suitable for explicitly dedicated low-friction sample material when authorized. Choose contribution terms for code and assets before accepting contributions. Preserve each dependency or independently installed package's own terms.

Audit fonts under their individual license, including embedding and reserved font names. For audio track both composition and master rights, and check samples and recordings. Vehicle art and maps require permission or original work for meshes, textures, names, marks and source datasets as applicable. Track creator, source URL, exact version, license, attribution text, changes, usage restrictions and AI-generation provenance. A Creative Commons grant does not itself grant trademark rights. [Creative Commons FAQ](https://creativecommons.org/faq/)

Potential console distribution requires review of SDK terms, redistribution rights, signing requirements and any source or installation provisions. Keep confidential SDK materials separate. Recheck each dependency and asset on approval. See [third-party notices](../../THIRD_PARTY_NOTICES.md) and [licensing ADR](../decisions/0011-licensing.md).
