# Adaptive Approaches toward Fully Incremental Prediction Interval for Data Stream Regression

This repository accompanies the manuscript **“Adaptive Approaches toward Fully Incremental Prediction Interval for Data Stream Regression”**, an extended version of our earlier work presented at *PAKDD 2024*:

> Yibin Sun, Bernhard Pfahringer, Heitor Murilo Gomes, and Albert Bifet (2024).  
> *Adaptive Prediction Interval for Data Stream Regression.*  
> The Pacific-Asia Conference on Knowledge Discovery and Data Mining (PAKDD 2024).

The project is developed upon the **Massive Online Analysis (MOA)** framework.

---

## Datasets
Due to GitHub’s file size limitations, all datasets used in this study are hosted externally and can be downloaded from [Dropbox](https://www.dropbox.com/scl/fi/irktb4muis119ags5aotj/RDatasets.zip?rlkey=k1z4nxrzpgogl7eh8gju5xb8u&st=5r1r059j&dl=0).

---

## Prediction Interval Learners
The proposed prediction interval (PI) learners are implemented under:

```/moa/src/main/java/moa/classifier/predictioninterval/```

> **Note:** The class `AdaptivePredictionInterval` corresponds to the *Logarithmic* approach described in the manuscript.

These learners can be executed in the same manner as any other MOA learners.  
For best results, use:
- **Task:** `EvaluatePrequentialPredictionIntervals`  
- **Evaluator:** `BasicPredictionIntervalEvaluator`

---

## CING Evaluation Framework
As part of this work, we introduce **CING**, a novel evaluation framework designed to assess prediction interval methods as a *multi-objective optimization problem*.  
The CING framework is available at the following repository:  
🔗 [https://github.com/YibinSun/CING](https://github.com/YibinSun/CING)

---

## Comparison with Conformal Prediction
A Jupyter notebook for comparative experiments with conformal prediction methods is provided:  

```stream_conformal_notebook_soknl.ipynb```

To set up the environment, we recommend using **conda**:

```bash

conda create -n cing python=3.12
conda activate cing
pip install -r requirements.txt
```
---

## Citation
If you find this work useful, please cite the following papers:

```bibtex
@inproceedings{sun2024adaptive,
  title={Adaptive Prediction Interval for Data Stream Regression},
  author={Sun, Yibin and Pfahringer, Bernhard and Gomes, Heitor Murilo and Bifet, Albert},
  booktitle={Pacific-Asia Conference on Knowledge Discovery and Data Mining (PAKDD)},
  year={2024}
}

@article{sun2025adaptive,
  title={Adaptive Approaches toward Fully Incremental Prediction Interval for Data Stream Regression},
  author={Sun, Yibin and Pfahringer, Bernhard and Gomes, Heitor Murilo and Bifet, Albert},
  journal={Machine Learning},
  year={2025},
  note={Under review}
}