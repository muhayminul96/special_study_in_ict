# Assignment 3: Zero-Knowledge Proofs & Oblivious Transfer in Federated Learning
**PTB-XL 12-lead ECG (multi-label, 5 superclasses) · CNN–BiGRU with attention · 5 site-based hospitals** (extends Assignment 2)

This repository contains a federated-learning prototype in which five hospitals, defined by PTB-XL's real recording sites, train a multi-label ECG diagnosis model for NORM, MI, STTC, CD and HYP. It adds:

1. **A layer-wise zero-knowledge norm proof.** One proof shows that *each* parameter group of the update (CNN encoder, BiGRU, attention + output head) respects its own norm bound. The server checks it with a **batched verifier** and never sees the update.
2. **Naor–Pinkas 1-out-of-N oblivious transfer.** It is built from ⌈log₂N⌉ Bellare–Micali 1-out-of-2 base OTs and delivers zero-sum aggregation masks, so the server learns only the **sum** of the updates.

It also evaluates a **stealth attack**. A hospital trains with NORM↔MI labels swapped, then pushes its whole update into the 774-parameter classifier head while keeping the *global* norm inside the bound. A single global norm proof cannot catch this attack; the per-layer proof can.

Every cryptographic primitive is implemented from scratch over a 2048-bit Schnorr group, with `gmpy2` acceleration when it is available. The code is written to be read, not deployed: it is a prototype and has not been audited.

## Repository layout
```
Assignment_3_ZKP_OT_FL_PTBXL.ipynb    # data → Phase A (ZKP) → Phase B (OT) → Phase C (FL) → results
README.md
results/                              # created by the notebook: CSV tables, summary.json, README_tables.md
  figures/                            # A1–A2 (ZKP), B1–B2 (OT), C1–C5 (FL)
```

## Reproduction (Google Colab)
1. Open the notebook in Colab and select **Runtime → Change runtime type → T4 GPU**.
2. Run **Runtime → Run all**.
   * The first cell installs `wfdb` and `gmpy2` if they are missing.
   * PTB-XL 1.0.3 (~1.8 GB zip) downloads from PhysioNet's open S3 mirror into `ptbxl/`. Only the 100 Hz records are extracted.
   * The signals are cached as `ptbxl/ptbxl_100hz_signals.npz` (~1 GB).
   * If you change `Config.data_root` to a Google Drive folder, the data persists across sessions and is not downloaded again.
3. Expect roughly **60–80 min** on a free T4: the download plus 6 federated runs × 15 rounds × 2 local epochs. Keep the tab active so Colab does not disconnect.
4. The last cell writes the metrics tables to `results/README_tables.md` and bundles all figures and CSVs into `results.zip`.

For a quick smoke test, set `quick: bool = True` in `Config` (2 rounds, 1 local epoch). The seed is fixed (`seed=7`).

## Protocol design

### Phase A: layer-wise ZK norm proof with batched verification
For each group `g ∈ {encoder (33.6k params), gru (49.9k), head (774)}`:
1. **Commit, then challenge.** The hospital sends `h_k = H(upload)`. The server then derives `σ = H(round ‖ model ‖ h_1..h_K)` and expands it into one Rademacher matrix per group, `A_g ∈ {±1}^{32×d_g}`.
2. **Sketch.** `y^(g) = A_g·u^(g)`, where `u = round(2¹⁶Δ)`. Each `y_j` and `y_j²` is committed with Pedersen, and a Σ-protocol proves the square relation.
3. **Per-group range proof.** `T_g − Σ_{j∈g} y_j² ∈ [0, 2^{L_g})`, with `T_g = γ·k_g·(C_g·2¹⁶)²` and `γ = 2.5`. It uses bit decomposition and CDS OR-proofs.
4. **One Fiat–Shamir challenge** covers every statement. Its context is the round, the hospital, `h_k` and `σ`, which rules out replay. A **Schnorr signature** authenticates the submission.

**Batched verification.** The prover also sends the first messages `(T₁, T₂, R₀, R₁)`. The verifier then folds all equations of one kind into a single equation, using random 64-bit weights `ρ`. For the first square-proof equation this is:

`g^{Σρz₁} h^{Σρz₂} = ∏T₁^ρ · (∏Cy^ρ)^e`

This is the small-exponent batch test of Bellare, Garay and Rabin: if any single equation is false, the batch fails except with probability ≤ 2⁻⁶⁴. Verification is about **2× faster**, at the cost of a proof about 2× larger. The notebook (§A.2) checks that the naive and batched verifiers agree on every forged case.

**Binding the sketch to the update:**
* **ZKP mode.** The hospital opens `r_j`, and the server checks `Cy_j = g^{(A u)_j}h^{r_j}` for each hospital and each group.
* **ZKP+OT mode.** The check runs homomorphically on the masked aggregate.

