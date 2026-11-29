# Joint-Embedding Predictive Architectures: A Review with Emphasis on Time-Series Forecasting

**Author:** Shanay Verma

A review of JEPA research from 2022 to 2026, with an emphasis on time-series forecasting.

- [Paper (PDF)](JEPA_Review_Time_Series_Forecasting.pdf)
- [CV (PDF)](Shanay_Verma_CV.pdf)

## Abstract

Joint-embedding predictive architectures (JEPAs) learn by predicting the representation of missing or future inputs rather than reconstructing raw values, a property well suited to noisy sensor data. This paper reviews JEPA research from 2022 to 2026 with an emphasis on time-series forecasting. We trace the shift from heuristic collapse prevention, based on exponential-moving-average target encoders and variance-covariance penalties, to a single principled regularizer, Sketched Isotropic Gaussian Regularization (SIGReg). We then organize time-series JEPAs into four lines of work: representation learning, physics-informed latent prediction, distributed energy forecasting, and action-conditioned world models. Comparing 13 representative methods and the benchmarks they use, we find that (i) SIGReg is increasingly replacing moving-average target encoders across modalities, (ii) the benefit of JEPA pretraining for forecasting depends strongly on the backbone architecture, and (iii) physical knowledge has so far entered the latent space through observed physical variables rather than governing equations. We conclude with seven open directions, including embedding governing equations in the latent state and comparing regularizers head-to-head on shared time-series benchmarks.
