Research results and reproducibility code

Data: source_data/ contains the final figure and supplementary-table results. data/screening/ contains final eligibility, included bibliography and PRISMA counts. data/extraction/ contains numerical effect-model inputs, fitted results and endpoint membership. data/model/ contains scenario parameters, cost results, research-attention weights and all 120000 Monte Carlo input/output draws.

Missing values are not zero. Biological and technical n remain separate. Imputed n/SD are working weights. Digitized/uncertain readings remain flagged. K3/K4 accounting ratios use report-level equal weighting; physical medium exchange and CSPR are distinct. K2's ammonia threshold is not independent cell density. Differentiation-assay to wet-mass translation is an unvalidated scenario assumption. Model costs are per stated product denominator in USD2021; parameter ranges are engineering scenarios, not empirical confidence intervals.

Install: python -m pip install -r requirements.txt
R dependencies: environment_R.txt
Run from this folder:
  python scripts/verify_data.py
  mkdir -p reproduced
  Rscript --vanilla analysis/effects/run_rve.R data/extraction/rve_model_input.json reproduced/rve_results.json
  python scripts/compare_rve.py
  python scripts/reproduce_mc.py
  python scripts/reproduce_alignment.py
  python analysis/plots/figure2_meta.py

Full upstream costing additionally needs the original third-party workbook identified in external/dependencies.json. Set HUMBIRD_WORKBOOK to that file, then run python analysis/cost/run_extension_current.py and python scripts/reproduce_translation.py. The alternative author model requires the pinned external repository in external/README.txt; run python analysis/cost/risner_sensitivity.py, then python scripts/compare_cost_results.py. Third-party files are obtained separately under their original terms. Figure 1 is a composed overview; these scripts reproduce its numerical data, not its native design artwork.
