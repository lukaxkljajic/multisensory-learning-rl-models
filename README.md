# Reinforcement-learning models of multisensory learning

Exploratory reanalysis of the behavioural data from Bedi et al. (2025), written as a mini-thesis for the TBMC5001 research project (University of Turku)

Supervisor: Henry Railo

Advisor: Antti Airola

**Report:** [report/rl-models-multisensory-learning.pdf](report/rl-models-multisensory-learning.pdf)

## Status
Exploratory and educational, not a validated model of the task. The two analyses use different model families and differ in several ways at once (see the report), so their results are not directly comparable.

## What is in this repository
| Part | What it does |
|---|---|
| `analysis1_beta_binomial/` | Stimulus-aware Beta-Binomial model with a softmax choice rule, fitted per participant (log-likelihood and BIC), compared with the original Basic/Asym/Transfer groups; parameter recovery at 4 fixed inverse temperatures |
| `analysis2_qlearning_validation/` | Stimulus-blind Q-learning with ε-greedy or softmax choice rules: parameter recovery, model recovery (including a chance model), fits to real participants, and a posterior predictive check |
| `report/` | Full write-up |

## Main findings (see the report for caveats)
- **Parameter recovery (Analysis 2):** ε-greedy exprob 0.99, softmax inverse temperature 0.92 and learning rate 0.95; ε-greedy learning rate only 0.52, so it cannot be interpreted.
- **Model recovery:** the true model was picked in 71% (ε-greedy), 93% (softmax) and 100% (chance) of simulated datasets, in a simulated stimulus-blind environment.
- **Real participants:** only 31% (ε-greedy) and 24% (softmax) beat a chance model by BIC, so neither model explains most participants. ε-greedy had the lower BIC than softmax in 61% of participants.
- **Interpretation:** a likely reason is that the Analysis 2 models ignore stimulus identity, which the task requires. This was not tested.

## Main limitations
- Analysis 2 models are stimulus-blind, and the simulator's reward rule (0.8 vs 0.2 per option) does not match the real task, so recovery results hold for the simulated environment only.
- Analysis 1 compared log-likelihood with a fixed 350-trial chance level, without a parameter penalty, so its "41 of 62 beat chance" is descriptive only. Its parameter recovery used four fixed values.
- The preprocessed file used in Analysis 1 (`model_ready_data.csv`) could no longer be recovered, so Analysis 1 could not be rerun with BIC.

## Data
Participant data are **not** included. They come from the authors' public repository: https://github.com/ruffgroup/multlearn. Download them and put them in the folder expected by the notebooks.

## Reference
Bedi, S., Casimiro, E., de Hollander, G., Raduner, N., Helmchen, F., Brem, S., Konovalov, A., & Ruff, C. C. (2025). Separable neurocomputational mechanisms underlying multisensory learning. bioRxiv. https://doi.org/10.1101/2025.11.18.688925

## Contact
Luka Kljajić, MSc Human Neuroscience, University of Turku

Correspondence: luka.l.kljajic@utu.fi
