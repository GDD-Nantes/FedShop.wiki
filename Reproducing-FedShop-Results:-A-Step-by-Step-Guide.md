This section provides you with a step-by-step guide on how to set up and run our benchmark.

# Setup FedShop
For easy and efficient deployment of FedShop, we offer a containerized version of the platform available on [Dockerhub](https://hub.docker.com/r/minhhoangdang/fedshop/tags).

- Run a container from the image

```bash
# Run fedshop container. The results will be in `/tmp/experiments`
docker run --detach --privileged --network host --name fedshop \
    --volume /tmp/experiments:/FedShop/experiments \
    minhhoangdang/fedshop:amd64

# If you have an Apple Chip, use `minhhoangdang/fedshop:arm64`
# If you are behind a proxy, add "--env NO_PROXY=auth,localhost,127.0.0.1,192.168.0.1/24" 
```

- Open an interactive shell in the container
```bash
docker exec -it fedshop /bin/bash
```

- **IMPORTANT**: Update the FedShop repository within the container

```bash
git fetch && git reset --hard origin/main --recurse-submodules
```
# Launch FedShop

The `config.yaml` file used in FedShop's benchmarking, which can be found [here](https://github.com/GDD-Nantes/FedShop/blob/main/experiments/bsbm/config_small.yaml), generates the following configurations:
* 10 configurations:
  * 20 endpoints (batch0): 10 vendors + 10 rating-sites
  * 40 endpoints (batch1): 20 vendors + 20 rating-sites 
  * 60 endpoints (batch2): 30 vendors + 30 rating-sites
  * 80 endpoints (batch3): 40 vendors + 40 rating-sites
  * 100 endpoints (batch4): 50 vendors + 50 rating-sites
  * 120 endpoints (batch5): 60 vendors + 60 rating-sites
  * 140 endpoints (batch6): 70 vendors + 70 rating-sites
  * 160 endpoints (batch7): 80 vendors + 80 rating-sites
  * 180 endpoints (batch8): 90 vendors + 90 rating-sites
  * 200 endpoints (batch9): 100 vendors + 100 rating-sites
* 120 queries (10 random instantiations of the 12 templates queries)


The benchmark execution comprises three simple steps:

1. Generate data
```bash
python rsfb/benchmark.py generate data experiments/bsbm/config.yaml
## see you datasets
# ls /tmp/experiments/bsbm/model/dataset/*.nq
```

2. Generate queries
```bash
python rsfb/benchmark.py generate queries experiments/bsbm/config.yaml
## see your queries
# ls /tmp/experiments/bsbm/benchmark/generation/q*/instance_*/injected.sparql 
```

More options for calling FedShop generator:
```python rsfb/benchmark.py generate --help```


3. Evaluate FedShop on some engines (FedX and our Reference Source Assignement (RSA))
```bash
python rsfb/benchmark.py evaluate experiments/bsbm/config.yaml
# /tmp/experiments/bsbm/benchmark/evaluation
```

More options for calling FedShop runner: 
```python rsfb/benchmark.py evaluate --help```
