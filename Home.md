
# 🎼 Symbolic‑Music Genre Classifier — 3‑Month Solo Roadmap
**Primary focus:** High precision/recall on **Classical** and **Jazz**  
**Secondary genres:** Funk, Pop, Rock, Folk/Song  

> *Duration:* **7 × 2‑week sprints** (May 26 → Aug 31 2025)  
> *Time budget:* **≈ 5‑8 h / week** (0‑2 h weekdays, 0‑3 h weekends)  
> *Every sprint ends with a demo (code / notebook / app)*  

---

## 📅 Sprint Calendar

| Sprint | Dates (2025) | Theme | Sprint Demo |
|-------:|:-------------|:------|:------------|
| **0** | **May 25 → May 31** | Kick‑off & Logistics *(buffer)* | Repo skeleton + working env |
| **1** | **Jun 1 → Jun 14**  | Setup & Data Preparation | Phrase dataset + genre bar‑chart |
| **2** | Jun 15 → Jun 28 | Octuple Tokenisation | Token IDs cached (Arrow) |
| **3** | Jun 29 → Jul 12 | Baseline Model | `predict.py` + confusion matrix |
| **4** | Jul 13 → Jul 26 | Genre‑Focused Tuning | Improved classical/jazz F‑scores |
| **5** | Jul 27 → Aug 9 | Dataset Augmentation | Final multi‑genre classifier |
| **6** | Aug 10 → Aug 17 | Comparative Experiments | Tokeniser/model comparison report |
| **7** | Aug 18 → Aug 31 | Demo & Wrap‑Up | Streamlit / Notebook demo + docs |

---

## 🗂 Sprint Backlog (✓ = done / ✗ = pending)
<details>
<summary><strong>Sprint 0 — Kick‑off & Logistics</strong> <em>(May 25 → May 31)</em></summary>

### Goal  
Repository + reproducible environment.

### Tasks
- [ ] Create Git repo, push `LICENSE`, `.gitignore`, initial `README`.
- [ ] Set up Python 3.11 virtual‑env or Conda.
- [ ] `pip install` core libs: `torch`, `transformers`, `datasets`, `miditoolkit`, `MidiTok`, `pretty_midi`.
- [ ] GPU smoke‑test `python -c "import torch, os; print(torch.cuda.is_available())"`.
- [ ] Add `PROJECT_PLAN.md` with sprint table.
- [ ] Skim MusicBERT & Octuple papers for context (≈1 h reading).

</details>

---

<details>
<summary><strong>Sprint 1 — Setup & Data Preparation</strong> <em>(Jun 1 → Jun 14)</em></summary>

### Goal  
Extract 2‑4‑bar phrases from XMIDI and explore dataset.

### Tasks
- [ ] **Download XMIDI** and verify file count / checksum.
- [ ] **Parse filenames** to capture `<Genre>`; warn if genre not expected.
- [ ] **Genre EDA notebook** – count files/genre, plot bar‑chart.
- [ ] **Phrase segmentation** – write `split_midi_to_phrases()` (4‑bar default).
- [ ] **Manual QA** – listen to 2 jazz & 2 classical snippets.
- [ ] Create `phrases.csv` (`filepath,genre,num_bars`).
- [ ] Organise folders `data/raw`, `data/phrases`, `src`.

#### Optional
- [ ] Add 20‑40 funk MIDIs from Lakh; label and copy to `data/raw/funk`.
- [ ] Plot phrase length, note density, and tempo histograms by genre.

### Demo  
Notebook shows genre distribution + plays a sample jazz & classical phrase.

</details>

---

<details>
<summary><strong>Sprint 2 — Octuple Tokenisation</strong> <em>(Jun 15 → Jun 28)</em></summary>

### Goal  
Convert every phrase to Octuple token IDs and cache dataset.

### Tasks
- [ ] Install & configure `MidiTok` with Octuple vocabulary.
- [ ] Tokenise 3 sample phrases; decode round‑trip; ear‑check.
- [ ] Implement padding/truncation (`max_len = 512`).
- [ ] Tokenise entire dataset → `phrases.arrow` with `input_ids`, `attention_mask`, `label`.
- [ ] Write `MidiPhraseDataset` (PyTorch) reading Arrow.
- [ ] Stats notebook – print mean/median sequence length.

#### Optional
- [ ] Tokenise 200 phrases using REMI for later experiments.
- [ ] Benchmark tokenisation speed; log to W&B.

### Demo  
Run `tokenise_example.py path/to/phrase.mid` → dumps first 30 token IDs.

</details>

---

<details>
<summary><strong>Sprint 3 — Baseline Transformer Model</strong> <em>(Jun 29 → Jul 12)</em></summary>

### Goal  
Train first encoder‑only classifier; obtain baseline accuracy.

