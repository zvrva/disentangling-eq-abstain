# Policies

## Existing and Literature-Inspired Policies

| Policy | Abstain | Equivalent | Source |
|---|---|---|---|
| Abstain = tie | Treated as tie | Treated as tie | Standard A/B/Tie baseline |
| Drop Abstain | Dropped | Treated as tie | Common baseline |
| λ-weighted tie | Treated as tie with weight λ, selected on validation | Treated as tie | Weighted-tie baseline |
| IPW | Dropped; retained comparisons reweighted by estimated observation propensity using category and model pair | Treated as tie | Inverse Probability Weighting |
| Human re-query | 20% of Abstain judgments receive a simulated human re-query using existing annotations, weighted by 1/ρ | Treated as tie | Selective evaluation / human-in-the-loop |
| Flip = tie (MT-Bench) | Dropped | Treated as tie; A/B disagreement across answer orders becomes tie | [Zheng et al., 2023](https://arxiv.org/abs/2306.05685) |
| Eq: half point | Dropped | Half a win assigned to each model | Elo-style ties |
| Eq: drop ties | Dropped | Dropped | Bradley–Terry without ties |
| Soft labels | Abstain probability mass excluded; remaining probabilities renormalized | p(A), p(B), p(Eq) used as soft outcomes | Inspired by [Soft-Elo / Conformal Elo, 2026](https://arxiv.org/abs/2606.13221) |
| Balanced position | Dropped if the averaged argmax is Abstain | Probabilities averaged across both answer orders, followed by argmax | Inspired by [Wang et al., 2024](https://aclanthology.org/2024.acl-long.511/) and [TrustJudge, 2025](https://arxiv.org/abs/2509.21117) |

## Proposed Policies

| Policy | Idea |
|---|---|
| Split Abstain | Abstain is treated as a tie weighted by q(category), the smoothed human-tie share among judge Abstains estimated on J_cal. |
| Flip = Abstain | A/B disagreement across answer orders is interpreted as judge uncertainty: the comparison is dropped rather than converted to tie. Original Abstains are also dropped. |
| Split Equivalent | Equivalent is split into a tie with weight q_E(category), estimated on J_cal, and soft A/B preferences weighted by 1 − q_E(category). The A/B proportions are computed from p(A)/(p(A)+p(B)) and averaged over both orders. |
| Hidden preference | Equivalent is treated entirely as a soft A/B preference using p(A)/(p(A)+p(B)) averaged over both orders, without assigning tie mass. |
| Uncertain = tie | A/B judgments with a small normalized margin \|p(A) − p(B)\| / (p(A) + p(B)) are converted to ties. The threshold is selected on validation by Pearson correlation with the human ranking. Related to tolerance-based judging in [TrustJudge, 2025](https://arxiv.org/abs/2509.21117). |
| Position correction | The mean first-position log-probability shift is estimated on J_cal and removed from the A/B log-probability difference before argmax. Related to calibration ideas in [Zhao et al., 2021](https://proceedings.mlr.press/v139/zhao21c.html). |