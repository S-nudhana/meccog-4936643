# meccog-4936643

# Method

MecCog Step 1 submission.

- **Team:** 4936643
- **Hypothesis:** H1 (lower endosome pH), starting reference Prasad & Rao, PNAS 2018
- **Submission date:** 2026-12-09

## 1. Who did the work

A person and an agent. The agent (Claude) searched for papers, read them and drafted the spreadsheet rows. The student (team leader) reviewed the rows and the sources.

## 2. Model and version

claude-sonnet-5-5, run through the Claude app (claude.ai).

## 3. How papers were found

Started from the hypothesis reference (Prasad & Rao 2018, PMID 29946028), then web searches on APOE4/APOE3, endosome or lysosome pH, NHE6 and acidification. This returned one further paper (Krogsaeter et al., first found as a bioRxiv preprint, PMID 37873080, then cited in its peer-reviewed Autophagy version, PMID 41103078) whose lysosomal pH result points in the opposite direction. This is a small example set, not an exhaustive search.

## 4. How full text was obtained

Open-access full text from PubMed Central for both papers (the preprint and the published Autophagy version of Krogsaeter et al.). Supplementary material (SI Appendix Fig. S2E) was not opened, so its values are marked accordingly. All papers could be reached.

## 5. What a human checked

- I checked the pH, NHE6 and lysosome values, P values and sample sizes in P1.F1 to P1.F4 against Figs 3 and 4 of Prasad & Rao 2018, and the lysosomal pH value in P2.F1 against Fig 1 of the Krogsaeter et al. paper. I did not open the supplementary material.

## 6. Anything else

Findings about lysosomal pH (P1.F4, P2.F1) are kept because they point in the opposite direction, but are marked class 5 / weak since the hypothesis concerns endosomes. The mouse knock-in astrocyte data are model-system evidence, not human brain cells. The hypothesis text in cell A2 was copied from the hypotheses page. The spreadsheet cites the published Autophagy version (DOI 10.1080/15548627.2025.2576613) of Krogsaeter et al.; its Fig 1E values are the same as in the bioRxiv preprint.

## Code and prompts

No code was written; the spreadsheet was built from the official template.
