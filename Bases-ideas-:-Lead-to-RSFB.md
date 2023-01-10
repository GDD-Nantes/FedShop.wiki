# A little definition of metrics we used: What is a relevant source?

Relevance sources are sources that are called by a triple to find a result. 

![image](https://user-images.githubusercontent.com/97732330/211569768-ea58536b-9368-474a-b1a9-1b43274d3650.png)

For example, in the above picture, the first triple asks all sources if they have some product on them.

![image](https://user-images.githubusercontent.com/97732330/211570074-74ed6959-5aa2-4026-aa3e-9b5ae6670e9d.png)

And then, the second triple asks some source, but not all of them, if they have a product similar to `<http://www.ocp.com/Product1>`

Moreover, we need to define some derivated metrics of relevant sources: 
- `relevant_sources_selectivity`: the total number of relevant sources of a query. In the above example, we have 6 relevant sources for the first triple and 3 relevant sources for the second triple, so the `relevant_sources_selectivity` is equal to 6+3 = 9.
- `tp_specific_relevant_sources_selectivity`: the total number of **distinct** relevant sources of a query. So we do not count relevant sources who're already counted by another triple. In the above example, we have 6 relevant sources for the first triple, and 3 relevant sources for the second triple **but** these 3 relevant sources are already counted in the previous number of relevant sources' triple. So the `tp_specific_relevant_sources_selectivity` is equal to 6.