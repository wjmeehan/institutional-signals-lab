# Copilot Context: Institutional Signals Lab

## Project

**Repository:** `wjmeehan/institutional-signals-lab`

Institutional Signals Lab is a personal applied data science research project exploring whether financial, market, macroeconomic and unstructured information can provide useful signals about changing corporate financial conditions.

This repository is also intended to become a flagship project within my personal GitHub portfolio.

---

## Purpose

The project has two related objectives:

1. Conduct genuinely interesting and rigorous applied data science research relevant to institutional banking and financial markets.
2. Demonstrate my current technical capability, financial knowledge and approach to applied AI/data science to former colleagues and other senior practitioners.

The portfolio should show that my capability has broadened beyond traditional data science into AI systems, responsible AI, model governance, product thinking and technical leadership, without suggesting that I have moved away from the underlying technical craft.

---

## Primary Audience

The initial audience includes:

- experienced data scientists
- institutional banking and markets professionals
- former colleagues from CBA Data Science
- senior AI, analytics and technology practitioners
- potential future employers and collaborators

The project should therefore withstand technical scrutiny while remaining understandable to financially sophisticated readers who are not machine learning specialists.

---

## Professional Context

My background spans:

- data science and machine learning
- AI/ML delivery leadership
- enterprise AI governance
- responsible AI and model assurance
- GenAI
- embeddings and transformer-based systems
- MLOps and production AI platforms
- financial services
- product ownership and technology delivery

I have previously worked with embedding-based systems in banking, including generating representations using pretrained transformer models and storing/using embeddings within enterprise data platforms.

I understand transformer and embedding concepts at an applied and conceptual level. This portfolio does not need to demonstrate that I could reproduce the complete implementation of a transformer library from first principles.

The relevant standard is that I should understand and be able to defend:

- why a technique was chosen
- what it does conceptually
- the important mathematical intuition
- how it was applied
- how it was evaluated
- important assumptions and limitations
- relevant failure modes
- whether it actually adds useful information
- relevant engineering and production considerations

Complex methods are welcome where they serve a legitimate analytical purpose.

---

## Finance Context

I hold a Master of Finance.

The finance component of this portfolio should be demonstrated through the analytical work rather than simply listed as a credential.

Relevant areas may include:

- corporate finance
- capital structure and leverage
- liquidity
- profitability and cash flow
- interest coverage and debt servicing capacity
- financial markets
- interest rates and yield curves
- foreign exchange
- market risk
- asset pricing
- portfolio and risk concepts
- econometrics
- time-series analysis
- scenario analysis and stress testing

Finance theory should influence hypotheses, feature design, modelling choices and interpretation.

The project should ideally demonstrate a chain such as:

**Finance concept → hypothesis → data → model/experiment → evidence → interpretation**

---

## High-Level Research Question

The current high-level research question is:

> Can structured financial data, market information, macroeconomic conditions and unstructured corporate disclosures provide useful signals about changes in corporate financial conditions?

This is intentionally broad at the current stage.

A major early task is to define one or more precise, measurable target variables.

Potential targets may include:

- financial deterioration
- market deterioration
- corporate distress
- changes in financial condition
- carefully designed multidimensional outcomes

No target has yet been selected.

Target definition must be driven by analytical validity and data feasibility rather than by which target produces the most impressive model.

---

## Information Sets

The research programme may investigate several information channels independently and in combination.

### 1. Structured Financial Information

Potential examples include:

- revenue
- earnings
- margins
- debt
- leverage
- cash
- liquidity
- interest expense
- interest coverage
- operating cash flow
- assets and equity

### 2. Market Information

Potential examples include:

- equity prices
- returns
- volatility
- drawdowns
- trading activity
- market-relative performance
- interest rates
- foreign exchange
- commodity exposures where relevant

### 3. Macroeconomic Information

Potential examples include:

- monetary policy
- interest rates
- yield curves
- inflation
- economic activity
- exchange rates
- relevant commodity or market conditions

### 4. Unstructured Information

Potential sources include publicly available:

- annual reports
- results presentations
- company announcements
- corporate disclosures
- management commentary

Potential analytical methods include:

- NLP
- sentiment or linguistic features
- transformer models
- embeddings
- semantic similarity/change measures
- retrieval techniques
- LLM-based methods where analytically justified

---

## Core Scientific Question

A particularly interesting line of investigation is whether more sophisticated information sources provide **incremental information** beyond traditional financial analysis.

A possible experimental progression is:

**M1: Financial information**

**M2: Financial + market information**

**M3: Financial + market + macroeconomic information**

**M4: Financial + market + macroeconomic + unstructured information**

This allows the project to ask:

> Do modern machine learning and unstructured-data techniques add useful out-of-sample signal beyond conventional financial analysis?

The answer does not need to be yes.

A well-designed negative result is preferable to an impressive but poorly supported result.

---

## Modelling Philosophy

The project should not avoid sophisticated modelling merely for the sake of simplicity.

Potential techniques may include:

- regression and statistical models
- tree-based models
- gradient boosting
- survival analysis
- dimensionality reduction
- clustering
- time-series models
- Bayesian methods
- transformer models
- embeddings
- vector search
- LLMs
- retrieval-augmented generation
- optimisation

