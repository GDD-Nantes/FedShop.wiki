In this section, we describe how engines are integrated into the workflow for benchmarking. Although each engine has its specific challenge, we will demonstrate how we integrate FedX.

# General workflow

1. Build engine project (e.g. `mvn clean install`) using method prerequisites
2. Generate the configuration file required by the engine (e.g. [generate_config_file method from fedx.py](../blob/main/rsfb/engines/fedx.py))
3. Execute query on the engine
4. Retrieve result, source selection and metrics
5. Transform raw result file into CSV result file like [Virtuoso](https://github.com/openlink/virtuoso-opensource) result file
6. Transform raw source selection file into CSV source selection file like [Virtuoso](https://github.com/openlink/virtuoso-opensource) result file of a provenance query
7. Create a **stats.csv** file
8. Since the batch is **terminated**, merge all metrics together
9. Return to the step 1 from the next batch
10. If we have no batch left, merge all batch metrics together

# Prepare your engine

- Register your engines as submodules:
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
> Timeout value is in milliseconds

- Make `<your_engine>.py`:

```bash
cd rsfb/engines/
cp TemplateEngine.py <your_engine>.py
```

- Engines are required to produce the following files ...

# Integrate your engine into Snakemake workflow:

- ...