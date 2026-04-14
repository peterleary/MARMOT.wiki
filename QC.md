## **flowAI & PeacoQC (Quality Control)**

- Designed for **automated quality control** of flow cytometry data  
- Detect and remove problematic events before downstream analysis  
#

#### **flowAI**
- Detects anomalies based on:
  - flow rate irregularities  
  - signal instability over time  
  - abrupt intensity changes  

👉 Useful for identifying technical artefacts during acquisition  
(e.g. clogs, pressure fluctuations, unstable signal)


#### **PeacoQC**
- Uses density-based approaches to detect **low-quality events**  
- Particularly effective at removing:
  - signal drift  
  - low-quality tails  
  - unstable acquisition regions  

👉 We experienced it often as more "aggressive" than flowAI  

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