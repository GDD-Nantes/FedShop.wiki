In this section, we give brief instructions on how to use the benchmark on BSBM use case
# Prerequisite

- Install Docker, Compose (`> 2.15.1`), Miniconda

- Miniconda:
```bash
conda create -n rsfb
conda activate rsfb
conda install python=3.8 
pip install -r requirements.txt
```

- Tweaks the parameters in `experiments/bsbm/config.yaml`

# Generation

- The general syntax is:

```bash
python rsfb/benchmark.py generate experiments/bsbm/config.yaml --rerun-incomplete [OPTIONS]

OPTIONS:
--clean [benchmark|metrics|instances][+db]: clean the benchmark|metrics|instances then (optional) destroy all database containers
```

- Most used commands:

```bash

# Continue the workflow if interupted 
python rsfb/benchmark.py generate experiments/bsbm/config.yaml --rerun-incomplete

# Delete everything and restart
python rsfb/benchmark.py generate experiments/bsbm/config.yaml --rerun-incomplete --clean all

# Keep the data but remove the intermediary artefacts and db containers.
python rsfb/benchmark.py generate experiments/bsbm/config.yaml --rerun-incomplete --clean benchmark+db
```
