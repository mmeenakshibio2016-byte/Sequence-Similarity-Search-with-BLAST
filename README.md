# Sequence-Similarity-Search-with-BLAST
# Reading BLAST results

- E-value: how many hits this good you would expect by chance in a database this size. Smaller is better:
  1e-50 means "practically impossible by chance"; 0.5 means "could easily be chance".
- Bit score: the quality of the alignment, comparable across databases. Higher is better.
- Percent identity: the share of aligned positions that are identical.
- Query coverage: the share of YOUR sequence covered by the alignment.

The trap: 100% identity over 15 amino acids (low coverage) is weak evidence. A strong match needs a low E-value AND good
coverage. Always read identity together with coverage and E-value.

Expect identity to fall as species get further from humans (e.g. mouse > zebrafish > fruit fly > yeast), but not
evenly: conserved, essential proteins stay similar for longer.

## Completed BRCA1 BLAST results

- The mouse hit is UniProt accession P48754.3. It has 55.98% identity, 100% query coverage, an E-value of 0.0, and a bit score of 1845.
- Zebrafish, fruit fly, and yeast did not give directly comparable reviewed Swiss-Prot BRCA1 ortholog hits in this search. Zebrafish BRCA2/BAP1 and fruit-fly BRCA2 hits belong to related DNA-repair proteins, so their metrics should not be substituted for BRCA1 identity. A yeast hit must be a verified BRCA1 ortholog or homology hit rather than a related repair protein.
- The 300-base BLASTN query came from positions 300-599 of NM_007294.4. It matched PV643107.1 at 300/300 bases (100% identity), with 100% query coverage, E-value 2e-159, and bit score 577. It maps to Homo sapiens BRCA1 and confirms the gene assignment.
- BLASTP identified P38398.2 as the exact human BRCA1 reference match at 100% identity and 100% coverage.
- Mammalian homologs showed strong full-length matches, but identity decreased with evolutionary distance.
- The Arabidopsis result showed 26.43% identity with only 11% coverage. This is a conserved-region match, not strong evidence for full-protein similarity.
