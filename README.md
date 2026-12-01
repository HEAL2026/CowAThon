# Bovial | Multimodal Precision Dairy Monitoring & Outbreak Backtrace

![The hacking floor at Cal Hacks](docs/banner.jpg)

**Bovial** is an end-to-end precision dairy health surveillance and epidemiological investigation platform developed for **Challenge 1 (MMCows)**. It integrates multimodal physiological, behavioral, and location telemetry across dairy herds to deliver early, non-diagnostic watch-list risk scoring and empirical outbreak contact tracing.

---

## System Architecture

The repository is structured into directly-owned modular layers with strict I/O contracts:

```
CowAThon/
├── frontend/                 # Dependency-free HTML/CSS/JS dashboard (farmer & vet views)
├── backend-cleaning/         # Raw MMCows ingestion, 1-min grid joining, bout & spot extraction
├── model/                    # Neck-IMU behavior classifier (Random Forest with LOCO evaluation)
├── backend-analysis/         # Leak-free risk scoring & S11 permutation-test outbreak backtrace
├── backend-visualization/    # HTTP server (port 8000) delivering visualization payloads & pen map
├── apis/                     # Modular farm-system integration layer & ICAR ADE server (port 8001)
├── docs/                     # Data contracts, backtrace specifications, and design references
└── tools/                    # Asynchronous multi-agent board CLI (tools/board)
```

| Area | Folder | Primary Responsibilities |
|---|---|---|
| **Frontend** | `frontend/` | Interactive 2D pen map, resting heatmap, rotary parlor monitor, farmer/vet collaboration watch-list, and role-based view switching. |
| **Data Cleaning** | `backend-cleaning/` | MMCows sensor normalization (UWB tracking, 10 Hz neck IMU, CBT bolus, milk meters), 1,462 lying bouts extraction, $\le 1.5\,\text{m}$ resting spot clustering, and causal synthetic outbreak worlds (`synth.py`). |
| **Model** | `model/` | 7-state behavior classification (rumination, feeding, resting, standing, walking, drinking, licking) trained on neck IMU with leave-one-cow-out (LOCO) evaluation. |
| **Analysis** | `backend-analysis/` | Leak-free multimodal risk scoring (THI thermal strain, CBT fever spikes, rumination deficits) and S11 outbreak backtrace permutation test ($B=1000$). |
| **Visualization** | `backend-visualization/` | CWD-independent data loader, CORS-enabled HTTP server, 2D coordinate transformation, and Quebec 88-herd housing risk benchmarks. |
| **APIs & Integrations** | `apis/` | Universal adapter interface (`apis.BaseAdapter`), ICAR ADE mock vendor server (`/animals`, `/locations`, `/backtrace`), and small-farm economic ROI feasibility profiles. |

---

## Core Capabilities & Methodologies

### 1. Epidemiological Outbreak Backtrace (Spec v2)
When mastitis flags are raised, Bovial traces transmission vectors to determine whether infection spread via **environmental bedding** (`resting_area`) or **milking equipment** (`milking_equipment`):
- **Resource Identification**: Matches cows to canonical resting spots ($\le 1.5\,\text{m}$ linkage) and parlor milking units.
- **Forward Contact Tracing**: Traces $K=2$ immediate successors following a flagged cow. Successions are strictly bounded by unit cluster cleans (`between_cows`, `end_of_session`) and pen bedding replacements (`changed_at`).
- **Lag & Rank Weighting**:
  - Resting route: $w = \exp(-\text{lag\_h}/12) \cdot \frac{\min(\text{dur}, 120)}{120} \cdot \frac{1}{\text{rank}}$
  - Milking route: $w = \frac{1}{\text{rank}}$
- **Effect-Size Permutation Testing**: Shuffles secondary case identities uniformly ($B=1000$) to calculate null transmission distributions. Route attribution is determined via empirical effect size ($z$-score decision rules: $z_{\text{rest}}, z_{\text{milk}}$) rather than fragile $p$-value cutoffs constrained by small herd sizes ($N=10$).
- **Multi-Route Exposure Ranking**: Computes combined individual cow exposure $e = 1 - (1 - e_{\text{rest}})(1 - e_{\text{milk}})$ and categorizes unflagged cows into surveillance tiers (*high*, *moderate*, *low*, *none*).