However, complexity should have an analytical purpose.

Simple methods can be valuable as baselines even when more sophisticated techniques are ultimately used.

The central question is not:

> Is the model sophisticated?

It is:

> Does the chosen method help answer the research question, and can its contribution be evaluated rigorously?

---

## Experimental Principles

The project should emphasise:

### Temporal validity

Information used to generate a prediction or signal must have been available at the point in time represented by the experiment.

Look-ahead bias must be treated as a major risk.

### Appropriate validation

Random train/test splitting may be inappropriate for temporal financial problems.

Validation design should reflect how the model would actually have been used.

### Baselines

Sophisticated methods should be compared with reasonable simpler alternatives.

### Incremental value

New information sources and modelling techniques should demonstrate whether they add value relative to existing baselines.

### Calibration

Where predicted probabilities are produced, calibration should be considered alongside ranking/discrimination metrics.

### Error analysis

Model errors and failure modes should be investigated rather than hidden behind aggregate metrics.

### Robustness

Results should be examined for temporal, sector and other relevant forms of instability where feasible.

### Reproducibility

Important experiments should be reproducible from the repository to the extent permitted by data licensing and availability.

### Negative results

Failed hypotheses and experiments may be documented when they provide useful insight.

---

## Responsible AI and Model Risk

Responsible AI and model assurance should be integrated into the work rather than added as a superficial final section.

Relevant questions may include:

- Where might the model fail?
- What assumptions does it depend on?
- Could features act as problematic proxies?
- How stable are relationships over time?
- How might data drift affect the model?
- Are explanations stable and meaningful?
- What should a decision-maker *not* infer from the model?
- What controls would be appropriate if a similar system were productionised?

The project should clearly distinguish a research prototype from a production banking system.

---

## Data Principles

Use public, appropriately licensed or synthetic data only.

Do not include:

- proprietary CBA information
- confidential information from previous employment
- customer information
- internal models
- internal code
- internal datasets
- confidential architecture or implementation details

Previous professional experience may inform general analytical judgement, but the project must stand independently on public information.

Data sources should be documented.

Raw datasets should not automatically be committed to Git if licensing, size or redistribution restrictions make that inappropriate.

---

## Engineering Principles

The project should gradually move from exploratory analysis toward reproducible code.

Likely structure:

    institutional-signals-lab/
    ├── README.md
    ├── COPILOT_CONTEXT.md
    ├── pyproject.toml
    ├── data/
    │   ├── raw/
    │   └── processed/
    ├── notebooks/
    ├── src/
    ├── tests/
    └── docs/
        ├── methodology.md
        ├── experiments.md
        └── decisions.md

Notebooks may be used for exploration and experimentation.

Reusable data preparation, feature engineering, modelling and evaluation logic should progressively move into `src/`.

Testing and software-engineering discipline should increase as components mature.

---

## AI-Assisted Development Approach

Microsoft Copilot is my primary AI collaborator.

VS Code is my primary development environment.

GitHub is the source of truth for the project and its history.

GitHub Desktop may be used for Git operations.

The intended workflow is:

**Research question → design → implementation → experiment → evaluation → critique → iteration → documentation**

AI may assist with:

- research
- architecture
- experimental design
- code generation
- code review
- statistical reasoning
- debugging
- interpretation
- documentation
- critical review

I remain responsible for technical and analytical decisions.

AI-generated code does not need to be understood line-by-line when it relies on established libraries or abstractions, but important analytical choices, assumptions, transformations and results should be understood well enough to defend.

---

## Portfolio Philosophy

This should not become a collection of disconnected notebooks designed only to demonstrate technologies.

The work should reveal how I think.

A technically sophisticated project should still make clear:

1. What problem are we investigating?
2. Why does it matter?
3. What hypothesis are we testing?
4. What information was available?
5. Why was this methodology chosen?
6. What did the experiment show?
7. What are the limitations?
8. What would we investigate next?

The desired impression is not merely:

> "He can still code."

It is closer to:

> "He is still technically strong, thinks like a data scientist, understands finance, and has added considerably broader AI, risk and systems experience."

---

## Current Project Stage

**Stage: Project initiation**

Completed:

- GitHub professional username established as `wjmeehan`
- `institutional-signals-lab` repository created
- repository cloned locally
- local development environment opened in VS Code
- `COPILOT_CONTEXT.md` created

Not yet completed:

- precise research target
- data-source selection
- data acquisition
- Python environment setup
- exploratory analysis
- experiments
- modelling
- portfolio presentation

---

## Immediate Next Step

The next task is **research problem and target definition**.

Before implementing models, investigate candidate target variables and assess each against:

1. Institutional relevance
2. Financial interpretation
3. Objective measurability
4. Availability of historical Australian data
5. Sample size/event frequency
6. susceptibility to look-ahead bias
7. suitability for out-of-time validation
8. ability to support meaningful comparison between structured, market, macro and unstructured information

After candidate targets are assessed, select an initial target and design the first experiment.

---

## Current Working Rule

Do not optimise the project for appearing sophisticated.

Do not artificially simplify it either.

Use the level of technical complexity required to investigate the question properly, and be explicit about what the evidence does and does not support.