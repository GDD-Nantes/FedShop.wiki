# Federated Query Processing

We need a little context to understand the purpose of a Federated Benchmark. For example, we want to know all the US president, their party membership and news pages about them (query from [FedBench](https://ceur-ws.org/Vol-1597/PROFILES2016_paper6.pdf) paper):

```sparql
FedBench (CD3): Return all US presidents, their party membership and news pages about them.

SELECT ?president ?party ?page 
WHERE { 
   ?president rdf:type dbpedia:President .   		         #TP1
   ?president dbpedia:nationality dbpedia:United_States .        #TP2
   ?president dbpedia:party ?party .  			         #TP3
   ?x nyt:topicPage ?page .  				         #TP4
   ?x owl:sameAs ?president .                                    #TP5
}

```

We send this query to a Federated Query Engine, and it returns the result. For us, it's the same query engine as a query engine with only one source. But the Federated Query Engine do some step before returning the final result. Indeed, the Federated Query Engine first verifies if it's a valid SPARQL Query. Then, the Federated Query Engine retrieves all relevant sources for each triple. When he get all the relevant sources, who are necessary sources to answer the query, he queried all these sources. In the end, the Federated Query Engine merged with an integrated approach all these results. When it finishes, the Federated Query Engine sends the merged result to us. But all the existing Federated Query Engines do have not the same performance, because of their source selection algorithm. But how to compare them? To do this, we necessarily need a corresponding benchmark... a federated one. 

## Why a new Federated Benchmark?

Following the above table, it's necessary to have a new Federated Benchmark.

| Federated Benchmark                                   | Type                                | Limitations                                                                                            |
|-------------------------------------------------------|-------------------------------------|--------------------------------------------------------------------------------------------------------|
| FedBench<br>LargeRDFBench                             | Real Data<br>Real Queries           | [Splodge] “Lack of scalability (few hand-picked datasets and queries)”                                 |
| Partitioning SP2B (fedbench)<br>LUBM<br>BSBM (WodSim) | Synthetic Data<br>Synthetic Queries | [Splendid] “difficult to create partitions which resemble the characteristics of real world datasets.” |
| Splodge<br>QFed<br>QTree                              | Real Data<br>Synthetic Queries      | [Splodge] “hard to produce path-join queries across different datasets” (with real data)               |

The goal of RSFB have to be scalable, so with generated data to control the number of source, based on real use-cases and have a meaningful queries.

## Challenge of building a Federated Benchmark

The challenge of building a Federated Benchmark is that:
- The graph generation time have to be fast, ideally linear to the number of product generated
- Memory consumption is an issue, the generated graph may be huge
- Of course, generated data have to be realistic
- Generated queries should mix random queries and shop navigation queries
- Automatic running of benchmark with automatic production of results can also be challenging

# A little definition of metrics we used: What is a relevant source?

Relevance sources are sources that are called by a triple to find a result. 

![image](https://user-images.githubusercontent.com/97732330/211569768-ea58536b-9368-474a-b1a9-1b43274d3650.png)

For example, in the above picture, the first triple asks all sources if they have some product on them.

![image](https://user-images.githubusercontent.com/97732330/211570074-74ed6959-5aa2-4026-aa3e-9b5ae6670e9d.png)

And then, the second triple asks some source, but not all of them, if they have a product similar to `<http://www.ocp.com/Product1>`

Moreover, we need to define some derivated metrics of relevant sources: 
- `relevant_sources_selectivity`: the total number of relevant sources of a query. In the above example, we have 6 relevant sources for the first triple and 3 relevant sources for the second triple, so the `relevant_sources_selectivity` is equal to 6+3 = 9.
- `tp_specific_relevant_sources_selectivity`: the total number of **distinct** relevant sources of a query. So we do not count relevant sources who're already counted by another triple. In the above example, we have 6 relevant sources for the first triple, and 3 relevant sources for the second triple **but** these 3 relevant sources are already counted in the previous number of relevant sources' triple. So the `tp_specific_relevant_sources_selectivity` is equal to 6.

## How we can get ideal relevant sources?

Consider the following query:

```sparql
SELECT ?product
WHERE {
   ?vendor ocp:sell ?product .
   ?product owl:sameAs <http://www.ocp.com/Product1>
}
```

To get the ideal relevant sources of each triple, we first build a new query by adding `GRAPH` clauses around each triple:

```sparql
SELECT ?product
WHERE {
   GRAPH ?tp1 { ?vendor ocp:sell ?product } .
   GRAPH ?tp2 { ?product owl:sameAs <http://www.ocp.com/Product1> }
}
```

And we replace the current `SELECT` clause with a new `SELECT DISTINCT` clause with for variables all the graphs variables:

```sparql
SELECT DISTINCT ?tp1 ?tp2
WHERE {
   GRAPH ?tp1 { ?vendor ocp:sell ?product } .
   GRAPH ?tp2 { ?product owl:sameAs <http://www.ocp.com/Product1> }
}
```

The result of this query is that:

| tp1   | tp2   |
|-------|-------|
| Shop1 | Shop1 |
| Shop1 | Shop2 |
| Shop1 | Shop4 |
| Shop2 | Shop1 |
| Shop2 | Shop2 |
| Shop2 | Shop4 |
| Shop3 | Shop1 |
| Shop3 | Shop2 |
| Shop3 | Shop4 |
| Shop4 | Shop1 |
| Shop4 | Shop2 |
| Shop4 | Shop4 |
| Shop5 | Shop1 |
| Shop5 | Shop2 |
| Shop5 | Shop4 |
| Shop6 | Shop1 |
| Shop6 | Shop2 |
| Shop6 | Shop4 |

Then we apply `DISTINCT` on each column:

| tp1   | tp2   |
|-------|-------|
| Shop1 | Shop1 |
| Shop2 | Shop2 |
| Shop3 | Shop4 |
| Shop4 |  |
| Shop5 |  |
| Shop6 |  |

The above result is **all sources contact** for **each triple**.

- **IMPORTANT:** The above content is the previous approach we have. Indeed, the only purpose of the following content is to show why our current idea is the best and **necessary** if we want to build a good Federated Benchmark.

# First idea: Data Partitioning

## Explanation

The first idea of building a federated benchmark is to generate only one file with [gMark](https://arxiv.org/pdf/1511.08386.pdf) with multiple `Vendor` and split all the triple to `Vendor`. One shop corresponds to one `Vendor` and all the linked triples are on the `Vendor`'s site. The other triples that are not linked to the `Vendor`'s site are considered as shared between all sites. If two `Vendor` sell the same `Product`, we add the sameAs predicate between these 2 `Product`. In the end, we have n+1 named graphs (n `Vendor` and 1 shared entities named graph). Moreover, with a config file, we tell to our custom FedX engine to consider a named graph as an endpoint, and all the named graphs and associate triples are stored in Virtuoso.

For the queries, [gMark](https://arxiv.org/pdf/1511.08386.pdf) generates them, depending on generated data. Moreover, [gMark](https://arxiv.org/pdf/1511.08386.pdf) allowed us to specify the number of triples in a single query, the shape of a query, and other things. You can check this in their [GitHub](https://github.com/gbagan/gmark). But, it generates only queries with variables, and so with no constants or filter clauses. So we add constants depending on query results and pick one random data from the output, and replace the corresponding variable with a constant, pick up earlier. This allows queries to have some constants **and** return results. Moreover, the reason why we add constants to queries is that with only variables, a query always contacts all available sources, so we cannot see anything for relevant sources. So it was necessary to add constants to queries to see the evolution of contacted sources with a growing number of sources.

Below, we can see an example of a generated query:

```sparql
PREFIX : <http://example.org/>
PREFIX owl: <http://www.w3.org/2002/07/owl#>
SELECT DISTINCT ?x0 ?x1
WHERE {
   ?x0 owl:sameAs ?x1 .
   ?x0 owl:sameAs ?x2 .
   ?x1 owl:sameAs ?x3 . 
}
```

Become this query with constants:

```sparql
PREFIX : <http://example.org/>
PREFIX owl: <http://www.w3.org/2002/07/owl#>
SELECT DISTINCT ?x1
WHERE {
   <http://example.org/s1169/OtherProduct_1081> owl:sameAs ?x1 .
   <http://example.org/s1169/OtherProduct_1081> owl:sameAs ?x2 .
   ?x1 owl:sameAs ?x3 .
}
```

Then, we apply the [ideal relevant sources algorithm](https://github.com/mhoangvslev/RSFB/wiki/Bases-ideas-:-Lead-to-RSFB#how-we-can-get-ideal-relevant-sources) and we execute the query on our custom FedX engine with force relevant sources (and so with no execution of FedX algorithm) for each triple with the result we get in the previous step. So we have the ideal execution time and the number of relevant sources we want, we cannot get but we just can approach this performance.

Moreover, we execute the query on our custom FedX engine without the force-relevant sources, and so with the execution of the FedX algorithm.

## Experiments

### Setup

The following experiments have this setup:
- Number of shops: 20, 40, 60, 80, 100
- Number of nodes: 10000
- Number of runs: 3 (3 executions per query)
- Number of queries: 20
- All data are hosted in a single virtuoso store.
- All queries are executed using RDF4J’s FedX engine. (We modified FedX to allow the forcing of the source selection)

### Graphics and their meanings

#### Graphics ...

The following graphic present the repartition of data for this experiment.

![image](https://user-images.githubusercontent.com/97732330/211585302-2e087d6f-c69c-4af4-8c85-c95441ce9f5a.png)

The following graphic is to compare the number of relevant sources (source selection is not correct) called of all queries for each batch.

![image](https://user-images.githubusercontent.com/97732330/211585424-db5683d0-22eb-4050-9f22-8af129c87ee5.png)

The following graphic is to compare the execution time in milliseconds of all queries for each batch.

![image](https://user-images.githubusercontent.com/97732330/211585542-3470796a-01d9-466e-806c-0f932d094ba8.png)

#### ... and their meanings

We cannot compare each batch between them because it's hard to keep similar queries between different batches of the benchmark and the injection of constants are not consistent.

## Limitation

The limitation of this approach is the following points:
- We cannot control the number of sameAs predicates for each site. It's hard with [gMark](https://arxiv.org/pdf/1511.08386.pdf) to generate consistent data.
- We cannot compare queries per batch the execution time and the number of source selection per triple because of generation of queries depend on data, regenerated for each batch for good data partitioning. Moreover, the injection of constant is not consistent.
- The generation of data takes a huge time. The propagation of domains through the data is quite inefficient (BFS propagation).

# Second idea: Data Alignment

## Difference between the Data Partitioning Strategy and the Data Alignment Strategy

The main difference between the Data Partitioning Strategy and the Data Alignment Strategy is the generation of data. Indeed, we keep the same evaluation workflow, but the generation workflow is quite different. And we explain this difference. 

### Partitioning to Replication + Alignment

In the first strategy, we generate with [gMark](https://arxiv.org/pdf/1511.08386.pdf) only one file and then we split it into different `Vendor`'s sites. In the second strategy, we generate with [gMark](https://arxiv.org/pdf/1511.08386.pdf) n files, n is the number of `Vendor`'s sites we want to have. This allows us to better control the repartition of data, things we cannot do in the previous strategy. To link all these files, we need to **replicate** some `Product` on another file. On this other file, we add a sameAs triple, and the sub-graph link to the replicated `Product`.

## Experiments

### Setup

The following experiments have this setup:
- Number of shops: 10, 50 (initially, we have 100 shops too, but it take a too long time to execute)
- Number of nodes: 100000
- Number of runs: 3 (3 executions per query)
- Number of queries: 20
- All data are hosted in a single virtuoso store.
- All queries are executed using RDF4J’s FedX engine. (We modified FedX to allow the forcing of the source selection)

### Graphics and their meanings

#### Graphics ...

The following graphic present the repartition of data for this experiment.

![image](https://user-images.githubusercontent.com/97732330/211597930-591b82da-ff37-4d54-96fc-c8d7cb1599d3.png)

The following graphic is to compare the number of relevant sources (source selection is not correct) called of all queries for each batch.

![image](https://user-images.githubusercontent.com/97732330/211598044-78e64ca0-8cad-4cba-aee5-f328d64b1d88.png)

The following graphic is to compare the execution time in milliseconds of all queries for each batch.

![image](https://user-images.githubusercontent.com/97732330/211598206-7634a2fe-834e-4453-975d-4de9328b098f.png)

#### ... and their meanings

We cannot compare each batch between them because it's hard to keep similar queries between different batches of the benchmark and because we have only 2 points on graphics...

## Limitation

We have the same problems as the first strategy, but in this case, we can now control the repartition of data across all shops.