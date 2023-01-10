# Typical use case

![image](https://user-images.githubusercontent.com/97732330/211558884-b61b1e41-3be8-4b16-8252-d397ef7783ea.png)

In the above picture, we can see that Google Shopping offers for sale some printers from other sellers (like Amazon or Ali Express for example). But it's not free and sellers need to pay Google to put their products into Google's shop, so it's a centralized version of a shop. But we want to have a **decentralized** version of a shop. But how to build a decentralized shop (called Federated Shop)? To build this, we need to have a federated query engine to ask a virtual shop, composes of all real shops. Many tentatives exist to answer this question, but we cannot compare them properly and we cannot see if they scale or not for a lot of shops. So to compare them and check if they scale, we need a benchmark, and it's the purpose of Realistic Synthetic Federated Benchmark (RSFB).

# State of Art

Some benchmarks exist to compare the performance of federated query engines: 
- [FedBench](https://link.springer.com/chapter/10.1007/978-3-642-25073-6_37) and [LargeRDFBench](https://www.sciencedirect.com/science/article/abs/pii/S1570826817300719): Real data and queries, so they have a lack of stability, according to [Splodge paper](https://link.springer.com/content/pdf/10.1007/978-3-642-35176-1_8.pdf)
- [Partitioning SP2B](https://arxiv.org/abs/0806.4627), [LUBM](http://www.cse.lehigh.edu/~heflin/courses/sw-2010/lubm-wsj-final.pdf) and [BSBM](https://www.researchgate.net/publication/220123872_The_Berlin_SPARQL_benchmark): Synthetic data and queries, so they have difficult to create partitions which resemble the characteristics of real world datasets, according to [Splendid paper](https://ceur-ws.org/Vol-782/GoerlitzAndStaab_COLD2011.pdf)
- [Splodge](https://link.springer.com/content/pdf/10.1007/978-3-642-35176-1_8.pdf), [QFed](https://www.researchgate.net/publication/266767361_QFed_Query_Set_For_Federated_SPARQL_Query_Benchmark) and [QTree](https://halma.mpi-inf.mpg.de/intranet/ag5/ag5publ.nsf/e127ff338913b2a3c12565f4005ef860/6ae40afd21fae2dac12576b7004e7a02/$FILE/www2010.pdf): Real data and synthetic queries, so they have difficulties producing path-join queries across different datasets, according to [Splodge paper](https://link.springer.com/content/pdf/10.1007/978-3-642-35176-1_8.pdf)

