## How do I know what cofactors to use? 

The dreaded question in high dimensional flow cytometry. The marmots ventured far and wide to get a good answer for this, and you will see in the example metadata included in the pipeline that, for spectral data, a single value of 2500 was chosen for every marker. This is not an endorsement of such an approach per se, and we would strongly encourage users to explore ways such as toying with different cofactors in tools such as Cytobank. 

In the HTML report, for each marker, there are a series of histograms showing the effects of a range of cofactors on the transformed count distributions. You can use these to determine if you over- over under-transformed. Remember, you're generally looking for bimodal distribution around zero, depending on the marker. Three peaks, you probably undertransformed; one peak, probably over. Maybe it looks like one peak near zero, but actually there are a few positive cells in that right tail. 

We are **very** interested to hear any and all ways people are determining cofactors. Please reach out to us with your suggestions so we can help build a consensus approach.

Furthermore, if people are interested in using bi-ex instead of arcsin, we would be very interested to hear about this and explore adding this to the pipeline based on your experiences. 
