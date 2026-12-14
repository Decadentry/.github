<p align="center"><img src="banner.png" alt="Decadentry: open, tested, citable tools for dental and oral-health AI" width="100%"></p>

**Decadentry** turns published dental and oral-health AI research into open software that anyone can install, test and cite.
Each tool starts from a peer-reviewed paper, re-implements or extends its method on public data, and ships with tests,
continuous integration, an honest comparison with the original results, and a Zenodo DOI.

### Tools

<!-- TOOLS:START (updated automatically at each release) -->
| Tool | What it does | Source paper | DOI |
|---|---|---|---|
| [selectperio](https://github.com/Decadentry/selectperio) | Selective (abstaining) severe vs no periodontitis labelling from self-reported questions; open re-implementation with an external check on NHANES 2009-2014 | Stamatelou et al., Sci Rep 2026 ([doi](https://doi.org/10.1038/s41598-026-43934-6)) | [10.5281/zenodo.24569301](https://doi.org/10.5281/zenodo.24569301) |
| [dentagree](https://github.com/Decadentry/dentagree) | Observer-agreement analysis for dental imaging studies: kappa, Gwet AC1, Krippendorff alpha, ICC, cluster bootstrap, paired protocol comparison, design simulation, GRRAS reports | Rezai et al., Oral Surg Oral Med Oral Pathol Oral Radiol 2026 ([doi](https://doi.org/10.1016/j.oooo.2026.08.014)) | [10.5281/zenodo.24601789](https://doi.org/10.5281/zenodo.24601789) |
| [shiftwatch](https://github.com/Decadentry/shiftwatch) | Distribution-shift detection for monitoring medical AI after deployment: MUKS, MMD and classifier two-sample tests, shift simulators, power curves; dental (NHANES) and retinal (RetinaMNIST) demonstrations | Koch et al., npj Digit Med 2024 ([doi](https://doi.org/10.1038/s41746-024-01085-w)) | [10.5281/zenodo.24635226](https://doi.org/10.5281/zenodo.24635226) |
| [labelwise](https://github.com/Decadentry/labelwise) | Hierarchical label-wise attention (HLAN) for explainable multi-label coding with label-embedding initialisation, plus ERASER faithfulness tests of the explanations; PubMed dental MeSH benchmark and synthetic notes | Dong et al., J Biomed Inform 2021 ([doi](https://doi.org/10.1016/j.jbi.2021.103728)) | [10.5281/zenodo.24662933](https://doi.org/10.5281/zenodo.24662933) |
| [conceptmine](https://github.com/Decadentry/conceptmine) | Unsupervised concept mining and concept-based explanations for medical images, with accuracy, label-efficiency, ablation, stability and encoder-randomisation tests; HyperKvasir endoscopy demonstration | Vats et al., Int J Comput Assist Radiol Surg 2023 ([doi](https://doi.org/10.1007/s11548-023-02920-3)) | [10.5281/zenodo.24694788](https://doi.org/10.5281/zenodo.24694788) |
| [perioresponse](https://github.com/Decadentry/perioresponse) | Evaluation ladder for periodontal treatment-response prediction models: out-of-bag, cross-validation, bootstrap optimism, leave-one-centre-out, calibration, decision curves, importance and sample-size planning; OPT trial demonstration | Feher et al., J Periodontol 2025 ([doi](https://doi.org/10.1002/JPER.24-0737)) | [10.5281/zenodo.24758741](https://doi.org/10.5281/zenodo.24758741) |
| [paiscan](https://github.com/Decadentry/paiscan) | External validation of open-weight periapical index (PAI) models on whole periapical radiographs: 12 mm window scanning, calibration, cross-validated recalibration and frozen-feature probes; public Lesion_Dataset demonstration | Torgersen et al., Int Endod J 2026 ([doi](https://doi.org/10.1111/iej.70268)) | [10.5281/zenodo.24800980](https://doi.org/10.5281/zenodo.24800980) |
| [pmpdesign](https://github.com/Decadentry/pmpdesign) | Design and evaluation of partial-mouth periodontal examination protocols against the full-mouth CDC/AAP reference: severity, SHAP and greedy tooth rankings, survey-weighted inflation factor, design-based CIs; reproduction and NHANES 2009-2014 hold-out | Lin et al., J Dent Res 2026 ([doi](https://doi.org/10.1177/00220345261432570)); Alshihayb et al., J Clin Periodontol 2022 ([doi](https://doi.org/10.1111/jcpe.13611)) | [10.5281/zenodo.24843912](https://doi.org/10.5281/zenodo.24843912) |
| [acesperio](https://github.com/Decadentry/acesperio) | Open Python implementation of the ACES framework (2018 EFP/AAP periodontitis status, stage, extent and grade for epidemiological surveys) with CDC/AAP, half-mouth protocols, design-based prevalence and a reproduction of US estimates on NHANES 2009-2014 | Holtfreter et al., J Clin Periodontol 2024 ([doi](https://doi.org/10.1111/jcpe.13965)); Tay et al., J Clin Periodontol 2025 ([doi](https://doi.org/10.1111/jcpe.14132)) | [10.5281/zenodo.24872777](https://doi.org/10.5281/zenodo.24872777) |
| [dentmetrics](https://github.com/Decadentry/dentmetrics) | Task-aware performance metrics for dental AI with confidence intervals (confusion-matrix metrics, DeLong AUROC, AUPRC, calibration, Dice/IoU/HD95, detection mAP), a checker for reported metrics and a plain-language guide; open reproduction of a survey on metric knowledge | Ramani et al., Int Dent J 2026 ([doi](https://doi.org/10.1016/j.identj.2026.109566)) | [10.5281/zenodo.25073751](https://doi.org/10.5281/zenodo.25073751) |
| [perioebm](https://github.com/Decadentry/perioebm) | Event-based modelling of periodontal disease progression by tooth region from cross-sectional full-mouth charts: maximum-likelihood sequence, bootstrap, staging, multi-cycle consistency on NHANES 2009-2014 | Wijeratne et al., Front Big Data 2021 ([doi](https://doi.org/10.3389/fdata.2021.662200)) | [10.5281/zenodo.25073785](https://doi.org/10.5281/zenodo.25073785) |
| [controlits](https://github.com/Decadentry/controlits) | Controlled interrupted time series in Python: 21 ways to include a control series (CITS, difference-in-differences, ITS of the difference, splines, robust and FGLS errors), a triangulation table and a reproducible simulation study | Manca et al., J Eval Clin Pract 2026 ([doi](https://doi.org/10.1111/jep.70466)) | [10.5281/zenodo.25073753](https://doi.org/10.5281/zenodo.25073753) |
| [dmftread](https://github.com/Decadentry/dmftread) | Position-aware DMFT read-outs for panoramic-radiograph tooth detectors (one tooth per FDI position, third molars excluded), read-out stress tests on DENTEX reference boxes and agreement statistics for count endpoints | Saravi et al., Clin Oral Investig 2026 ([doi](https://doi.org/10.1007/s00784-026-07214-x)) | [10.5281/zenodo.25102240](https://doi.org/10.5281/zenodo.25102240) |
| [rerandswat](https://github.com/Decadentry/rerandswat) | Plan and analyse re-randomisation studies within a trial (SWATs) for retention interventions: power and MDD, simulation of correlated retention outcomes, independence / cluster-robust / GEE / random-intercept estimators, randomisation lists and a design screen | Goulao et al., Trials 2023 ([doi](https://doi.org/10.1186/s13063-023-07323-y)) | [10.5281/zenodo.25134318](https://doi.org/10.5281/zenodo.25134318) |
| [sctaudit](https://github.com/Decadentry/sctaudit) | Standardised evaluation of CBCT-to-CT synthetic CT: MAE/PSNR/SSIM under explicit, named conventions, HU-band errors, a radiological path length proxy, equal-MAE error fields and uncertainty checks; experiments on SynthRAD2023 brain CBCT | Altalib et al., Tomography 2026 ([doi](https://doi.org/10.3390/tomography12050064)) | [10.5281/zenodo.25165286](https://doi.org/10.5281/zenodo.25165286) |
| [structdent](https://github.com/Decadentry/structdent) | Structural versus voxelwise uncertainty for segmentation ensembles: volumes, across-member CV, bias, prediction-interval coverage and voxelwise SD statistics side by side; seed-ensemble study on 22 public STS-3D-Tooth dental CBCT scans | Trautmann et al., MLMI 2025 ([doi](https://doi.org/10.1007/978-3-032-09513-8_49)) | [10.5281/zenodo.25211890](https://doi.org/10.5281/zenodo.25211890) |
<!-- TOOLS:END -->

### How we build

- **Grounded in a paper.** Every repository cites the study it builds on and says plainly where it reproduces, extends or differs from it.
- **Tested.** Unit and integration tests run on every change (GitHub Actions); results are regenerated from scripts, not typed in.
- **Honest about limits.** Model cards, reporting checklists (TRIPOD+AI, CLAIM, STARD-AI where they apply) and a limitations section in every README.
- **Citable.** Each release is archived on Zenodo with a DOI; `CITATION.cff` in every repository.
- **Safe to share.** Public data only, no patient data; dataset licences respected (restricted data and weights are never redistributed).
- **Research and education use only.** None of these tools is a medical device or a substitute for clinical judgement.

### Feedback

Authors of the original papers, clinicians and researchers are warmly invited to open an issue or write to the founder.
Corrections are released as new versions with a changelog entry.

### Founder

Hossein Boustani Hezarani, DDS, dentist and applied AI researcher in oral health
[ORCID](https://orcid.org/0009-0007-8481-0498) · [Google Scholar](https://scholar.google.com/citations?user=Fk2mmg4AAAAJ) · [LinkedIn](https://www.linkedin.com/in/drhosseinboustani) · [ResearchGate](https://www.researchgate.net/profile/Hossein-Boustani-Hezarani) · [Personal projects](https://github.com/Hezarani)
