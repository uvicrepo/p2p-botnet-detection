# Hiding P2P Bots Among Benign Peers: Dilution Versus Structure-Based Detection

CSC 579 Overlay and Peer-to-Peer Networking, Fall 2026
Brandon Rogers, University of Victoria

Final report: [report.pdf](docs/report.pdf)

## About

This project measures how much P2P bots must dilute their neighbours with benign peers before structure-based detection can no longer separate them from legitimate peers. Dilution is the share of a bot's neighbours that are ordinary benign peers.

## Method

A small Python peer program runs as up to 400 peers on one computer. Forty bots copy the contact pattern of the Storm botnet by favouring a fixed set of 20 benign rendezvous peers, and lowering that preference is how a bot dilutes its neighbours. Bots and benign peers run the same program with different settings and every peer logs its own role, so the true label of each peer is always known. No real malware is used and nothing spreads on its own.

The communication graph is built from the peers' own logs. Each peer gets a mutual contacts score that measures how much its neighbours overlap with those of other peers, and detection is measured with AUC. An AUC of 100% means every bot outranks every benign peer and 50% is no better than guessing.

## Results

Without popular benign peers the bots stay detectable until between 64% and 75% of their neighbours are ordinary benign peers.

![Detection against dilution without popular benign peers](results/charts/1_dilution_vs_detection.png)

Popularity among benign peers was then added with ultrapeers. With values from a Gnutella measurement study the failure point moves only a little. When that popularity is concentrated on a few peers the bots can hide from about 55% dilution.

![Detection against dilution with and without ultrapeers](results/charts/8_ultrapeers_vs_detection.png)

A bigger network does not hide the bots on its own and a simple neighbour count never finds them.

## Repository Layout

- `peer/` the peer program (message framing, messages, node) and the launcher that starts all peers for one run
- `analysis/analyze.py` builds the communication graph from one run's logs and computes the detection measures
- `analysis/charts.py` draws the charts from a results file
- `experiments/sweep.py` runs every setting in a sweep plan and writes one results row per run
- `configs/` sweep plans: `sweep_dilution.json` and `sweep_ratio.json` (second sweep), `sweep3_dilution.json`, `sweep3_ratio.json` and `sweep3_stress.json` (third sweep)
- `results/` results files (`sweep.csv`, `sweep2.csv`, `sweep3.csv`, `sweep3_stress.csv`) and charts
- `tests/` unit tests
- `docs/logbook.md` project logbook

Run logs are not stored in the repository. Running a sweep plan writes them to the folder named in the plan.

## Running

Requires Python 3 with NetworkX and Matplotlib, on Linux or macOS.

```
python3 -m unittest discover
python3 -m experiments.sweep configs/sweep_dilution.json
python3 -m analysis.charts results/sweep2.csv
```

## Links

- Project repository: https://github.com/uvicrepo/p2p-botnet-detection
- Project website: https://uvicrepo.github.io/p2p-botnet-detection/
- Logbook: [docs/logbook.md](docs/logbook.md)
