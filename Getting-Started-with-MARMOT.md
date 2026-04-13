# **Welcome to the MARMOT wiki!**

MARMOT is an R-based analysis script that helps you generate publication-ready figures from your flow cytometry data — with minimal coding effort (because you've got better things to do, right? 💫).

## **What you'll find here:**
This wiki will guide you through:
* Exporting your .fcs files from FlowJo (because nothing's worse than starting with the wrong files :wine_glass:)
* Filling in the metadata sheet without falling into the trap of typos or other small but highly annoying mistakes
* Running MARMOT yourself in RStudio — no magic spells needed
* Using the Shiny app to make your figures even prettier (yes, it's possible!)

We'll update this wiki step by step. 
Stay tuned! 

The Marmots :mountain_snow: :switzerland:

## Fill in the Metadata - Tips and Tricks
R is super sensitive to cases — let's prevent any headaches by using the correct marker names from the start!
There's an easy way to get them: export directly from FlowJo like this:
![HowToMarkerNames](https://github.com/user-attachments/assets/6ae102d1-9e7d-442f-8a5d-8c264bc80006)

---

### **1. Naming your conditions**

Condition names are used inside R — so they need to follow some simple rules:

**Do:**
- Use letters, numbers, and underscores (`_`)
- Start with a letter
- Keep names short but descriptive

**Don’t:**
- ❌ Start with a number  
- ❌ Use spaces  
- ❌ Use hyphens (`-`) or special characters  

**Examples:**
- ✅ `Control`
- ✅ `Treatment_A`
- ✅ `Hpylori_positive`
- ❌ `1st_group`
- ❌ `Treatment-A`
- ❌ `Treatment A`

💡 *Tip:* Once you choose a name — stick to it everywhere.

---

### **2. “Conditions to test” column**

This column defines the comparisons MARMOT will run.

**Format:**
condition1 over condition2

- ❗ No extra spaces — even a single one can break things

**Examples:**
- ✅ `TreatmentA over Control`
- ❌ `TreatmentA over  Control` *(double space...)*
- ❌ `TreatmentA overControl`
- ❌ `treatmentA over control` *(if your original names use capitals)*

💡 *Tip:* Copy-paste condition names instead of typing them manually.

---

### **3. Importing file names from FlowJo**

No need to type file names by hand (please don’t 😄):

**Easy way:**
1. Open your folder with the FlowJo-exported files  
2. Select the files in Finder  
3. Copy (`Cmd + C`)  
4. Paste directly into Excel  

Done. Fast, clean, no typos.

---

### **4. Triple-check everything (future you will be grateful)**

Before running MARMOT, take 1 minute to check:

- 🔁 Are condition names spelled **exactly the same everywhere**?
- 🔁 Any accidental spaces hiding somewhere?
- 🔁 Do all “conditions to test” actually exist in your condition column?
- 🔁 Do file names match your FlowJo exports 1:1?

💡 *Reality check:* Most errors come from tiny inconsistencies — not from complicated bugs.

---

If something doesn’t work… it’s *almost always* a naming issue 😉
