# qGrass

Data and Supporting Information for the paper *A Quantum-Accelerated Grassmannian Framework for Data Analysis*.

- `Supporting Information.pdf`: Supporting Information of the paper
- `synthetic_point_clouds/`: data for the synthetic example

## Synthetic point clouds

Each cloud is a set of points in the unit ball of three-dimensional space. The task is to decide whether the cloud
has a pore, a thin cylinder that contains fewer points (label 1), or is uniform (label 0).

| File | Points per cloud (about) | Clouds |
|---|---|---|
| `clouds_N11000.npz` | 11,000 | 40 |
| `clouds_N22000.npz` | 22,000 | 40 |
| `clouds_N44000.npz` | 44,000 | 6 |

```python
import numpy as np

data = np.load("synthetic_point_clouds/clouds_N22000.npz")
points = data["cloud_00"]     # shape (number of points, 3)
label = data["label"][0]      # 0 = uniform, 1 = with a pore
```

`invariants.csv` lists the invariants of the persistent Laplacians for the first two sets, one row per cloud and scale.
`E` and `E1` are the smallest positive eigenvalues of order zero and order one.

## License

The data are available under the [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) license.
