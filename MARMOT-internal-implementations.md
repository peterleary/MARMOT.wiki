## MARMOT internal implementations (M- methods)

MARMOT provides internal R-based implementations of several algorithms:

- **Mparc**
- **Mpacmap**
- **Mphenograph**
- **MfastPG**

These are **convenience reimplementations** bundled with MARMOT to ensure that the pipeline runs out of the box, even if external dependencies are not installed.

---

#### ⚠️ Important notes

- These implementations are intended as **fallback options only** (for now) 
- Results may **differ slightly from the original methods**,  although in our experience so far they have been highly comparable.

---

#### Recommendation

For **production analyses** and maximum reproducibility, we recommend installing the full external implementations via:

```r
MARMOT::install_marmot_extras()
```