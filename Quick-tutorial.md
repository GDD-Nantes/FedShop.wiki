In this section, we give brief instructions on how to use the benchmark on BSBM use case
# Prerequisite

- Install [Docker](https://docs.docker.com/get-docker/).

- Install [Compose (`>= 2.16.0`)](https://github.com/docker/compose)

```bash
sudo wget https://github.com/docker/compose/releases/download/v2.16.0/docker-compose-linux-x86_64 -O /usr/bin/docker-compose
```

- Maven 3.6.3 with OpenJDK 11

- Miniconda:
```bash
conda create -n rsfb
conda activate rsfb
conda install python=3.8 
pip install -r requirements.txt
```

- Tweaks the parameters in `experiments/bsbm/config.yaml`

# Generation/Evaluation

- The general syntax is:

```bash
python rsfb/benchmark.py generate|evaluate experiments/bsbm/config.yaml --rerun-incomplete [OPTIONS]

OPTIONS:
--clean [benchmark|metrics|instances][+db]: clean the benchmark|metrics|instances then (optional) destroy all database containers
--touch : mark a phase as "terminated" so snakemake would not rerun it.
```

- Most used commands:

```bash
# Remove Snakemake log directory
rm -rf .snakemake

# Continue the workflow if interrupted 
python rsfb/benchmark.py generate|evaluate experiments/bsbm/config.yaml --rerun-incomplete

# Delete everything and restart
python rsfb/benchmark.py generate|evaluate experiments/bsbm/config.yaml --rerun-incomplete --clean all

# Keep the data but remove the intermediary artefacts and db containers.
python rsfb/benchmark.py generate experiments/bsbm/config.yaml --rerun-incomplete --clean benchmark+db

# Only remove the metrics files, applicable when you need to rerun some of the steps
python rsfb/benchmark.py generate experiments/bsbm/config.yaml --rerun-incomplete --clean metrics

```

# Save/load eval-model
- The eval-model, i.e, every artefact generated during data generation or engine evaluation phase can be packaged and shared.
- To save a model:
```bash
# Save eval-model
cd experiments/bsbm/
zip -r benchmark benchmark.zip
```
- To load a eval-model:
```bash
# Load model
cd experiments/bsbm/
unzip benchmark.zip
```

# Save/load gen-model
- We release our gen-models + datasets [here](https://drive.google.com/drive/folders/1MeFc84gEjtk6EZy1623IdApAPX1odngh).
- Download `dataset.zip`:

```bash
# Use gdown to download from GDrive
# !pip install --quiet gdown==4.5.4 --no-cache-dir
gdown 1qWZNkGq1DfuCaWeDx3kH3OPomcfyXw1z -O dataset.zip # large dataset
```
- Extract to

# Benchmark your engine:

- [Load](https://github.com/mhoangvslev/RSFB/wiki/Quick-tutorial#saveload-model) our [basic model]() and mark both the generation and evaluation phases as "completed":
```bash
python rsfb/benchmark.py generate experiments/bsbm/config.yaml --touch
python rsfb/benchmark.py evaluate experiments/bsbm/config.yaml --touch
```

- Register tour engine's repo as a submodule:
```bash
cd engines
git submodule add <link_to_your_repo>
```

- Update `config.yaml` and provide key/value pair if needed:

```yaml
evaluation:
  n_attempts: 4
  timeout: 600
  engines:
    fedx:
      dir: "engines/FedX/target"
    ...
    <your_engine>:
      <keyN>: <valueN>
```

- Make `<your_engine>.py`:
```bash
cd rsfb/engines/
cp TemplateEngine.py <your_engine>.py
```

- Implement every function within `<your_engine>.py`.

- Use [evaluate command](https://github.com/mhoangvslev/RSFB/wiki/Quick-tutorial#generationevaluation) to benchmark your engine:
```bash
python rsfb/benchmark.py evaluate experiments/bsbm/config.yaml --clean metrics

```

- Compare to other engines using our Jupyter Notebook.