In this section, we give brief instructions on how to use the benchmark on BSBM use case
# Prerequisite

- Install [Docker](https://docs.docker.com/get-docker/).

- Install [Compose (`>= 2.16.0`)](https://github.com/docker/compose)

```bash
sudo wget https://github.com/docker/compose/releases/download/v2.16.0/docker-compose-linux-x86_64 -O /usr/bin/docker-compose
sudo chmod a+x /usr/bin/docker-compose
```

- Maven using [MVNVM](https://mvnvm.org/) with OpenJDK 11

- Anaconda/Miniconda:
```bash
conda create -n rsfb
conda activate rsfb
conda install python=3.8 
pip install -r requirements.txt
```

# FedShop Data Generator

The FedShop Data Generator is defined as three  [WatDiv](https://dsg.uwaterloo.ca/watdiv/) template models in [experiments/bsbm/model](../blob/main/experiments/bsbm/model/). These models follow the [BSBM](http://wbsg.informatik.uni-mannheim.de/bizer/berlinsparqlbenchmark/) specification as closely as possible. Using WatDiv models allows to changing the schema easily through the configuration file [`experiments/bsbm/config.yaml`](../blob/main/experiments/bsbm/config.yaml).

Most of the parameters of FedShop are set in [`experiments/bsbm/config.yaml`](../blob/main/experiments/bsbm/config.yaml). It includes the number of products to generate, the number of vendors and rating sites. 

Basic statistics about the default configuration of FedShop are available in the [jupyter notebook](../blob/main/Realistic_Synthetic_Federated.ipynb)

## Generate Datasets and Queries

Once `config.yaml` properly set, you can launch the generation of the FedShop benchmark with the following command:

```bash
python rsfb/benchmark.py generate experiments/bsbm/config.yaml  [OPTIONS]

OPTIONS:
--clean [benchmark|metrics|instances][+db]: clean the benchmark|metrics|instances then (optional) destroy all database containers
--touch : mark a phase as "terminated" so snakemake would not rerun it.
```

Such a process is very long and complex. All the artefacts produced during generation are created under `experiment/bsbm`. Datasets are created under `experiments/bsbm/model/dataset`, and queries under `experiments/bsbm/benchmark/generation`.

The overall workflow for FedShop generation is as follows:
* Create the catalogue of products (200000 by default)
* Batch(0)= Create 10 autonomous vendors and 10 autonomous rating sites sharing products from the catalogue (products are replicated with local URL per vendors and rating sites). The distribution law can be controlled with parameters declared in `experiments/bsbm/config.yaml` 
* Workload = Instantiate the 12 template queries with 10 different random place-holders, such that each query return results.
* Compute the minimal source assignment of each of the 120 queries of the Workload on Batch(0)
* For `i` from 1 to 9
  * `Batch(i)` = `Batch(i-1)` + 10 new vendors + 10 rating sites
  * Compute the minimal source assignment for each query of the Workload over Batch(i)

We finished this process with a federation of 200 different federation members. All information about Batch(i) are stored in `experiments/bsbm/model/dataset/`.This overall workflow can be changed thanks to parameters declared in experiments/bsbm/config.yaml 

Please note:
* The workflow is managed with the [Snakemake](https://snakemake.readthedocs.io/en/stable/) workflow management system. It allows the creation of reproducible and scalable data analyses. The Snakemake files are located in experiments/bsbm/*.smk.
* The generation of queries and the computation of minimal source assignments requires [Virtuoso](https://github.com/openlink/virtuoso-opensource)
* The dataset generation is realized with many calls to [Watdiv](https://dsg.uwaterloo.ca/watdiv/). WatDiv is marginally updated and is available [here](https://github.com/mhoangvslev/watdiv/tree/e50cc38a28c79b73706ab3ee6f4d0340eedeee3f). It has been integrated into this GitHub repository as a submodule.

# Evaluate federated-query engines using FedShop

As the number of federation members can be high, having a SPARQL endpoint per federation member becomes hard. We ingested all shops and rating sites over a single Virtuoso server as Virtual Endpoints,i.e.,  each shop and rating site has its own Virtual SPARQL endpoint. The different configurations relative to Batch(i) are available to configure a given federated-query engine. It is possible at this stage to run all FedShop Benchmark with [Kobe](https://github.com/semagrow/kobe). However, we also provide a benchmark runner based on Snakemake that is convenient for managing failures during the execution of the benchmark.

Federated-query engines must implement a [template](../blob/main/rsfb/engines/TemplateEngine.py) to be integrated into the evaluation workflow. Many templates are already written in [`rsfb/engines/`](../blob/main/rsfb/engines/). Once integrated, 
the engine to be tested must be declared in `experiments/bsbm/config.yaml` to run.

The following command allows to launch the evaluation:
```bash
python rsfb/benchmark.py evaluate experiments/bsbm/config.yaml --rerun-incomplete [OPTIONS]

OPTIONS:
--clean [benchmark|metrics|instances][+db]: clean the benchmark|metrics|instances then (optional) destroy all database containers
--touch : mark a phase as "terminated" so Snakemake would not rerun it.
```
This launches the evaluation the FedShop workload over the different federations Batch(i) with the federated-query engines declared in experiments/bsbm/config.yaml. As for the generation, this process is long and complex and is managed by Snakemake. The evaluation rules are declared in experiments/bsbm/evaluate.smk. All the results are produced under experiments/bsbm/benchmark/evaluation.

Our [jupyter notebook](../blob/main/Realistic_Synthetic_Federated.ipynb) is already written to read results and computes the diverse metrics.

## Benchmark your engine

- [Load](https://github.com/mhoangvslev/RSFB/wiki/Quick-tutorial#saveload-model) our **basic model** and mark both the generation and evaluation phases as "completed":
```bash
python rsfb/benchmark.py generate experiments/bsbm/config.yaml --touch
python rsfb/benchmark.py evaluate experiments/bsbm/config.yaml --touch
```

- Register your engine's repo as a submodule:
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


# Most used commands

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
## Save eval-model
cd experiments/bsbm/
zip -r benchmark benchmark.zip
```
- To load a eval-model:
```bash
## Load model
cd experiments/bsbm/
unzip benchmark.zip
```