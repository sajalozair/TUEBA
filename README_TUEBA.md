# TUEBA: Transaction and User/Entity Behaviour Analytics for Banking Fraud Detection

**A Behavioral Analytics Framework Using AI and TUEBA for Banking Fraud Detection**

This repository accompanies a research study that investigates whether historical sender- and recipient-level behavioural information can improve machine-learning-based banking fraud detection when combined with conventional transaction attributes.

**Authors**
- Muhammad Asim
- Zunera Jalil
- Sajal Ozair

**Affiliation:** National Cyber Security Academy (NCSA), Department of Cyber Security, Air University, Islamabad, Pakistan.

**Target journal:** *Digital Finance* (Springer Nature)

---

## 1. Project overview

The study develops and evaluates a combined transaction and User and Entity Behaviour Analytics (UEBA) feature representation, referred to as **TUEBA**. TUEBA is a feature representation rather than a separate classification algorithm.

The central idea is to assess a transaction using both:
- attributes of the current transaction; and
- historical behavioural summaries of the sending and receiving accounts, calculated from transactions that occurred before the transaction being assessed.

The experiments compare transaction-only features with behavioural and combined feature representations using chronological validation.

## 2. Research objectives

The study aims to:

1. Combine conventional transaction attributes with historical sender and recipient behavioural features for supervised fraud detection.
2. Compare Logistic Regression, Random Forest and XGBoost under chronological validation and fixed alert-budget evaluation.
3. Examine the contribution of sender- and recipient-history features and interpret model behaviour using explainable AI techniques.

## 3. Dataset

The experiments use a **PaySim-derived synthetic mobile-money transaction dataset**.

The processed dataset described in the manuscript contains:
- 6,362,620 transaction records;
- 45 columns after behavioural feature construction;
- a binary fraud target (`isFraud`); and
- a time-step variable (`step`) used to construct chronological partitions.

The dataset is synthetic. Results should therefore not be interpreted as evidence of performance on live banking transactions or real customer accounts.

### Data access and usage

The dataset itself is not included in this repository at present. Obtain it from its authorised source and follow the source's terms of use. Do not upload confidential, personally identifiable, or otherwise restricted banking data.

## 4. TUEBA feature representation

The combined representation contains **25 predictors**:

| Feature group | Number of features | Description |
|---|---:|---|
| Transaction-level | 7 | Transaction amount and transaction-type indicators |
| Sender history | 8 | Previous sender activity, transaction counts and amount summaries over historical windows |
| Recipient history | 8 | Previous recipient activity and transaction amount summaries |
| Cold-start indicators | 2 | Indicators for sender or recipient accounts without available history |
| **Total** | **25** | Transaction-level and historical UEBA features |

Historical aggregates are intended to use activity preceding the current transaction. The current transaction is excluded from its own historical summaries. Direct sender and recipient identifiers are not used as model predictors.

## 5. Models and experimental design

The manuscript evaluates three supervised learning algorithms:

- Logistic Regression
- Random Forest
- XGBoost

The principal comparison considers transaction-only and combined transaction-plus-UEBA representations. UEBA-only Logistic Regression is also used as a reference configuration in the model comparison described in the manuscript.

### Chronological validation

The study uses four expanding chronological validation folds. Training observations precede their corresponding validation intervals. Validation observations are retained at their natural class distribution.

To manage class imbalance during training, all fraudulent training observations are retained and a deterministic sample of legitimate training observations is used. The principal training configuration uses approximately 5% of legitimate observations; a sampling-sensitivity experiment considers a larger sample.

Preprocessing is fitted within each training fold. Numerical missing values are handled using median imputation. Logistic Regression also uses feature scaling. Class weighting is used for Logistic Regression and Random Forest, while XGBoost uses a positive-class weight based on the training-fold class distribution.

## 6. Evaluation and interpretation

The study reports ranking and alert-prioritisation measures, including:

- Average Precision (AP);
- Receiver Operating Characteristic Area Under the Curve (ROC-AUC);
- precision at fixed alert budgets; and
- recall at fixed alert budgets.

Alert-budget analyses consider selected budgets, including 0.5%, 1% and 2%.

Feature contribution and model behaviour are examined through:
- feature-group ablation;
- SHapley Additive exPlanations (SHAP); and
- Accumulated Local Effects (ALE).

Additional diagnostics investigate selected transaction patterns that may be associated with the PaySim simulation process.

**Evaluation caveat:** The final transaction period is also used for subgroup and diagnostic analyses. As stated in the manuscript, it should not be described as a completely untouched test set.

## 7. Repository structure

The manuscript archive currently contains the paper source and its visual assets. The expected structure is:

```text
TUEBA/
├── README.md
├── main.tex
├── sn-jnl.cls
├── cas-refs.bib
├── GRAPHS/
│   ├── figure1.png
│   ├── figure2.png
│   └── ...
└── FIGURES/
    ├── Figure 1.png
    ├── Figure 2.png
    └── ...
```

The LaTeX manuscript uses the Springer Nature `sn-jnl` document class. The bibliography and figure files are required to compile the manuscript.

**Important:** The manuscript ZIP reviewed for this README contains LaTeX source, bibliography and figure assets; it does not contain the Python implementation, trained model files, or the PaySim dataset. Add the actual experiment scripts and a dependency file (for example, `requirements.txt`) before presenting this repository as a fully reproducible code release. Do not add placeholder commands or claim that code is available when it has not been uploaded.

## 8. Manuscript compilation

To compile the manuscript:

1. Open the project in Overleaf or a local LaTeX environment.
2. Ensure `main.tex`, `sn-jnl.cls`, the bibliography file and all referenced figure files are in the expected locations.
3. Select `main.tex` as the main document.
4. Compile using pdfLaTeX and run the bibliography/LaTeX passes required by the editor.

The Springer Nature class and journal-specific formatting requirements should be checked against the current *Digital Finance* submission guidelines before submission.

## 9. Reproducibility checklist

Before treating this repository as a complete research-code release, add and document:

- [ ] Data source, access instructions and applicable usage terms.
- [ ] Data preprocessing and historical-feature construction scripts.
- [ ] Chronological split and fold-generation scripts.
- [ ] Model training and evaluation scripts.
- [ ] SHAP, ALE and diagnostic-analysis scripts.
- [ ] Exact software and package versions in `requirements.txt` or an environment file.
- [ ] Random seeds and experiment configuration.
- [ ] Instructions for regenerating tables and figures.
- [ ] Any restrictions on redistribution of datasets or generated artifacts.

## 10. Scope and limitations

The experiments are based on synthetic PaySim-derived data and transaction-level attributes with historical sender/recipient behavioural summaries. They do not establish operational performance on real banking records, production deployment readiness, or generalisability to all financial institutions and payment channels. Findings should be interpreted within the dataset and experimental design described in the manuscript.

## 11. Contact

For correspondence about the research, contact:

**Muhammad Asim**  
National Cyber Security Academy (NCSA), Department of Cyber Security, Air University, Islamabad, Pakistan  
Email: 232882@students.au.edu.pk

---

*This repository documentation describes the research manuscript and the contents of the manuscript archive. Update it when implementation code, environment specifications, and permitted data-access instructions are added.*
