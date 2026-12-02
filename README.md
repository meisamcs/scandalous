# Scandalous

## Characterizing knowing error in football decisions

**How much error can lack of knowledge explain?** Scandalous develops a modular certification framework for answering that question from validated evidence about incorrect decisions and actual knowledge.

**[Open / download the full paper (69 pages)](https://raw.githubusercontent.com/meisamcs/scandalous/master/Scandalous.pdf)** · **[Download the Overleaf project](Scandalous_Overleaf.zip)** · **[Download source, data and reproducibility code](Scandalous_Overleaf.zip)** · **[Download the infographic](Scandalous_LinkedIn_companion.png)**

If GitHub’s preview shows only the first page, use the direct full-PDF link above to access all **69 pages**.

Meisam Mohammady · Research preprint, version 4.0 · 29 November 2026

<a href="Scandalous_LinkedIn_companion.png"><img src="Scandalous_LinkedIn_companion.png" alt="Scandalous: numbered red boxes connect the recorded call, error assessment, knowledge validation and sharp bound." width="720"></a>

## The central finding

Let $M$ mean that the chosen official made an incorrect decision, and let $K$ mean that the official actually knew the required correct action at the decision time. The quantities must refer to the **same decision opportunities, role, stage and conditioning evidence**.

Total probability and Bayes' rule give

```math
e=P(M)=P(M\cap K)+P(M\cap K^{\mathrm c}),
\qquad
P(K\mid M)=1-\frac{P(M\cap K^{\mathrm c})}{e}.
```

For $e>0$ and a validated actual-knowledge floor $P(K)\ge\kappa$,

```math
\boxed{P(K\mid M)\ge\max\left\{0,1-\frac{1-\kappa}{e}\right\}.}
```

**The bound is sharp:** a compatible joint distribution attains the endpoint. It requires no independence assumption between knowledge and error. The paper's Scandalous Certification Theorem combines valid guarantees from the evidence modules while accounting for their failure budgets.

The conditional quantity above answers *what fraction of mistakes must coincide with knowledge?* The paper also defines the joint score $\mathrm{Scandalous}=100P(M\cap K)$, whose sharp compatible range under these inputs is

```math
100\max\{0,e+\kappa-1\}\le\mathrm{Scandalous}\le100e.
```

If $e=0$, the joint score is zero and the conditional probability is undefined.

### What the inputs must establish

The Laws of the Game and role-specific protocols define the required action. Verdict evidence must support the mistake probability; knowledge evidence must separately support actual knowledge at the decision time. Professional qualification or public disagreement alone does not certify that knowledge floor. The public match records therefore support observable audit comparisons and explicitly conditional case calculations, rather than measured individual intent.

See the theoretical appendix in the paper and [the complete manuscript](https://raw.githubusercontent.com/meisamcs/scandalous/master/Scandalous.pdf) for definitions, identification limits, sharpness proofs and the certification result.

## Empirical evidence and its scope

| Component | Reported result | What it supports |
|---|---|---|
| Premier League frame | **1,140 fixtures**, seasons 2023/24–2025/26 | Complete fixture universe; decision evidence remains partial |
| Public decision register | **159 questions**, 158 physical events, 148 linked matches | Role- and stage-specific decision comparisons |
| Audience evidence | **290 polls** across 244 fixtures | Recorded public disagreement, with coverage and denominator limitations retained |
| Detailed case evidence | **18 cases**, 42 attributed person–target records | Worked comparisons and sensitivity to which views are included |
| Combined evidence coverage | **319 fixtures** | Missing evidence is visible and is never assigned a zero score |
| Expert–reference agreement | **11/12 selected determinate historical cases** | Agreement in the available selected cases |
| Separate referee experiment | Reviewing the highest-ranked **10%** captures **24.76%** of reference errors | **2.476×** the random-review yield in a separate 5,272-rating dataset |

These checks evaluate observable audit components. They do not directly observe officials' knowledge. The paper also includes exact synthetic ablations of reference reliability, knowledge-probe validity, transport and dependence; these are labeled as constructed experiments and kept separate from real-match evidence.

The worked match studies explain the calculation, show how conclusions change with assumptions, and distinguish a descriptive disagreement index from a certified knowing-error bound. See the benchmark data guide at `reproducibility/README.txt` inside the source archive for the precise source scope and outputs.

## Repository contents

| File | Contents |
|---|---|
| [Scandalous.pdf](https://raw.githubusercontent.com/meisamcs/scandalous/master/Scandalous.pdf) | Complete 69-page preprint |
| [Scandalous_Overleaf.zip](Scandalous_Overleaf.zip) | 224-file project: editable LaTeX, bibliography, figures, factual data, source catalogs, analysis code and integrity manifests |
| [Scandalous_LinkedIn_companion.png](Scandalous_LinkedIn_companion.png) | Latest infographic, ready to share |
| [Scandalous_LinkedIn_companion.pdf](Scandalous_LinkedIn_companion.pdf) | Vector version of the infographic |
| [Scandalous_LinkedIn_visual_source.zip](Scandalous_LinkedIn_visual_source.zip) | Reproducible Times Roman / STIX layout and neutral pitch artwork |
| [CITATION.cff](CITATION.cff) | Citation metadata |

**All research source files, benchmark records and reproduction scripts are included in `Scandalous_Overleaf.zip`.** Extract it to browse or run the project. Its `reproducibility/README.txt` explains the datasets, scripts, source licenses and evaluation scope.

The companion infographic is a later presentation update. The paper and its source archive retain the version 4.0 manuscript as released.

## Reproduce the benchmark offline

The research dependencies are pinned in the bundled requirements file, tested with Python 3.12. From the repository directory:

```bash
unzip Scandalous_Overleaf.zip -d manuscript
cd manuscript
python -m venv .venv
source .venv/bin/activate
python -m pip install -r reproducibility/requirements.txt
python reproducibility/verify_bundle.py
python reproducibility/reproduce.py --mode benchmark --output-root rerun_benchmark
```

On Windows, activate the environment with `.venv\Scripts\activate`.

Benchmark mode enumerates the exact certification stress experiments and rebuilds benchmark scores, tables and figures from the included inputs. It writes to `rerun_benchmark/` without overwriting the bundled snapshot. It does not recollect news or audience polls. Add `--dry-run` to inspect the run order.

The reproduction guide (`manuscript/reproducibility/README.txt` after extraction) also describes `--mode figures` and `--mode full`. Full mode retrieves original research sources and has additional source-availability requirements.

## Build the paper

Upload [`Scandalous_Overleaf.zip`](Scandalous_Overleaf.zip) to Overleaf, select `main.tex`, and use pdfLaTeX. The archive includes the figures, tables and bibliography needed for compilation.

For a local TeX installation, first extract the source archive as above:

```bash
cd manuscript
pdflatex main.tex
bibtex main
pdflatex main.tex
pdflatex main.tex
```

## Regenerate the companion graphic

From the repository directory:

```bash
unzip Scandalous_LinkedIn_visual_source.zip -d visual_source
python -m pip install reportlab PyMuPDF matplotlib
python visual_source/render_theorem.py
```

The renderer creates the PNG and vector PDF beside its source script. The pitch is illustrative; it is not match footage or evidence.

## Sources and citation

Source references, snapshot hashes, coding rules and third-party license notices are retained in the manuscript and reproducibility package. Third-party material remains subject to its own rights and attribution requirements; no blanket license is added by this repository.

```bibtex
@misc{mohammady2026scandalous,
  author = {Meisam Mohammady},
  title = {Scandalous: Characterizing Knowing Error in Football Decisions},
  year = {2026},
  note = {Research preprint, version 4.0, 29 November 2026}
}
```

The author welcomes discussion of the assumptions, measurement modules, reproducibility and empirical interpretation.
