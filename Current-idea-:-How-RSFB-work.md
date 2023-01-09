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

BSBM is originally a single-source dataset. In order to have many sources for federated context, we have to partition the schema.
Realistically, `Product` and `Vendor` can exist independently. A `Product` is manufactured by many `Producer` and has many `ProductFeature` and `ProductType` so they can be generated from the same template, thus forming the `Product Dataset`. Similarly, an `Offer`is proposed by a `Vendor` so they can be in the same template, thus forming the `Vendor Dataset`. An `Offer` concerns a `Product`, so `Product` also appear in the Vendor Dataset, but only as a reference. The association `bsbm:product` is an **interlink** between two datasets.

Here is a snippet of Product configuration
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

</type>

// ----- Product ----- //

<type> ocp:Product {%product_id}

<pgroup> 1.0
#predicate rdfs:label string
</pgroup>

<pgroup> 1.0
#predicate rdfs:comment string
</pgroup>
```

- **IMPORTANT:** `{%producer_n}` and {%product_id} is the placeholder name for the configuration file, and their values will be injected into the template to form a functioning WatDiv config file.

Let's take a look at the template for `Vendor Dataset`:
- You can see that the same `{%product_n}` is re-used here for ease of reference later.
- There is only 1 vendor. This is because we want WatDiv to generate 1 vendor at a time, and defer the task of generating many vendors to the final users, thus we can control the number of sources.
- There is no predicate in `Product`. This is because `Product` is only used as a reference, as discussed previously. 

```xml
// ----- Product ----- //

<type> ocp:Product {%product_n}
</type>


// ----- Vendor ----- //
<type> shop:Vendor 1

<pgroup> 1.0
#predicate rdfs:label string
</pgroup>

<pgroup> 1.0
#predicate rdfs:comment string
</pgroup>

</type>

// ----- Offer ----- //
<type> shop:Offer {%offer_n}

<pgroup> 1.0
#predicate bsbm:price integer
</pgroup>

</type>

// [1] shop:Offer is related to [1] ocp:Product (drawn with a ZIPFIAN) with the probability 1.0 
#association shop:Offer bsbm:product ocp:Product 2 1 1.0 ZIPFIAN

// [1] shop:Offer is related to [1] shop:Vendor (drawn with a ZIPFIAN) with the probability 1.0 
#association shop:Offer bsbm:vendor shop:Vendor 2 1

```
## Configuration

The config allows users to control the cardinality of instances, defined in the templates (see [Template](https://github.com/mhoangvslev/RSFB/wiki/BSBM-dataset#template)).

It is a yaml file, with some specific features.

```yaml
product:
  template: "bsbm-product.template"
  scale_factor: 1
  params:
    # type
    product_id: 100
    producer_n: 200
    feature_n: 70
    prod_type: 60
    # pgroup
    # assocation

vendor:
  template: "bsbm-vendor.template"
  scale_factor: 1
  params:
    product_n: ${product.params.product_id} # Reuse the same number in "product" section
    offer_n: 50
    #vendor_n: 10
```

## Queries
The queries are modified clones of the original [BSBM queries](http://wbsg.informatik.uni-mannheim.de/bizer/berlinsparqlbenchmark/spec/ExploreUseCase/index.html#querymixes) where annotations are used to mark constants for replacement downstream.

Let's take a look at the `q01.sparql`:
```sparql
PREFIX bsbm-inst: <http://www4.wiwiss.fu-berlin.de/bizer/bsbm/v01/instances/>
PREFIX bsbm: <http://www4.wiwiss.fu-berlin.de/bizer/bsbm/v01/vocabulary/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>

SELECT DISTINCT ?product ?label
WHERE { 
    ?product rdfs:label ?label .
    
    # const ?ProductType
    ?product a ?ProductType .

    # const ?ProductFeature1
    ?product bsbm:productFeature ?ProductFeature1 . 

    # const ?ProductFeature2
    ?product bsbm:productFeature ?ProductFeature2 . 
    ?product bsbm:productPropertyNumeric1 ?value1 . 
    
    # const ?constValue1 < ?value1
	FILTER (?value1 > ?constValue1) 
}
ORDER BY ?label
LIMIT 10
```

`# const ?ProductType` tells the `query_tranformer` to replace `?ProductType` with any result after executing this query.
`# const ?constValue1 < ?value1` tells the `query_tranformer` to replace `?constValue1` any value that is smaller than `?value1`.

### Important Notes:
- When `FITLER` constraint follows the regular expression `FILTER\s+(.*)`, it will be disabled while replacing placeholders and restored for provenance queries. If `FILTER` follows `FILTER(.*)`, it will not disabled while replacing placeholders. 

# General Workflow
![rulegraph_batch1](https://user-images.githubusercontent.com/19567683/205608280-ea019e29-cc3f-4822-a593-c60f684a876b.png)

## Explanation
- `start_generator_container`: start a `watdiv` docker container in standby mode. This is to avoid the hassle of compiling and installing `watdiv`. You have to configure `volume` in `docker-compose.yml` to point to your dataset folder (e.g `bsbm`).

- `generate_<autonomous component>`: generate every  `<autonomous component>` (e.g `vendor`, `product` and `reviewer` in `bsbm`). In this step, 