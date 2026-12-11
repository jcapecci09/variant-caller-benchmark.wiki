## Time & Complexity
Runtime increased with sequencing coverage for all three tools (Fig. 2A). BCFtools was the fastest at every coverage level, increasing from ~3.5 min at 10x to ~8 min at 40x. GATK HaplotypeCaller was the slowest, roughly 3.5-4x slower than BCFtools across all coverages (~12 min at 10x to ~31 min at 40x), and it also showed the greatest variability between replicates. FreeBayes performed similarly to BCFtools at 10x (~4 min), but its runtime diverged at higher coverages, reaching ~2x that of BCFtools at 30x and 40x (~14 and ~16 min, respectively).

Peak memory usage, measured as maximum resident set size (RSS), differed far more between tools than between coverage levels (Fig. 2B). BCFtools used the least memory (~0.1 GB), followed by FreeBayes (~0.2 GB), and both stayed flat across coverages. GATK HaplotypeCaller used the most memory by a wide margin (~1.3-2.0 GB), about 7-8x that of FreeBayes and ~14x that of BCFtools. Its memory usage was also less stable, peaking at ~2.0 GB at 30x before returning to ~1.4 GB at 40x. The cause of this spike was not investigated. Overall, BCFtools was the most efficient tool in both runtime and memory, with FreeBayes a close second on memory and an intermediate performer on runtime.
<div align="center">
  <img width="1000" height="300" alt="image" src="https://github.com/user-attachments/assets/490389e7-a25c-46f8-92e9-aa842a1d95c1" />
</div>
Figure 2. Runtime and memory usage of variant callers across coverage. (A) Time (min) and (B) maximum RSS (GB) for BCFtools, FreeBayes, and GATK HaplotypeCaller at 10x-40x coverage. Shaded bands show variability across replicates.

## F-measure
At 30x and 40x coverage, all three tools performed similarly and consistently well across every error group (F-measure ~0.98 in both panels), with FreeBayes marginally highest in most groups (Fig. 3A-B). Performance differences emerged at lower coverage, where F-measure generally declined as error groups increased. FreeBayes was the most sensitive to this effect. At 10x and 20x, its F-measure dropped most sharply in the higher-error groups (Q4-Q5), falling to ~0.85 (Q4) and ~0.71 (Q5) at 10x in figure 3A, compared with ~0.89 for BCFtools and ~0.85 for GATK HaplotypeCaller in Q5. BCFtools and GATK HaplotypeCaller were more stable at low coverage, though both still declined in Q5. Overall, FreeBayes performed best when coverage was sufficient (≥30x), but it was the least robust to low-coverage, low-quality data.
<div align="center">
  <img width="1000" height="300" alt="image" src="https://github.com/user-attachments/assets/abed8971-ae4f-49fb-8304-c614fabf1a46" />
</div>
Figure 3. Variant calling accuracy across error groups and coverage. F-measure for BCFtools, FreeBayes, and GATK HaplotypeCaller in error groups Q1-Q5 at 10x-40x coverage. (B) Zoomed-in view (F-measure 0.95-1.00) of the full-range data shown in (A). Each point represents n = 20. Error bars are omitted due to tight clustering of points. 


## Sensitivity vs Precision
FreeBayes had the highest sensitivity of the three tools, most clearly at 10x (median ~0.93, versus ~0.89 for BCFtools and ~0.90 for GATK HaplotypeCaller), and it stayed marginally highest at 20x-40x (Fig. 4B). This means it recovered a larger share of the true variants. However, FreeBayes also had the lowest precision, which indicates more false positives. At 10x its precision was both lower and far more variable (median ~0.91, range ~0.58-0.98), and it remained slightly lower at 20x (median ~0.96), whereas BCFtools and GATK HaplotypeCaller stayed above ~0.98 (Fig. 4A). FreeBayes is therefore a more permissive caller. It finds more real variants but also makes more false calls, particularly at low coverage. At 30x and 40x, all three tools converged near the ceiling (precision ~1.00, sensitivity ~0.97-0.98), so the trade-off largely disappeared at higher coverage.
<div align="center">
  <img width="1000" height="300" alt="image" src="https://github.com/user-attachments/assets/62098b87-d092-446e-b393-03758b935f44" />
</div>
Figure 4. Precision and sensitivity of variant callers across coverage. (A) Precision and (B) sensitivity for BCFtools, FreeBayes, and GATK HaplotypeCaller at 10x-40x coverage. Boxes show the interquartile range, lines show medians, whiskers show the range, and circles show outliers. 

