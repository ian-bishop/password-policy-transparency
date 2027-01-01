# Password Policy Transparency Across 100 Consumer Services

An open, descriptive research dataset published by GenerateMyPassword / United Internet Ventures LLC.

**Canonical research page:** [Password Requirements Across 100 Popular Services](https://generatemypassword.com/statistics/website-password-requirements/)

This repository contains the approved research report and structured data for the October 22, 2026 observation snapshot, revised on January 1, 2027 as release `website-password-requirements-2026-v2`. The sample contains 100 consumer services selected purposively across ten sectors. The editorial revision was AI-assisted and publisher-approved; it is not a new survey, an independent replication, or a test of actual authentication enforcement.

## Key findings

| Metric | Result |
| --- | ---: |
| Sampled services | 100 |
| Coded controls per service | 11 |
| Service-control combinations | 1,100 |
| Established numeric or yes/no values | 100 (9.1%) |
| Unknown values | 941 (85.5%) |
| Not-applicable values | 59 (5.4%) |
| Documented passkey availability | 36 services |
| Scalar corrections from v1 | 11 |

Unknown values mean the control could not be established within the study's public-evidence boundary. They are not evidence that a service lacks a security feature. The sample is not representative of all websites, and these values do not measure actual enforcement, NIST compliance or service security.

## Downloads

- [Research brief (PDF)](2026-v2/password-policy-transparency-evidence-brief.pdf)
- [Analysis-ready CSV](2026-v2/website-password-requirements-2026-v2.csv)
- [Complete JSON with observations, qualifiers and evidence references](2026-v2/website-password-requirements-2026-v2.json)
- [Data dictionary and missingness definitions](2026-v2/data-dictionary.txt)
- [11 scalar corrections from the original release](2026-v2/changes.json)
- [Source retrieval review](2026-v2/source-retrieval-review.json)
- [Citation metadata](CITATION.cff)
- [License](LICENSE.txt)
- [File integrity checksums](SHA256SUMS.txt)

The files are exact copies of the corresponding approved release files. The canonical study hosts historical versions, full methodology, corrections and download information. The observation date and editorial release date are deliberately distinct.

## Verify file integrity and reproduce the counts

From the repository root, run `shasum -a 256 -c SHA256SUMS.txt` on macOS or `sha256sum -c SHA256SUMS.txt` on Linux. The manifest covers the copied files and root metadata other than itself.

The 1,100 service-control combinations consist of 100 rows and 11 coded controls per row in the JSON. Count positive integer or explicit yes/no values as established; count the string `unknown` separately from the string `not_applicable`. Divide each total by 1,100 for the full-denominator percentages. The data dictionary explains account context, qualifier meanings and missingness. Compare the totals with the `control_coverage` and `disclosure` fields in the JSON. No private site code or analysis software is included in this repository.

## Citation and reuse

GenerateMyPassword / United Internet Ventures LLC. (2027). *What public documentation tells us about password policies across 100 consumer services*, release website-password-requirements-2026-v2. Observation date: October 22, 2026. https://generatemypassword.com/statistics/website-password-requirements/

The original report and structured dataset are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Attribute the publisher, cite the release, link to the license, and indicate changes. Third-party material linked in the dataset, the website, tools and software remain outside the grant. No external DOI is claimed. Report issues or proposed corrections through the contact link on the canonical study page.
