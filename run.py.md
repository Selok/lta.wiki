```python
import pandas as pd
import matplotlib.pyplot as plt
from adjustText import adjust_text

from lta.cores.cpa.clustering.hierarchical import HierarchicalClustering
from lta.cores.cpa.normalizer.pca import PrincipalComponentAnalysis


lipid = pd.read_csv("output\switch_lipid_classes.csv", header=[0, 1], index_col=0)
lipid = lipid.transpose()

lipid_principal = PrincipalComponentAnalysis().normalize(lipid)
lipid_clustered = HierarchicalClustering(number_clusters=2).cluster(lipid_principal)
d = lipid_principal.to_numpy()
x = d[:, 0]
y = d[:, 1]
fig, ax = plt.subplots()
ax.scatter(d[:, 0], d[:, 1], c=lipid_clustered, cmap="rainbow")
texts = []
for i, index in enumerate(lipid_principal.index):
    texts.append(plt.text(x[i], y[i], " ".join(index), size=6))
adjust_text(texts, x=x, y=y, autoalign='y',
            force_points=0.15,
            arrowprops=dict(arrowstyle="->", color='r', lw=0.5))
fig.savefig("output\switch_lipid_classes.png")
```