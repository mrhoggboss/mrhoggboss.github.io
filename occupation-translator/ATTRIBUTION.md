# Data sources and licenses for the figure data

These files (`index.json`, `occ/*.json`, `cand/*.json`) carry O*NET occupation titles and task statements, a crosswalk between O*NET-SOC taxonomies, and numbers computed from them. Show the lines below wherever the figures appear, and ship this file with the data.

## Lines to print

This page includes information from the O\*NET 22.1 Database and the O\*NET 29.1 Database by the U.S. Department of Labor, Employment and Training Administration (USDOL/ETA). Used under the [CC BY 4.0 license](https://creativecommons.org/licenses/by/4.0/). O\*NET® is a trademark of USDOL/ETA.

This page includes information from O\*NET Resource Center by the U.S. Department of Labor, Employment and Training Administration (USDOL/ETA) (O\*NET-SOC taxonomy crosswalks). Used under the [CC BY 4.0 license](https://creativecommons.org/licenses/by/4.0/). O\*NET® is a trademark of USDOL/ETA.

Text embeddings computed with the sentence-transformers model all-mpnet-base-v2 (Apache-2.0).

## Changes made to the original information

This page includes information from the O\*NET 22.1 Database and the O\*NET 29.1 Database by the U.S. Department of Labor, Employment and Training Administration (USDOL/ETA). Used under the [CC BY 4.0 license](https://creativecommons.org/licenses/by/4.0/). O\*NET® is a trademark of USDOL/ETA. Harvey Chen and Yifan Xu have modified all or some of this information. USDOL/ETA has not approved, endorsed, or tested these modifications.

The O\*NET license asks that changes be indicated, and its page recommends a list of them. Changes in these files:

1. **Selection.** Only occupations of the O\*NET 22.1 Database (O\*NET-SOC 2010 codes) whose every successor listed in the O\*NET-SOC 2010 to 2019 crosswalk is a listed successor of some occupation (959 occupations), and, for each, the five O\*NET 29.1 occupations (O\*NET-SOC 2019 codes) ranked first by our method, are included. Other O\*NET content (descriptions, alternate titles, ratings, work activities) is omitted.
2. **Text kept as published.** Occupation titles come from the `Occupation Data` file of each release, and task statements are the published task text, unchanged, in the order of the release's task file. The crosswalk's pairs are used only to mark which candidates the crosswalk lists.
3. **Added content, not from O\*NET.** Ranks, plan costs, task-to-task links, link costs, shares and the copy flag are computed by the authors (exact optimal transport between the two occupations' task statements, embedded with all-mpnet-base-v2). They are not O\*NET data and are not endorsed by USDOL/ETA.
4. **Reformatting.** The text is reformatted as JSON, one file per occupation.

## Trademark use

Use "O\*NET" only as an adjective ("O\*NET data", "the O\*NET 29.1 Database"), never as a plural or possessive, and with the ® symbol at least once on the page, as in the lines above.

## Sources

- O\*NET database license: https://www.onetcenter.org/license_db.html (CC BY 4.0; earlier releases may be used under it with their version number in the credit).
- O\*NET Resource Center license (taxonomy crosswalks): https://www.onetcenter.org/license.html ; crosswalk page https://www.onetcenter.org/taxonomy/2019/walk.html
- all-mpnet-base-v2: https://huggingface.co/sentence-transformers/all-mpnet-base-v2 (Apache-2.0).

This reports what the terms say; it is not legal advice.
