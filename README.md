# qGrass

Data for the synthetic example of the paper *Quantum-Accelerated Grassmannian Frameworks for Data Analysis*
(manuscript in preparation).

## Synthetic point clouds

Each data object is a finite set of points in the unit ball of three-dimensional space and belongs to one of
two classes:

- **label 0, uniform:** the points are drawn uniformly from the ball;
- **label 1, with a pore:** inside a thin cylinder that crosses the ball only 30% of the points are kept.

The task is to decide whether a cloud has a pore. The axis of the pore has a random direction and passes within
distance 0.3 of the center, and every cloud is randomly rotated. The number of points of a cloud is `N0 * v`,
with `v` uniform on [0.95, 1.05] for both classes, and the pore has radius `0.75 * (45 / N0)^(1/3)`.

| File in `synthetic_point_clouds/` | N0 | Clouds | Pore radius | Use in the paper |
|---|---|---|---|---|
| `clouds_N11000.npz` | 11,000 | 40 (20 per class) | 0.120 | simulation of the quantum algorithm, choice of the subspace dimension, costs (clouds 0-23) |
| `clouds_N22000.npz` | 22,000 | 40 (20 per class) | 0.095 | classification, costs (clouds 0-5) |
| `clouds_N44000.npz` | 44,000 | 6 (3 per class) | 0.076 | costs (clouds 1-5) |

Each `.npz` file contains

- `cloud_00`, `cloud_01`, ...: arrays of shape (number of points, 3), the coordinates of the points;
- `label`: the class of each cloud (0 or 1);
- `seed`: the seed of the random number generator for each cloud.

```python
import numpy as np

data = np.load("synthetic_point_clouds/clouds_N22000.npz")
points = data["cloud_00"]     # shape (number of points, 3)
label = data["label"][0]      # 0 = uniform, 1 = with a pore
```

### Invariants

`synthetic_point_clouds/invariants.csv` lists the invariants of the persistent Laplacians of the Vietoris-Rips
complexes for N0 = 11,000 and 22,000, computed with classical eigensolvers. There is one row for each cloud and
each of the six scales.

| Column | Meaning |
|---|---|
| `N0`, `cloud`, `label` | size, index and class of the cloud |
| `scale` | index of the scale, 0 to 5 |
| `mean_neighbors` | expected number of neighbors of a point in a uniform cloud: 60, 64, 68, 72, 76, 80 |
| `radius` | scale of the complex, `(mean_neighbors / N0)^(1/3)` |
| `beta0` | number of connected components |
| `E` | smallest positive eigenvalue of the persistent Laplacian of order zero |
| `MEANP`, `STDP` | mean and standard deviation of the positive eigenvalues of order zero |
| `E1` | smallest positive eigenvalue of the persistent Laplacian of order one, on the largest connected component |
| `beta1` | number of zero eigenvalues of order one, on the largest connected component |

## License

The data are available under the [Creative Commons Attribution 4.0 International license](https://creativecommons.org/licenses/by/4.0/) (CC BY 4.0).
