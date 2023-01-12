Realistic Synthetic Federated Benchmark (RSFB) use the [Berlin SPARQL Benchmark (BSBM)](https://www.researchgate.net/publication/220123872_The_Berlin_SPARQL_benchmark), aims to compare the performance of native RDF stores with the performance of SPARQL-to-SQL rewriters across architectures. The benchmark is built around an e-commerce use case in which a set of products is offered by different vendors and consumers have posted reviews about products. 

# Preparation

## Template

### What is it?

A template is an intermediate representation of WatDiv configuration file.

Refer to [WatDiv Dataset Description Language Tutorial](https://dsg.uwaterloo.ca/watdiv/watdiv-schema-tutorial) to write a correct config.

Note that WatDiv is provided as is, which means there are bugs, some of which are fixed in [this version](https://github.com/mhoangvslev/watdiv).

### How to write one?

The schema is as follows:

![Untitled](https://user-images.githubusercontent.com/19567683/202757314-66f82509-185f-4bf7-a573-b8a9094904ea.png)

We follow the specifications as given by the authors [here](http://wbsg.informatik.uni-mannheim.de/bizer/berlinsparqlbenchmark/spec/Dataset/index.html)

BSBM was originally a single-source dataset. In order to have many sources for federated context, we have to partition the schema.
Realistically, `Product` and `Vendor` can exist independently. A `Product` is manufactured by many `Producer` and has many `ProductFeature` and `ProductType` so they can be generated from the same template, thus forming the `Product Dataset`. Similarly, an `Offer` is proposed by a `Vendor` so they can be in the same template, thus forming the `Vendor Dataset`. An `Offer` concerns a `Product`, so `Product` also appears in the Vendor Dataset, but only as a reference. The association `bsbm:product` is an **interlink** between two datasets.

Here is a snippet of the Product configuration
```xml
#namespace	ocp=http://www.ocp.com/
#namespace	bsbm=http://www4.wiwiss.fu-berlin.de/bizer/bsbm/v01/vocabulary/
#namespace	rdfs=http://www.w3.org/2000/01/rdf-schema#
#namespace	rdf=http://www.w3.org/1999/02/22-rdf-syntax-ns#
#namespace	dc=http://purl.org/dc/elements/1.1/

// ===== ENTITIES & LITERAL PROPERTIES ===== //

// ----- Producer ----- //
<type> ocp:Producer {%producer_n}

<pgroup> 1.0
#predicate rdfs:label string
</pgroup>

<pgroup> 1.0
#predicate rdfs:comment string
</pgroup>

<pgroup> 1.0
#predicate bsbm:country country
</pgroup>

</type>

// ----- Product ----- //

<type> bsbm:Product {%product_n}

<pgroup> 1.0
#predicate rdfs:label string
</pgroup>

<pgroup> 1.0
#predicate rdfs:comment string
</pgroup>

<pgroup> 1.0
#predicate bsbm:productPropertyTextual1 string
</pgroup>

<pgroup> 1.0
#predicate bsbm:productPropertyTextual2 string
</pgroup>

<pgroup> 1.0
#predicate bsbm:productPropertyTextual3 string
</pgroup>

<pgroup> {%productPropertyTextual4_p}
#predicate bsbm:productPropertyTextual4 string
</pgroup>

<pgroup> {%productPropertyTextual5_p}
#predicate bsbm:productPropertyTextual5 string
</pgroup>

<pgroup> 1.0
#predicate bsbm:productPropertyNumeric1 integer 1 2000 normal
</pgroup>

<pgroup> 1.0
#predicate bsbm:productPropertyNumeric2 integer 1 2000 normal
</pgroup>
</type>

<pgroup> 1.0
#predicate bsbm:productPropertyNumeric3 integer 1 2000 normal
</pgroup>
</type>

<pgroup> {%productPropertyNumeric4_p}
#predicate bsbm:productPropertyNumeric4 integer 1 2000 normal
</pgroup>

<pgroup> {%productPropertyNumeric5_p}
#predicate bsbm:productPropertyNumeric5 integer 1 2000 normal
</pgroup>

</type>

// ----- ProductFeature ----- //
<type> bsbm:ProductFeature {%feature_n}

<pgroup> 1.0
#predicate rdfs:label string
</pgroup>

<pgroup> 1.0
#predicate rdfs:comment string
</pgroup>

</type>

// ----- ProductType ----- //
<type> bsbm:ProductType {%prod_type}

<pgroup> 1.0
#predicate rdfs:label string
</pgroup>

<pgroup> 1.0
#predicate rdfs:comment string
</pgroup>

</type>

// Every product have several product type than others
#association bsbm:Product rdf:type bsbm:ProductType 2 {%prod_type} 1.0 NORMAL

// Every product have several product features
#association bsbm:Product bsbm:productFeature bsbm:ProductFeature 2 {%feature_n} 1.0 NORMAL

// Every product has a producer
#association bsbm:Product bsbm:producer bsbm:Producer 2 1 1.0 NORMAL
```

- **IMPORTANT:** `{%producer_n}`, `{%product_n}`, `{%feature_n}`, `{%prod_type}`, `{%productPropertyTextual4_p}`, `{%productPropertyTextual5_p}`, `{%productPropertyNumeric4_p}` and `{%productPropertyNumeric5_p}` is the placeholder name for the configuration file, and their values will be injected into the template to form a functioning WatDiv config file.

Let's take a look at the template for `Vendor Dataset`:
- You can see that the same `{%product_n}` is re-used here for ease of reference later.
- There is only 1 vendor. This is because we want WatDiv to generate 1 vendor at a time, and defer the task of generating many vendors to the final users, thus we can control the number of sources.
- There is no predicate in `Product`. This is because `Product` is only used as a reference, as discussed previously. 

```xml
#namespace	ocp=http://www.ocp.com/
#namespace	bsbm=http://www4.wiwiss.fu-berlin.de/bizer/bsbm/v01/vocabulary/
#namespace	rdfs=http://www.w3.org/2000/01/rdf-schema#
#namespace	rdf=http://www.w3.org/1999/02/22-rdf-syntax-ns#
#namespace	dc=http://purl.org/dc/elements/1.1/
#namespace  foaf=http://xmlns.com/foaf/0.1/

// ===== ENTITIES & LITERAL PROPERTIES ===== //


// ----- Product ----- //

<type> bsbm:Product {%product_n}
</type>


// ----- Vendor ----- //
<type> bsbm:Vendor 1

<pgroup> 1.0
#predicate rdfs:label string
</pgroup>

<pgroup> 1.0
#predicate rdfs:comment string
</pgroup>

<pgroup> 1.0
#predicate bsbm:country country
</pgroup>

<pgroup> 1.0
#predicate foaf:homepage string
</pgroup>

</type>

// ----- Offer ----- //
<type> bsbm:Offer {%offer_n}

<pgroup> 1.0
#predicate bsbm:price float 5 10000 normal
</pgroup>

<pgroup> 1.0
#predicate bsbm:validFrom date
</pgroup>

<pgroup> 1.0
#predicate bsbm:validTo date
</pgroup>

<pgroup> 1.0
#predicate bsbm:deliveryDays integer 1 21
</pgroup>

<pgroup> 1.0
#predicate bsbm:offerWebpage string
</pgroup>

</type>

// Several bsbm:Offer is related to [1] bsbm:Vendor (drawn with a ZIPFIAN) with the probability 1.0 
#association bsbm:Offer bsbm:vendor bsbm:Vendor 2 1 NORMAL NORMAL

// Every existing bsbm:Offer is related to [1] bsbm:Product (drawn with a ZIPFIAN) with the probability 1.0 
#association1 bsbm:Offer bsbm:product bsbm:Product 2 1 NORMAL NORMAL
```

- **IMPORTANT:** `{%product_n}` and `{%offer_n}` is the placeholder name for the configuration file, and their values will be injected into the template to form a functioning WatDiv config file.

Let's take a look at the template for `RatingSite Dataset`, pretty close to the `Vendor Dataset`:
- You can see that the same `{%product_n}` is re-used here for ease of reference later.
- There is only 1 rating. This is because we want WatDiv to generate 1 rating at a time, and defer the task of generating many ratings to the final users, thus we can control the number of sources.
- There is no predicate in `Product`. This is because `Product` is only used as a reference, as discussed previously. 

```xml
#namespace	bsbm=http://www4.wiwiss.fu-berlin.de/bizer/bsbm/v01/vocabulary/
#namespace	rdfs=http://www.w3.org/2000/01/rdf-schema#
#namespace	rdf=http://www.w3.org/1999/02/22-rdf-syntax-ns#
#namespace	dc=http://purl.org/dc/elements/1.1/
#namespace  rev=http://purl.org/stuff/rev#
#namespace  foaf=http://xmlns.com/foaf/0.1/

// ===== ENTITIES & LITERAL PROPERTIES ===== //

// ----- Product ----- //

<type> bsbm:Product {%product_n}
</type>

// ----- RatingSite ----- //

<type> bsbm:RatingSite 1

<pgroup> 1.0
#predicate rdfs:label string
</pgroup>

<pgroup> 1.0
#predicate bsbm:country country
</pgroup>

</type>

// ----- Person ----- //

<type> bsbm:Person {%person_n}

<pgroup> 1.0
#predicate foaf:name name
</pgroup>

<pgroup> 1.0
#predicate foaf:mbox_sha1sum integer
</pgroup>

<pgroup> 1.0
#predicate bsbm:country country
</pgroup>

</type>

// ----- Review ----- //
<type> bsbm:Review {%review_n}

<pgroup> 1.0
#predicate bsbm:reviewDate date
</pgroup>

<pgroup> 1.0
#predicate dc:title string
</pgroup>

<pgroup> 1.0
#predicate rev:text string
</pgroup>

<pgroup> {%rating1_p}
#predicate bsbm:rating1 integer 1 10 normal
</pgroup>

<pgroup> {%rating2_p}
#predicate bsbm:rating2 integer 1 10 normal
</pgroup>

<pgroup> {%rating3_p}
#predicate bsbm:rating3 integer 1 10 normal
</pgroup>

<pgroup> {%rating4_p}
#predicate bsbm:rating4 integer 1 10 normal
</pgroup>

</type>

// Every bsbm:Review is related to [1] bsbm:RatingSite (drawn with a ZIPFIAN) with the probability 1.0 
#association bsbm:Review dc:publisher bsbm:RatingSite 2 1 NORMAL NORMAL

// Every generated bsbm:Review is related to [1] bsbm:Product (drawn with a ZIPFIAN) with the probability 1.0 
#association1 bsbm:Review bsbm:reviewFor bsbm:Product 2 1 NORMAL NORMAL

// Every generated existing bsbm:Review are related to [Many] bsbm:Person (drawn with a ZIPFIAN) with the probability 1.0 
#association1 bsbm:Review rev:reviewer bsbm:Person 2 1 NORMAL NORMAL
```

- **IMPORTANT:** `{%product_n}`, `{%person_n}`, `{%review_n}`, `{%rating1_p}`, `{%rating2_p}`, `{%rating3_p}` and `{%rating4_p}` is the placeholder name for the configuration file, and their values will be injected into the template to form a functioning WatDiv config file.

## Configuration

The config allows users to control the cardinality of instances, defined in the templates (see [Template](https://github.com/mhoangvslev/RSFB/wiki/Current-idea-:-How-RSFB-work#template)).

It is a yaml file, with some specific features.

```yaml
generation:
  n_batch: 3
  n_query_instances: 10
  verbose: true
  stats:
    confidence_level: 0.90
  generator: 
    #exec: "docker exec watdiv watdiv"
    exec: "watdiv"
    endpoint: "http://localhost:8000"
    compose-file: "docker-compose-generator.yml"
    container-name: "bsbm-watdiv"
  sparql:
    endpoint: "http://localhost:8890/sparql"
    compose-file: "docker-compose-sparql.yml"
    container-name: "bsbm-virtuoso"
  schema:
    # Configuration for ONE batch
    product:
      # Products are generated once, independant from vendor and person
      template: "experiments/bsbm/model/watdiv/bsbm-product.template"
      scale_factor: 1
      params:
        # type
        product_n: 200000
        producer_n: "${normal_dist: 3, 1, 50}"
        feature_n: 50
        prod_type: "${product_type_per_product: ${generation.schema.product.params.product_n}}"
        # pgroup
        productPropertyTextual4_p: 0.7
        productPropertyTextual5_p: 0.8
        productPropertyNumeric4_p: 0.7
        productPropertyNumeric5_p: 0.8

    vendor:
      template: "experiments/bsbm/model/watdiv/bsbm-vendor.template"
      scale_factor: 1
      params:
        vendor_n: "${multiply: 10, ${generation.n_batch}}"
        offer_n: "${normal_dist: 3, 1, 2000}" # specs: 100 productsVendorsRatio * 20 avgOffersPerProduct, ref: bsbmtools
        product_n: "${generation.schema.product.params.product_n}"

    ratingsite:
      template: "experiments/bsbm/model/watdiv/bsbm-ratingsite.template"
      scale_factor: 1
      params:
        #type
        ratingsite_n: "${multiply: 10, ${generation.n_batch}}"
        product_n: "${generation.schema.product.params.product_n}"
        review_n: "${normal_dist: 3, 1, 10000}" # specs: 10000
        person_n: "${divide: ${generation.schema.ratingsite.params.review_n}, 20}"

        #pgroup
        rating1_p: 0.7
        rating2_p: 0.7
        rating3_p: 0.7
        rating4_p: 0.7

evaluation:
  engines:
    fedx:
      dir: "Federapp/target"
      timeout: 10
```

In the `generation` part, we can precise how many batches we want with `n_batch`, how many versions of a single query we want, to have the average execution time and average relevant source, to compare all queries through batch with `n_query_instances`.

The most important part is `schema`, in which we can configure the schema used for one batch. We can specify the template we want to use when we generate `Product`, `Vendor`, or `RatingSite` with the field `template` associated with the corresponding template file.

In `Product` `params` field, we can specify the number of the global products we want to generate with `product_n`, the number of producers per product, depending on a distribution law with `producer_n`, the number of features with `feature_n`, products type per product with `prod_type` and associate products property probability to add some property (numeric or textual) to our product. These properties act like literals. Finally, all products and associated links with them are shared between all sources in a catalog. So `Vendor` and `RatingSite` can pick up some products and associate links, and create links with another `Vendor` or `RatingSite` without specifically linking them because all the links are with the shared product!

In `Vendor` `params` field, we can specify the number of vendors we want to generate with `vendor_n`. It depends on the number of batches we specified earlier, so you just need to change the "multiply number". For example, if you set the number of batches to 3 and the "multiply number" to 10, you generate at first 10 vendors, then 20 vendors, then 30 vendors. Moreover, we can specify the number of offers proposed by each vendor, depending on a distribution law with `offer_n`. Finally, the field `product_n` take the number of global product generated in the previous step.

Finally, in `RatingSite` `params` field, we can specify the number of ratings we want to generate with `ratingsite_n`. Like the field `vendor_n` in the previous step, this field also depends on the number of batches we have specified, so we only need to change the "multiply number". Moreover, we can specify the number of reviews, depending on a distribution law with `review_n`. In the end, the field `person_n` depends on the field `review_n` to distribute all the reviews between reviewers. So you can just change the number at the end to set the number of reviewers, and the review will be separated fairly. Different` rating_p` fields act like `productProperty` fields.

## Queries
The queries are modified clones of the original [BSBM queries](http://wbsg.informatik.uni-mannheim.de/bizer/berlinsparqlbenchmark/spec/ExploreUseCase/index.html#querymixes) where annotations are used to mark constants for replacement downstream.

Let's take a look at the `q01.sparql`:
```sparql
PREFIX bsbm-inst: <http://www4.wiwiss.fu-berlin.de/bizer/bsbm/v01/instances/>
PREFIX bsbm: <http://www4.wiwiss.fu-berlin.de/bizer/bsbm/v01/vocabulary/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX owl: <http://www.w3.org/2002/07/owl#>

SELECT DISTINCT ?product ?label
WHERE { 
    ?product rdfs:label ?label .
    
    # const ?ProductType
    ?product a ?localProductType .
    ?localProductType owl:sameAs ?ProductType .

    # const ?ProductFeature1
    ?product bsbm:productFeature ?localProductFeature1 . 
    ?localProductFeature1 owl:sameAs ?ProductFeature1 .

    # const ?ProductFeature2
    ?product bsbm:productFeature ?localProductFeature2 . 
    ?localProductFeature2 owl:sameAs ?ProductFeature2 .
    ?product bsbm:productPropertyNumeric1 ?value1 . 
    
    # const ?constValue1 < ?value1
    FILTER (?value1 > ?constValue1) 
}
ORDER BY ?label
LIMIT 10
```

`# const ?ProductType` tells the `query_tranformer` to replace `?ProductType` with any result after executing this query.
`# const ?constValue1 < ?value1` tells the `query_tranformer` to replace `?constValue1` any value that is smaller than `?value1` BUT if it's numerical attributes, we take a value in the lower quantile (0,25) (and for the opposite side, the upper quantile (0,75) ), else if it's a string value, we take the 10 most common words.

For example, the previous query can be this injected query:

```sparql
PREFIX bsbm-inst: <http://www4.wiwiss.fu-berlin.de/bizer/bsbm/v01/instances/>
PREFIX bsbm: <http://www4.wiwiss.fu-berlin.de/bizer/bsbm/v01/vocabulary/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX owl: <http://www.w3.org/2002/07/owl#>

SELECT DISTINCT ?product ?label
WHERE { 
    ?product rdfs:label ?label .
    
    # const bsbm:ProductType7
    ?product a ?localProductType .
    ?localProductType owl:sameAs bsbm:ProductType7 .

    # const bsbm:ProductFeature4
    ?product bsbm:productFeature ?localProductFeature1 . 
    ?localProductFeature1 owl:sameAs bsbm:ProductFeature4 .

    # const bsbm:ProductFeature1
    ?product bsbm:productFeature ?localProductFeature2 . 
    ?localProductFeature2 owl:sameAs bsbm:ProductFeature1 .
    ?product bsbm:productPropertyNumeric1 ?value1 . 
    
    # const "842"^^xsd:integer < ?value1
    FILTER (?value1 > "842"^^xsd:integer) 
}
ORDER BY ?label
LIMIT 10
```

Then, from this injected query, we create a provenance query to get all the relevant sources, this is for metrics.

```sparql
PREFIX bsbm-inst: <http://www4.wiwiss.fu-berlin.de/bizer/bsbm/v01/instances/>
PREFIX bsbm: <http://www4.wiwiss.fu-berlin.de/bizer/bsbm/v01/vocabulary/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX owl: <http://www.w3.org/2002/07/owl#>

SELECT DISTINCT ?product ?label
WHERE { 
    GRAPH ?tp1 { ?product rdfs:label ?label } .

    # const bsbm:ProductType7
    GRAPH ?tp2 { ?product a ?localProductType } .
    GRAPH ?tp3 { ?localProductType owl:sameAs bsbm:ProductType7 } .

    # const bsbm:ProductFeature4
    GRAPH ?tp4 { ?product bsbm:productFeature ?localProductFeature1 } . 
    GRAPH ?tp5 { ?localProductFeature1 owl:sameAs bsbm:ProductFeature4 } .

    # const bsbm:ProductFeature1
    GRAPH ?tp6 { ?product bsbm:productFeature ?localProductFeature2 } . 
    GRAPH ?tp7 { ?localProductFeature2 owl:sameAs bsbm:ProductFeature1 } .
    GRAPH ?tp8 { ?product bsbm:productPropertyNumeric1 ?value1 } . 
    
    # const "842"^^xsd:integer < ?value1
    FILTER (?value1 > "842"^^xsd:integer) 
}
ORDER BY ?label
LIMIT 10
```

### Important Notes:
- When `FITLER` constraint follows the regular expression `FILTER\s+(.*)`, it will be disabled while replacing placeholders and restored for provenance queries. If `FILTER` follows `FILTER(.*)`, it will not be disabled while replacing placeholders. 

# General Workflow
![rulegraph_batch1](https://user-images.githubusercontent.com/19567683/205608280-ea019e29-cc3f-4822-a593-c60f684a876b.png)

## Explanation
- `start_generator_container`: start a `<bsbm container>` (e.g `generator` and `sparql`) docker container in standby mode. In the case of its `generator`, this avoids the hassle of compiling and installing `watdiv`. You have to configure `volume` in `docker-compose-generator.yml` to point to your dataset folder (e.g `experiments/bsbm/model/watdiv`). In the case of its `sparql`, this avoids the hassle of installing and configuring manually virtuoso. You have to configure `volume` in `docker-compose-generator.yml` to point to the generated data folder (e.g `experiments/bsbm/model/exported`)

- `generate_<autonomous component>`: generate every  `<autonomous component>` (e.g `vendor`, `product`, and `reviewer` in `experiments/bsbm/model`) with WatDiv, following bsbm template, describe in [Template](https://github.com/mhoangvslev/RSFB/wiki/Current-idea-:-How-RSFB-work#template) part.

- `split_products`: split a product global reference into a product global reference and a product source reference.

- `agg_product_<source>`: rename global product reference into local product reference and add a `sameAs` predicate between this local product reference and the global product reference for every `<source>` file (e.g `vendor` and `person`).

- `make_virtuoso_ingest_command_for_<source>`: ingest all `<source>` (e.g `vendor` and `person`) data files to virtuoso.

- `restart_virtuoso`: restart virtuoso to avoid data loading problem.

- `ingest_virtuoso_next_batches`: add newly generating data to virtuoso after cleaning virtuoso.

- `build_value_selection_query`: take raw queries and generate a selection pool of values for placeholders, define in [Queries](https://github.com/mhoangvslev/RSFB/wiki/Current-idea-:-How-RSFB-work#queries) part.

- `exec_value_selection_query`: execute previous `value_selection_query` to have some results to inject constants in placeholders, define in [Queries](https://github.com/mhoangvslev/RSFB/wiki/Current-idea-:-How-RSFB-work#queries) part.

- `create_workload_value_selection`: create workload files for each variation of queries with all possible values.

- `instanciate_workload`: create different versions of the previous raw query and injects constants depending on the result of the previous step.

- `build_provenance_query`: add `GRAPH` clause around each triple to have all the sources of the triple contact to have the whole result.

- `exec_provenance_query`: execute the previous provenance query to have all the contacted sources for each triple, needed if we want to have the ideal execution time and relevant source contacted for each meanings query (force the source for each triple with our custom FedX engine).

- `compute_metrics`: compute all the necessary metrics from the resulting output we get (execution time and relevant source for each triple) for one batch!

- `merge_metrics`: merge all the batches metrics into one metrics file to do some statistics on it in `Realistic_Synthetic_Federated.ipynb`

# Demo

## Setup

For this demo, we have the following setup : 
- Number of shops: 3, 6, 9 (batch 0, 1, 2)
- Number of persons: 1, 2, 3
- Number of nodes: 1000
- Number of runs: 3 (3 executions per query)
- Number of queries: 12 (and 10 versions of each queries)
- All data are hosted in a single virtuoso store.
- All queries are executed using RDF4J’s FedX engine. (We modified FedX to allow the forcing of the source selection)

## Repartition of data

To have the representation of repartition of data, we first execute the following query on Virtuoso **ONLY WHEN ALL DATAS ARE DUMPED AND LOADED ON IT**: 
```sparql
SELECT ?graph (COUNT(?type) AS ?nb_types) (COUNT(?sameas) AS ?nb_sameas) ((COUNT(?object) - COUNT(?sameas) - COUNT(?type)) AS ?nb_objects) ((COUNT(?literal) - COUNT(?object)) AS ?nb_literals)
WHERE {
   {
      GRAPH ?graph {
         ?s rdf:type ?type .
      } .
      FILTER REGEX(STR(?graph), "(vendor)|(person)")
   } UNION {
      GRAPH ?graph {
         ?s owl:sameAs ?sameas .
      } .
      FILTER REGEX(STR(?graph), "(vendor)|(person)")
   } UNION {
      GRAPH ?graph {
         ?s ?p ?object .
         FILTER CONTAINS(STR(?object), "http://")
      } .
      FILTER REGEX(STR(?graph), "(vendor)|(person)")
   } UNION {
      GRAPH ?graph {
         ?s ?p ?literal
      } .
      FILTER REGEX(STR(?graph), "(vendor)|(person)")
   }
}
GROUP BY ?graph
ORDER BY ?graph
```

Once we execute this query, we can retrieve the result in csv file and build a stacked bar plot to have the repartition of the data on all sources we have :

![image](https://user-images.githubusercontent.com/97732330/211433933-b61ee072-bb99-4f0b-9078-1ad007b79c28.png)

We can see that the data follow the normal distribution law, as we set it in the previous part. 

## Graphics and their meanings

### Graphics ...

Thanks to `Realistic_Synthetic_Federated.ipynb` we can have these graphics that show us the reaction of queries execution time and relevant sources when we increase the number of sources : 

- Number of relevant sources in percentage (distinct queries)

![image](https://user-images.githubusercontent.com/97732330/211435436-cf7aede7-5373-4b4a-a6b9-3ffb2eccb676.png)

- Number of relevant sources in percentage (meaning query)

![image](https://user-images.githubusercontent.com/97732330/211435495-4578b1ab-be23-4668-80ce-63da6cf1a47f.png)

- Execution time in milliseconds (distinct queries)

![image](https://user-images.githubusercontent.com/97732330/211435580-7946a4bb-3f38-4a51-a33d-e82c2c1e2a0e.png)

- Execution time in milliseconds (meaning query)

![image](https://user-images.githubusercontent.com/97732330/211435656-b23f4efa-fd7e-4752-a237-0e84b7698ee1.png)

### ... And their meanings

For each graphic we can conclude that: If we increase the number of sources, the number of relevant sources increases such as the execution time. In opposite to the ideal relevant source algorithm, which does not exist we can just approach it the most we can, the default relevant source algorithm output getting further and further away from the ideal output.

# RSFB improvements compare to the bases idea that leads to RSFB

With RSFB we can control the number of sameAs for each shop **AND** we can control the number of products for each shop. Moreover, we have a better execution time when we generate data, something who's looks impossible with the base ideas. But the most important is we can finally compare queries between each batch! It's impossible to do this with the base ideas and its means that the current idea is the better we have ... for the moment.

# Conclusion

Generating a challenging graph for Federated Shop is itself challenging. Moreover, generating realistic and random queries depending on data and keeping them for other batches is hard like generating data with a rational execution time. But RSFB solves all of these challenging problems!