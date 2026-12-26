# ML Lab 6: Clustering, anomaly detection, and PCA

The completed lab is in [`Lab_6.ipynb`](Lab_6.ipynb), with code, outputs and explanations.

## Contents

- Tasks A-B: inspection, median imputation and standardization
- Tasks C-D: k-means (k = 2 to 8), elbow, silhouette and cluster profiles
- Task E: Ward hierarchical clustering and dendrogram
- Task F: PCA variance, 2D plot and loadings
- Task G: Isolation Forest anomaly detection and its limits
- Reflection questions and conclusion

## Main results

- Elbow and silhouette both suggest k = 4 (silhouette 0.52).
- Ward clustering agrees closely with k-means (adjusted Rand index 0.95).
- The first two principal components retain 90.7% of the variance.
- 22 of 725 transaction cases are flagged at an assumed 3% contamination. A flag is not proof of wrongdoing.

## Running it

The datasets are not included. Put these files in a `datasets` folder beside the notebook:

- `service_usage_unsupervised_900.csv`
- `transaction_patterns_anomaly.csv`

Then:

```
pip install -r requirements.txt
jupyter notebook Lab_6.ipynb
```
