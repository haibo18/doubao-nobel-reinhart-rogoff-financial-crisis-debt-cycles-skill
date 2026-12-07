# Reinhart–Rogoff Long-Horizon Comparative Study of Sovereign Debt, Banking and Financial Crises

- Date: 2026-12-07 11:09 (Asia/Shanghai)
- Field: Economics
- Status: Open — formal statement, NOT proved

## Background

This topic focuses on the long-horizon comparative research by Carmen M. Reinhart (Minos A. Zombanakis Professor of the International Financial System, Harvard Kennedy School; on public-service leave from June 2020 to 2022 as World Bank Chief Economist) and Kenneth S. Rogoff (Professor of Economics, Harvard University) on cross-border financial crises and sovereign debt cycles.

Their landmark book, This Time Is Different: Eight Centuries of Financial Folly (Princeton University Press, 2009), builds on a long-run cross-country historical database constructed by the authors, covering about 66 countries over eight centuries. It systematically assembles series on banking crises, external and domestic sovereign default, inflation crises, exchange-rate crises and house prices; the database includes the first long-run cross-country series on domestic debt. The book has been translated into more than 20 languages and received the Paul A. Samuelson Award.

Representative landmark papers include:

- Reinhart & Rogoff (2004), "Serial Default and the 'Paradox' of Rich-to-Poor Capital Flows", American Economic Review 94(2): 53–59.
- Reinhart & Rogoff (2009), "The Aftermath of Financial Crises", American Economic Review 99: 466–472.
- Reinhart & Rogoff (2010), "Growth in a Time of Debt", American Economic Review 100(2): 573–578.
- Reinhart & Rogoff (2011), "From Financial Crash to Debt Crisis", American Economic Review 101(5): 1676–1706.
- Reinhart & Rogoff (2011), "The Forgotten History of Domestic Debt", Economic Journal 121(552): 319–350.

The pair were named Clarivate Citation Laureates in 2022, "for contributions to international macroeconomics and insights on global debt and financial crises". It should be emphasized that the Citation Laureate program recognizes Nobel-class research influence; it is not the Nobel Prize itself. As of this repository's creation, neither author has received the Sveriges Riksbank Prize in Economic Sciences in Memory of Alfred Nobel.

This direction is viewed as a high-impact candidate because long-run cross-country evidence documents the recurring linkage between private credit expansion, banking crises, sovereign default and public debt accumulation, providing a historical benchmark for macroprudential policy, fiscal sustainability assessment and crisis response.

## Proposition

The core open question is whether, in a long-run cross-country historical sample, one can rigorously characterize and identify the lead–lag structure of the linkage cycle "private credit expansion → banking crisis → sovereign debt crisis → accumulation of public and hidden debt", distinguish statistical association from causal effect, and quantify the deviation of output, employment and house prices from their normal trends after a deep financial crisis.

Plain-language statement: around past crises, what repeatable ordering exists between credit, the banking system, government debt and macroeconomic indicators; and to what extent the historical sample can inform the timing, severity and recovery length of the next crisis.

At the formal level, this repository records the target as a Lean 4 open-problem stub. The proposition is currently a placeholder True, and the theorem is marked with sorry as an open goal; this does not mean the proposition has been proved.

## Expected Contribution

If the cycle structure and causal chain in this direction are further rigorously identified, the possible contributions include:

- Macro-financial stability: historical benchmarks and testable indicators for early warning of credit booms, banking fragility and sovereign risk.
- Fiscal and debt sustainability: assessing the implications of public debt, hidden domestic debt and contingent liabilities for default and restructuring risk.
- Policy design: empirical reference for post-crisis monetary, fiscal and structural responses, and for multilateral debt-restructuring negotiations.
- Empirical methods: promoting the compilation, replication and cross-sample robustness checking of long-run cross-country datasets.

## Limits and Risks

