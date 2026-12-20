# Ahlquist, In Vivo

An interactive cardiovascular pharmacology lab workshop. It translates Ahlquist's 1948 *ex vivo* adrenoceptor experiment into a live, reflex-intact human simulation — and lets you switch the baroreceptor reflex off to recover his isolated-tissue preparation.

**▶ [Open the lab](https://johncashton55-source.github.io/cardiovascular-pharmacology-lab/)**

Single file, zero dependencies. All HTML, CSS, SVG and vanilla JavaScript live in `index.html`.

## What it does

A scrollytelling narrative on the left unlocks controls stage by stage; a sticky viewport on the right holds an anatomical receptor map and a live ICU monitor.

- **Anatomical silhouette (SVG)** — the heart pulses at the real-time heart rate and quivers during arrhythmia; vessels constrict and flush crimson under α₁ agonism, dilate and cool to violet under β₂; bronchioles widen with salbutamol and narrow under non-selective β blockade. Receptor badges (α₁, β₁, β₂) explain tissue distribution and G-protein coupling.
- **ICU monitor (canvas)** — a synthesised Lead II ECG (P-QRS-T, with premature ectopic beats and compensatory pauses during tachyarrhythmia) and a pulsatile arterial trace with dicrotic notch, on a clinical grid. Digital readouts for HR, SBP/DBP, MAP, cardiac output and total peripheral resistance.
- **Alarms** — arrhythmia / myocardial ischaemia risk, deep bradycardia, and hypertensive crisis, with a flashing banner and an optional (muted-by-default) Web Audio tone.

## The five stages

1. **Baseline & adrenoceptor distribution** — resting physiology, receptor pins, Gq vs Gs signalling.
2. **Ahlquist's catecholamines** — adrenaline, noradrenaline, isoprenaline: mixed vs α-dominant vs pure β.
3. **Selective agonists, antagonists & Dale's reversal** — phenylephrine, dobutamine, salbutamol, prazosin, atenolol, propranolol, with guided check-ins for vasomotor reversal and the β-blocker hypertensive spike.
4. **Sympathomimetic crisis** — high-dose surges that drive the monitor into its alarm states.
5. **Open lab sandbox** — continuous α₁/β₁/β₂ drive sliders from −100% antagonism to +100% agonism, baroreflex toggle, speed/pause, reset.

## The model

Boluses follow bi-exponential pharmacokinetics (onset, peak, ~20 s washout). Antagonists are persistent competitive blockers that shift later agonist curves rightward and withdraw resting sympathetic tone. On top of `MAP = CO × TPR` the engine adds the terms that make *in vivo* behaviour differ from a tissue bath:

- a two-armed saturating **baroreceptor reflex** (vagal/chronotropic and vasomotor), with vagal escape under heavy β₁ drive
- **arterial distensibility**, so MAP climbs sub-proportionally with cardiac output
- **Frank–Starling filling** (asymmetric — slow rates fill well) and **α₁ venoconstriction preload**
- **effector coupling delays**: ~1.5 s for vascular smooth muscle, ~0.6 s for myocardium

Without these, a single adrenaline bolus produces an absurd hypertensive crisis and reflex bradycardia collapses cardiac output.

### Representative responses

| Scenario | Result |
| --- | --- |
| Adrenaline | HR 85, 153/103 — pulse pressure widens |
| Noradrenaline | HR 63, 162/110 — pressor with reflex bradycardia |
| Isoprenaline | HR 105, MAP 85, CO 7.8 — pure β |
| Prazosin → adrenaline | MAP 93 → 68 — **Dale's vasomotor reversal** |
| Propranolol → adrenaline | MAP 117, TPR 1.32, HR 42 (atenolol: MAP 109) |
| Catecholamine surge | HR 159, 213/155 — arrhythmia + hypertensive crisis |
| High-dose phenylephrine | HR 32 — deep bradycardia + hypertensive crisis |
| α₁ +80%, reflex OFF → ON | 224/165 HR 70 → 173/101 HR 36 |

That last row is the point of the whole lab: the bradycardia that appears when you switch the reflex on is the entire difference between *ex vivo* pharmacology and *in vivo* physiology.

## Running it

Open `index.html` in any modern browser, or serve the folder. No build step and no network access required.

## Note

Simulated physiology for teaching only. Parameters are tuned for pedagogical clarity, not clinical prediction. Reflex-off extremes are deliberately dramatic.

## References

- Ahlquist RP. *A study of the adrenotropic receptors.* Am J Physiol 1948;153:586–600.
- Dale HH. *On some physiological actions of ergot.* J Physiol 1906;34:163–206.