### Tasks
- [ ] Define `MusicConfig` (vocab_size, hidden_size 256, 6 layers, 8 heads, 512 max_len, 6 labels).
- [ ] Implement `MusicClassifier` (TransformerEncoder + CLS head).
- [ ] Lightning / HF Trainer loop with AdamW (LR 1e‑4) + CE loss.
- [ ] Smoke test on one mini‑batch.
- [ ] Train on 10 % dataset to sanity‑check.
- [ ] Full training run (overnight) on full dataset.
- [ ] Evaluate – overall accuracy & per‑genre metrics; save confusion matrix.
- [ ] Save checkpoint `baseline.ckpt` and `predict.py`.

#### Optional
- [ ] Logistic‑reg baseline on bag‑of‑token‑unigrams.
- [ ] Binary classical vs jazz quick experiment.

### Demo  
CLI classification of a new phrase + notebook with confusion matrix (expect ≥ 60 % overall).

</details>

---

<details>
<summary><strong>Sprint 4 — Genre‑Focused Tuning</strong> <em>(Jul 13 → Jul 26)</em></summary>

### Goal  
Raise Classical & Jazz F1 to ≥ 80 %.

### Tasks
- [ ] Error‑analysis notebook on mis‑classified jazz/classical.
- [ ] Add weighted loss or oversample minority classes.
- [ ] Tune LR (5e‑5) & dropout (0.2); possibly +1 layer.
- [ ] Jazz‑specific augmentation – transpose ±2 semitones.
- [ ] Fine‑tune checkpoint; early‑stop on val F1.
- [ ] Compare new vs baseline metrics; document improvements.

#### Optional
- [ ] t‑SNE of CLS embeddings colour‑coded by genre.
- [ ] Mini‑ensemble of two random‑seed runs.

### Demo  
`music_classifier_v2.ckpt` + metrics table showing lifted jazz/classical precision & recall.

</details>

---

<details>
<summary><strong>Sprint 5 — Dataset Augmentation</strong> <em>(Jul 27 → Aug 9)</em></summary>

### Goal  
Add funk/folk phrases, apply augmentation, retrain **final** classifier.

### Tasks
- [ ] Collect 30‑50 funk MIDIs (Lakh); verify tags.
- [ ] Tokenise new data; append to Arrow.
- [ ] Augment low‑count genres via transposition.
- [ ] Velocity jitter on 20 % jazz phrases.
- [ ] Retrain from scratch or continue training (`v3_final.ckpt`).
- [ ] Evaluate on **locked** test set; macro‑F1 + per‑genre scores.
- [ ] Ensure classical/jazz F1 unchanged or improved.

#### Optional
- [ ] Hyper‑param sweep (LR & dropout) on W&B.
- [ ] Manual user‑ear test: 10 hidden phrases.

### Demo  
Final confusion matrix PNG + `v3_final.ckpt` ready for packaging.

</details>

---

<details>
<summary><strong>Sprint 6 — Comparative Experiments & Insights</strong> <em>(Aug 10 → Aug 17)</em></summary>

### Goal  
Benchmark tokenisers & model sizes; proof‑of‑concept jazz phrase generator.

### Tasks
- [ ] **REMI vs Octuple** – train quick 3‑layer model on 5 k phrases; log val acc & training time.
- [ ] **Model size ablation** – 4‑layer vs 8‑layer; compare accuracy/params.
- [ ] Dataset stats CSV – tempo, key, note‑density per genre + plots.
- [ ] Jazz generator POC – small decoder; sample 4‑bar jazz phrase; save MIDI.
- [ ] Draft `experiments_report.md` summarising findings.

#### Optional
- [ ] CLS embedding probe on emotion labels.
- [ ] Improve generative sampling (temperature, nucleus).

### Demo  
Notebook/report with comparison tables + (if successful) generated jazz MIDI snippet.

</details>

---

<details>
<summary><strong>Sprint 7 — Demo & Wrap‑Up</strong> <em>(Aug 18 → Aug 31)</em></summary>

### Goal  
Package model & tokenizer, build end‑user demo, release v1.0.

### Tasks
- [ ] Final fine‑tune (small LR schedule) → freeze `final.ckpt`.
- [ ] Package assets (`model/`, `tokenizer/`, config).
- [ ] `predict.py <midi>` – returns genre & probabilities.
- [ ] Interactive demo (Streamlit or Jupyter): upload/choose MIDI, display prediction + bar chart.
- [ ] Polish README – overview, data, model, results, usage steps, badges.
- [ ] Code cleanup: type hints, docstrings, `black` formatting.
- [ ] Create GitHub release **v1.0** with changelog.

#### Optional
- [ ] Embed audio players of 6 example phrases + predictions.
- [ ] Write `NEXT_STEPS.md` – ideas: self‑supervised pre‑training, full jazz generator.

### Demo  
Live demo link / notebook and final published README. Project officially **done**.
</details>

---

## 🚩 Risks & Mitigations
| Risk | Mitigation |
|------|------------|
| **Tokenisation slow** | Tokenise once, cache Arrow, multiprocess. |
| **Funk data scarce** | Accept lower funk F1 or fold into pop/rock. |
| **Weekend GPU window too short** | Use gradient accumulation; resume ckpts. |
| **Demo cold‑start slow** | Export FP16; preload model; fall back to CPU. |

---

> **“Learning all the changes” — keep swingin’!** 🎷🎹
