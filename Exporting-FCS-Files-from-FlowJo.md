# Exporting FCS Files from FlowJo

Follow these steps to export gated populations as `.fcs` files for use in MARMOT.
![HowToGetFCS](https://github.com/user-attachments/assets/67f7bb1f-50b4-48b3-8553-e9960737a045)

---

## Step-by-step guide

1. **Select the correct group**  
   Make sure you are working within the correct group (or *All Samples*, if appropriate).

2. **Navigate to your population of interest**  
   Go to the population you want to export (e.g. *Live CD45⁺ lymphocytes*).  
   - If you only need a subset (e.g. B cells), select the corresponding **subpopulation gate**.

3. **Select equivalent populations across samples**  
   - Right-click on the population  
   - Click **“Select Equivalent Nodes”**  
   → This selects the same population for all samples in your workspace

4. **Export the population**  
   - Right-click again on the now-selected populations  
   - Choose **Export → Concatenate Populations**

5. **Choose output location**  
   Select your desired file destination.

6. **Optional: Downsampling (recommended for large datasets)**  
   - You can export:
     - **All cells** (default), or  
     - A **downsampled subset**  
   - ⚠️ If you have very large datasets (millions of cells), downsampling is recommended to avoid performance issues later

---

## 💡 Tips

- Exported `.fcs` files will contain **only the gated population**, not the full dataset  
- Keep all exported files in a **single folder** (this is important for MARMOT)  
- Use consistent gating across samples to ensure comparability  