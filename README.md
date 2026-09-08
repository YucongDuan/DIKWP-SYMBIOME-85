# DIKWP SYMBIOME-85

Created by Yucong Duan (段玉聪).

Carbon senses. Silicon models. Both adapt. The world decides.

SYMBIOME-85 is an offline-first reference implementation for carbon-silicon co-evolution. It converts a human goal, an AI agent, optional signals, a joint action and observed outcomes into a replayable MESH8.5 worldline.

The system does not define fusion as identity merger, brain upload, AI replacement or silent extraction of neural/behavioral data. A cycle only advances to reciprocal co-adaptation when:

- the carbon participant gains a transferable capability;
- the silicon agent records a traceable adaptation;
- consent and identity boundaries remain intact;
- world effects and affected-party feedback are observed;
- a reusable commons seed is returned;
- open MESH8.5 debts are closed.

## Run in five minutes

Requirements: Python 3.10+; the reference runtime uses only the Python standard library.

```bash
python run.py summary
python run.py demo --out-dir outputs/demo
python start_showcase.py
```

Open `http://127.0.0.1:8782`.

Offline-only users may open `SYMBIOME85_离线展示_双击打开_v1.0.0.html` after release packaging.

## CLI

```bash
python run.py contract examples/coadaptive_learning.json --out outputs/contract.json
python run.py action outputs/contract.json examples/coadaptive_action.json --out outputs/action.json
python run.py outcome outputs/action.json examples/coadaptive_outcome.json --out outputs/outcome.json
python run.py next outputs/outcome.json examples/coadaptive_learning.json --out outputs/next.json
python run.py bci-sandbox examples/bci_signal.json --out outputs/bci_summary.json
python run.py wearable-sandbox examples/wearable_context.json --out outputs/wearable_summary.json
python run.py bio-reservoir-sandbox examples/bio_reservoir.json --out outputs/bio_reservoir_summary.json
python run.py selftest
```

## Default boundaries

- network model calls: off;
- real physical actuation: off;
- medical interpretation: false;
- subjective consciousness claim: false;
- identity merger: forbidden;
- persistent personal memory: off unless explicitly enabled;
- neural signals: synthetic or approved research only;
- outputs: research and workflow objects, not medical-device control.

## Scientific basis

The design is informed by research showing that users and adaptive decoders can both change within closed-loop neural interfaces, that sensory-guided joint learning can accelerate BCI acquisition, that closed-loop speech neuroprostheses can restore expressive communication, and that organoid reservoirs can function as experimental computing substrates. These findings support a co-adaptation research agenda; they do not prove that carbon-silicon fusion has created a new conscious life form.

See `docs/00_thesis_and_science.md` and `data/public_sources.json`.

## License

Apache License 2.0. See `LICENSE`, `NOTICE`, `CITATION.cff`, `GOVERNANCE.md` and `SECURITY.md`.