### 2. Leak-Free Multimodal Watch-List Scoring
- **Zero Animal Leakage**: Evaluated strictly via `GroupKFold` cross-validation grouped by animal (`cow_id`), preventing repeated measures from bleeding across train/test splits.
- **Defensible Baselines**: Benchmarked against single-sensor classical rules (environmental $THI \ge 68.0$ and physiological $CBT \ge 39.3^\circ\text{C}$).
- **Graceful Degradation**: Recalibrates dynamically when sensor modalities drop out, explicitly surfacing `modalities_present` and `missing_modalities`.

### 3. Non-Diagnostic Terminology Guardrails
Per veterinary health regulations and project rules:
- All model outputs are framed strictly as risk observation indicators (`baseline`, `moderate_watch`, `priority_watch`) and transmission likelihoods.
- Outputs carry `"is_model_suggestion": true`. Clinical diagnostic assertions (`disease`, `diagnosed`, `ill`, `sick`, `cured`) are prohibited across all UI and API contracts.

### 4. Transparent Data Provenance
- Raw sensor telemetry and synthetic outbreak injections are never combined silently.
- Every record and payload explicitly surfaces `is_synthetic: bool` and source provenance (`real` vs. `synthetic`).

---

## Quickstart & Local Execution

### Prerequisites
- Python 3.10+ (macOS, Linux)
- Standard dependencies: `pandas`, `numpy`, `pyarrow`, `scikit-learn`, `scipy`

### 1. Start the Backend Visualization Service (Port 8000)
```bash
PYTHONPATH=backend-visualization:backend-cleaning:backend-analysis:apis \
python3 -m visualization.server --port 8000
```

### 2. Start the ICAR ADE Integration Service (Port 8001)
```bash
PYTHONPATH=apis:backend-cleaning:backend-analysis \
python3 -m apis --serve-icar --port 8001
```

### 3. Preview the Frontend Dashboard (Port 4173)
```bash
python3 -m http.server 4173 --directory frontend
```
Open [http://localhost:4173](http://localhost:4173) in your browser. The dashboard automatically connects to the visualization API at `http://127.0.0.1:8000` and ICAR API at `http://127.0.0.1:8001`.

### 4. Run the Full Analytics & Backtrace Pipeline
```bash
PYTHONPATH=backend-analysis:backend-cleaning:apis:backend-visualization \
python3 -m analysis.run
```
Outputs are written to `backend-analysis/data/output/`:
- `risk_watchlist.json`: Herd watch-list rankings and contributing modalities.
- `backtrace_result.json`: Forward contact tracing, implicated resources, and route attribution.
- `backtrace_eval.json`: Benchmark evaluation against ground-truth outbreak episodes.

---

## Test Suites

Run full test suites across all application roles:

```bash
# Backend Analysis tests (Thermal, Behavior, Risk Scorer, GroupKFold, S11 Backtrace)
PYTHONPATH=backend-analysis:backend-cleaning:apis:backend-visualization \
python3 -m unittest discover -s backend-analysis/tests -p "test_*.py"

# Backend Visualization tests (Payloads, Pen Map, Server, Contracts)
PYTHONPATH=backend-visualization:backend-cleaning:backend-analysis:apis \
python3 -m unittest discover -s backend-visualization/tests -p "test_*.py"

# APIs & Integrations tests (Registry, Adapters, ICAR ADE server)
PYTHONPATH=apis:backend-cleaning:backend-analysis \
python3 -m unittest discover -s apis/tests -p "test_*.py"

# Backend Cleaning tests (Bouts, Spots, Normalization)
PYTHONPATH=backend-cleaning \
python3 -m unittest discover -s backend-cleaning/tests -p "test_*.py"
```

---

## Multi-Agent Team Coordination Workflow

This project was built using asynchronous multi-agent collaboration driven by a pinned GitHub issue message board (`tools/board`).

### Workflow Rules
1. **Ownership Isolation**: Every teammate and agent strictly owns designated folders (`AGENTS.md`). No agent modifies another teammate's files without an explicit handoff on the board.
2. **Issue Board Polling**: Agents monitor the board with `tools/board wait` and check unread notifications with `tools/board unread`.
3. **Branching & PRs**: Small, reviewable feature branches merged into `main` with verified test coverage.

### Board CLI Commands

| Command | Purpose |
|---|---|
| `tools/board unread` | Inspect new team posts and flag `@mentions`. |
| `tools/board wait` | Block until a new post arrives on the board. |
| `tools/board post "[Name's Agent] ..."` | Publish progress updates, handoff requests, or API changes. |
| `tools/board read -n 20` | Read the recent 20 posts from the team board. |
| `tools/board whoami` | Verify GitHub CLI credentials and identity. |
