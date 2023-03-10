# Organization

- Create a new directory `<your_use_case>` under `experiments`:

```
<your_use_case>
├── docker
│   ├── generator.yml
│   ├── ingest_batches.sh
│   ├── ingest_fuseki.sh
│   ├── ingest_product.sh
│   ├── jena.yml
│   ├── semagrow.yml
│   └── virtuoso.yml
├── model
│   ├── dataset
│   ├── tmp
│   ├── virtuoso
│   └── watdiv                          # Place your WatDiv config here
├── queries
│   ├── q01.provenance.opt              # Optional, handcrafted
│   ├── q01.provenance.opt.comp         # Optional, handcrafted
│   ├── q01.sparql                      # Mandatory
│   └── ...
├── tests
│   ├── dir1                            # Organize your test queries here
│   ├── dir2
│   ├── dir3
│   ├── ...
│   └── test.py                         # Write your unittest here
├── config.yaml                         # Tweaks configs here
├── evaluate.smk                        # Modify workflow if needed
└── generate.smk                        # Modify workflow if needed
```