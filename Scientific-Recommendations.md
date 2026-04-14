# Choosing k, Selecting Algorithms, and More

On this Wiki page, you'll find general recommendations for designing experiments with MARMOT. These guidelines are based on our **own experiences** and should be adapted to your specific needs – they are not set in stone. :rock:

---

## Which dimensionality reduction (DR) algorithm should I use?

While the big DR debate of 2023/2024 has subsided somewhat, these Swiss marmots remain steadfastly neutral on the topic. 

All DR results are highly sensitive to:
- marker selection  
- data transformation and cofactors  
- algorithm-specific parameters 

We use DRs mostly for QC (identifying cells that escaped our gating) and to aid with cluster labelling, and we try to avoid over-interpreting the ordination of our cells.

### Practical recommendations

In practice, we have found that different algorithms emphasise different aspects of the data:

#### **t-SNE**
- Strongly emphasises **local structure**  
- Pulls nearest neighbours tightly together  
- Highlights **fine-grained subpopulations**  

👉 We prefer t-SNE when investigating subtle heterogeneity within a population  
(e.g. identifying subpopulations within Tregs)

#### **UMAP / PaCMAP**
- Better preserves aspects of the **global structure**  
- Maintains relationships between broader cell lineages  
- Produces more **coherent “islands” of major populations**  

👉 We prefer UMAP or PaCMAP for broader datasets  
(e.g. CD45⁺ cells), where distinct populations such as:
- CD4 T cells  
- macrophages  
- B cells  

should form clearly separated clusters

#
💡 No single DR method is “correct” — the choice depends on your biological question.  
We recommend trying multiple approaches and using them as **complementary views**, rather than relying on a single embedding.

---

## What is the best clustering algorithm?

They're all great! We would suggest running multiple versions of the pipeline so you can try more than one! Anecdotally, that is to say without any attempt at scientific explanations for these observations, we find that FlowSOM is fast but can sometimes be stubborn about not sub-clustering certain populations, Rphenograph is slow but looks more similar to scRNA methods with its clustering, and PARC seems to be some sort of middle ground. FastPG is super fast but as far as we can tell, it seems to have some issue with seeds meaning it's not reproducible. (This issue is addressed in **MFastPG**, which improves reproducibility. Still, it remains the marmots’ least favourite clustering approach.)

💡 Run multiple versions of the metadata file where you've selected different clustering methods (using a different "title") and compare the results. Ideally, the same trends and patterns will be present! 

---

## How do I choose the optimal k-value for clustering?

Choosing the right **k-value** (to define the number of clusters) is a key step in clustering analysis, but there is no one-size-fits-all answer. The best choice depends on your dataset, biological context, and the goals of your analysis.

In general, it’s often better to **slightly over-cluster** (creating more clusters than necessary) and then merge similar clusters later based on biological relevance and marker expression. This approach ensures that important distinctions are not lost due to overly coarse clustering.

To help with this decision, MARMOT includes a **K-tree**, which provides an overview of how clustering changes as k increases. By examining the K-tree, you can track cluster stability and determine an optimal k-value based on how consistent cell groupings remain across different parameter settings.

If you are using a clustering algorithm that relies on nearest-neighbor or metacluster values, you should check whether the clusters remain stable across different values. If clusters shift dramatically, it may indicate that your k-value is too high or too low.

In short:

✔️ **Use even numbers for FlowSOM and odd numbers for Phenograph/PARC.**

✔️ **Start with a slightly higher k** to capture fine-grained differences.

✔️ **Use the K-tree** to visualise clustering stability.

✔️ **Merge clusters post-hoc** based on biological markers and relevance.

✔️ **Check cluster consistency** across different settings.


This way, you avoid both under-clustering (losing meaningful distinctions) and over-clustering (creating unnecessary complexity).

---
## How do I know what cofactors to use? 

The dreaded question in high dimensional flow cytometry. The marmots ventured far and wide to get a good answer for this, and you will see in the example metadata included in the pipeline that, for spectral data, a single value of 2500 was chosen for every marker. This is not an endorsement of such an approach per se, and we would strongly encourage users to explore ways such as toying with different cofactors in tools such as Cytobank. 

In the HTML report, for each marker, there are a series of histograms showing the effects of a range of cofactors on the transformed count distributions. You can use these to determine if you over- over under-transformed. Remember, you're generally looking for bimodal distribution around zero, depending on the marker. Three peaks, you probably undertransformed; one peak, probably over. Maybe it looks like one peak near zero, but actually there are a few positive cells in that right tail. 

We are **very** interested to hear any and all ways people are determining cofactors. Please reach out to us with your suggestions so we can help build a consensus approach.

Furthermore, if people are interested in using bi-ex instead of arcsin, we would be very interested to hear about this and explore adding this to the pipeline based on your experiences. 

---
## What about the QC?

#### **flowAI & PeacoQC (Quality Control)**

- Designed for **automated quality control** of flow cytometry data  
- Detect and remove problematic events before downstream analysis  
#

##### **flowAI**
- Detects anomalies based on:
  - flow rate irregularities  
  - signal instability over time  
  - abrupt intensity changes  

👉 Useful for identifying technical artefacts during acquisition  
(e.g. clogs, pressure fluctuations, unstable signal)


##### **PeacoQC**
- Uses density-based approaches to detect **low-quality events**  
- Particularly effective at removing:
  - signal drift  
  - low-quality tails  
  - unstable acquisition regions  

👉 We experiences it often as more "aggressive" than flowAI  

#

### Our perspective

Both tools can be very useful, especially for large or heterogeneous datasets.  

However:

- QC steps can **substantially alter your data**  
- Over-filtering may remove biologically relevant rare populations  

👉 The marmots therefore:
- recommend using QC tools BUT **with care**  
- encourage **visual inspection before and after filtering**  

#
💡 QC tools like flowAI and PeacoQC can improve data quality, but they should **support**, not replace, careful gating and biological judgement.