- Nature of evidence: the work mainly establishes historical cross-country regularities and correlations; moving from historical association to causal identification still requires natural experiments, instrumental variables or structural models, and existing conclusions should not be presented as proven causal laws.
- Data constraints: long-run cross-country historical data rely on dispersed archival and statistical sources, with notable problems of definition, missingness and comparability; early series cover a limited number of countries.
- Known controversy: in 2013, Herndon, Ash and Pollin, in "Does High Public Debt Consistently Stifle Economic Growth? A Critique of Reinhart and Rogoff" (Cambridge Journal of Economics), replicated "Growth in a Time of Debt" and found that the Excel range omitted several countries, that the weighting was questionable, and that there was an off-by-one error. After correction, the growth slope in the high-debt (debt/GDP above 90%) range no longer supported the original sharp threshold conclusion. Reinhart and Rogoff acknowledged the specific calculation errors but maintained the qualitative judgement that high debt is overall more fragile. This controversy shows that a single threshold conclusion must be treated cautiously.
- Extrapolation risk: historical institutions, financial structure and the international monetary system have changed substantially, so historical patterns cannot be mechanically extrapolated to contemporary emerging or advanced economies.
- Boundary: this topic focuses on cross-country macro-financial stability and the debt–banking–sovereign crisis linkage; it is distinct from the already indexed HANK heterogeneous-agent monetary transmission topic and from the income-and-wealth-inequality distributional-accounts topic.

## References

- Kenneth Rogoff (Harvard) publications page: From Financial Crash to Debt Crisis, AER 2011 — https://rogoff.scholars.harvard.edu/publications/financial-crash-debt-crisis
- Kenneth Rogoff curriculum vitae (bibliography including Growth in a Time of Debt and The Aftermath of Financial Crises) — https://rogoff.scholars.harvard.edu/sites/g/files/omnuum5901/files/2025-02/cv_rogoff_jan2025.doc.pdf
- This Time Is Different companion data files (Harvard Scholars at Rogoff) — https://scholar.harvard.edu/rogoff/time-different%E2%80%94data-files
- NBER Working Paper 15815, This Time Is Different Chartbook: Country Histories on Debt, Default, and Financial Crises — http://www.nber.org/papers/w15815.pdf
- Yale Law School 2022 Raben Lecture page (Reinhart biography, book translations and Samuelson Award record) — https://law.yale.edu/yls-today/news/world-bank-chief-economist-deliver-2022-raben-lecture-feb-7
- Carmen Reinhart research homepage: Debt and Debt Crises bibliography — https://carmenreinhart.com/debt-and-debt-crises/
- Clarivate Citation Laureates economics directory (2022 Reinhart and Rogoff entries) — http://www.shturl.cc/79fc95e0389427c0e515abf0bae8c96d

## Repository Structure

```
doubao-nobel-reinhart-rogoff-financial-crisis-debt-cycles-skill/
├── README.md          # Chinese abstract (this repository's Chinese file)
├── README.en.md       # English abstract, aligned section by section with the Chinese file
├── Topic.lean         # Lean 4 open-problem stub
├── lakefile.toml      # Lake configuration; lean_lib named NobelDaily
├── lean-toolchain     # leanprover/lean4:v4.37.0-rc1
├── .gitignore         # Ignores /.lake, *.olean, *.ilean, lake-manifest.json and more
└── CHANGELOG.md       # Changelog (bilingual)
```

## Honesty Boundary and Disclaimer

- Listing this direction as a prospective Nobel candidate is a topic judgement based on public research prominence, academic influence and existing milestones. It does not predict any prize outcome, and this repository does not claim to produce original research results.
- The cloud runtime does not install the Lean toolchain or Mathlib cache; passing lake build is not guaranteed. The sorry in Topic.lean marks an open goal and does not mean a proof is complete.
- This repository stores or commits no credentials, tokens or passwords. All facts are traceable to the public sources above; unverified names, dates, figures and conclusions are not written in.

## License

The content of this repository is licensed under Apache-2.0; follow the corresponding attribution and terms when citing this repository.