### Phase B: Naor–Pinkas 1-out-of-N OT
**Base OT, 1-out-of-2 (Bellare–Micali):**
* The sender publishes `C`, hashed into the group, so its discrete log is unknown.
* The receiver, with choice bit `σ`, sends `PK₀`, where `PK_σ = g^k` and `PK_{1−σ} = C/PK_σ`.
* The sender encrypts `m_j` under `H(PK_j^{r_j})` and sends `g^{r_j}` with each ciphertext.
* **Receiver privacy:** `PK₀` is uniform for either `σ`.
* **Sender privacy:** opening both messages would require `log_g C`.

**1-out-of-N:**
* The sender draws key pairs `(K_j⁰, K_j¹)` for `j = 1..⌈log₂N⌉` and publishes `E_i = m_i ⊕ ⨁_j F(K_j^{i_j}, i)`, each with a MAC.
* The receiver obtains `K_j^{c_j}` through the base OTs and can open only `E_c`.
* The public-key cost is O(log N). The notebook compares it with direct Chou–Orlandi 1-of-N, which costs O(N), for N = 2…1024 (§B.4).

**Masks:**
* A non-colluding mask dealer serves the telescoping zero-sum masks `m_j = PRG(s_j) − PRG(s_{j+1})` through this OT.
* Hospital *k* takes slot `π(k)`, where `π` is known only to the hospitals.
* The server sees only `n_k u_k + m_{π(k)}`, and the masks cancel in the sum.

### Phase C: systems compared
| System | Server sees updates | Validity check |
|---|---|---|
| Plain FedAvg | yes | none |
| FedAvg + ZKP | yes | layer-wise ZK proof + per-hospital binding |
| FedAvg + ZKP + OT | **no** (sum only) | layer-wise ZK proof + aggregate binding |
| *Ablation:* FedAvg + ZKP, global bound | yes | single global norm proof |

**Threat model in the experiments:**
* **Hospital 1 (boost):** sends its update ×10, a model-replacement attack.
* **Hospital 3 (stealth_head):** NORM↔MI label swap, head-only update, with global norm `1.2·C`.

The per-group bounds `C_g` are the median honest per-group norms from the clean Plain-FedAvg pilot run. They are public and fixed before the secure runs.

## Security assumptions
* **Cryptographic hardness.** DL and CDH are hard in the 2048-bit Schnorr group with a 256-bit prime-order subgroup. The parameters come from a public seed, and `log_g h` and `log_g C` are unknown because both are hashed into the group. Hash functions are modelled as random oracles.
* **Parties.** The aggregator and the mask dealer are honest-but-curious and **do not collude**. Hospitals may be Byzantine with respect to integrity. A PKI holds the hospitals' keys and sample counts.
* **Scope of the proof.** The ZKP proves **per-group norm bounds only**. A malicious update that stays inside every `C_g` still passes, although its influence is capped.
* **Accountability gap in ZKP+OT mode.** A sketch lie is detected and the round aborted, but the liar cannot be named. ZKP-only mode can attribute cheaters, at the price of the server seeing every update.

## Results
Metrics are computed on PTB-XL fold 10 (patient-disjoint) at a 0.5 threshold.

| System | Subset Acc | Prec (macro) | Rec (macro) | F1 (macro) | F1 (wtd) | ROC-AUC | MI recall | ZKP prove s | ZKP verify s/round | OT KB | Malicious rejection |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Plain FedAvg (clean) | | | | | | | | – | – | – | – |
| Plain FedAvg (attack) | | | | | | | | – | – | – | 0 % |
| FedAvg+ZKP (attack) | | | | | | | | | | – | |
| FedAvg+ZKP+OT (attack) | | | | | | | | | | | |
| FedAvg+ZKP global-bound (attack) | | | | | | | | | | – | |
| FedAvg+ZKP+OT (clean) | | | | | | | | | | | – |

**Figures (`results/figures/`):**
* `A1_stealth_global_vs_layerwise.png`: why per-layer bounds are needed.
* `A2_zkp_cost.png`: prove time, naive vs. batched verify time, and proof size.
* `B1_ot_sender_privacy.png`: decryption matrix.
* `B2_ot_cost_vs_N.png`: Naor–Pinkas vs. direct OT.
* `C1_learning_curves.png`: AUC, macro-F1 and MI recall per round.
* `C2_per_class.png`
* `C3_rejection_map.png`
* `C4_overhead.png`
* `C5_final_comparison.png`

## Limitations
* The defence only bounds norms. Robust aggregation over masked updates would need heavier MPC.
* Big-integer cryptography in pure Python is slow. Elliptic curves with Bulletproofs would shrink proofs from about 200 KB to a few KB.
* There are only 5 hospitals, each round uses full participation, and results come from a single seed.
