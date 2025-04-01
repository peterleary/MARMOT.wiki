# Choosing k, Selecting Algorithms, and More

On this Wiki page, you'll find general recommendations for designing experiments with MARMOT. These guidelines are based on our **own experiences** and should be adapted to your specific needs – they are not set in stone. :rock:

## Which dimensionality reduction (DR) algorithm should I use?

While the big DR debate of 2023/2024 has subsided somewhat, these Swiss marmots remain steadfastly neutral on the topic. All DR results can very easily be influenced by the markers, transformations and cofactors, and DR-specific settings used. We use DRs mostly for QC (identifying cells that escaped our gating) and to aid with cluster labelling, and we try to avoid over-interpreting the ordination of our cells.

## What is the best clustering algorithm?

They're all great! We would suggest running multiple versions of the pipeline so you can try more than one! Anecdotally, that is to say without any attempt at scientific explanations for these observations, we find that FlowSOM is fast but can sometimes be stubborn about not sub-clustering certain populations, Rphenograph is slow but looks more similar to scRNA methods with its clustering, and PARC seems to be some sort of middle ground. FastPG is super fast but as far as we can tell, it seems to have some issue with seeds meaning it's not reproducible. 

Try saving multiple versions of the metadata file where you've selected different clustering methods, run the pipeline with a different `title`, and compare the results. Ideally, the same trends and patterns will be present! 

## How do I choose the optimal k-value for clustering?

Choosing the right **k-value** (to define the number of clusters) is a key step in clustering analysis, but there is no one-size-fits-all answer. The best choice depends on your dataset, biological context, and the goals of your analysis.

In general, it’s often better to **slightly over-cluster** (creating more clusters than necessary) and then merge similar clusters later based on biological relevance and marker expression. This approach ensures that important distinctions are not lost due to overly coarse clustering.

To help with this decision, MARMOT includes a **K-tree**, which provides an overview of how clustering changes as k increases. By examining the K-tree, you can track cluster stability and determine an optimal k-value based on how consistent cell groupings remain across different parameter settings.

If you are using a clustering algorithm that relies on nearest-neighbor or metacluster values, you should check whether the clusters remain stable across different values. If clusters shift dramatically, it may indicate that your k-value is too high or too low.

In short:

✔️ **Use even numbers for FlowSOM and odd numbers for Phenograph/PARC.**

✔️ **Start with a slightly higher k** to capture fine-grained differences.

✔️ **Use the K-tree** to visualize clustering stability.

✔️ **Merge clusters post-hoc** based on biological markers and relevance.

✔️ **Check cluster consistency** across different settings.


This way, you avoid both under-clustering (losing meaningful distinctions) and over-clustering (creating unnecessary complexity).



