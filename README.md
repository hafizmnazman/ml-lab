<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/readme/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset=".github/readme/banner-light.svg">
    <img src=".github/readme/banner-dark.svg" alt="ML-LAB" width="850">
  </picture>
</div>

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/readme/card-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset=".github/readme/card-light.svg">
    <img src=".github/readme/card-dark.svg" alt="ML-LAB, worked notebooks for UTP's TEB3123 Machine Learning: all seven labs done, from feature engineering and the supervised workflow through model families, clustering and PCA, anomaly detection with few labels and Q-learning, to a CNN in PyTorch at 0.969 test accuracy on handwritten digits" width="850">
  </picture>
</div>

<p align="center">
  <a href="#hafizml-lab-ls-all_experiments"><img src="https://img.shields.io/badge/labs-7_of_7_done-79e0b0?style=for-the-badge&labelColor=161b22" alt="labs: 7 of 7 done"></a>
  <a href="#hafizml-lab-cat-resultssummaryjson"><img src="https://img.shields.io/badge/titanic-0.837_test_roc_auc-c9f7e0?style=for-the-badge&labelColor=161b22" alt="titanic: 0.837 test ROC AUC"></a>
  <a href="#hafizml-lab-python--m-venv-venv"><img src="https://img.shields.io/badge/python-3.12_%C2%B7_scikit--learn_1.9_%C2%B7_pytorch_2.15-3fb950?style=for-the-badge&labelColor=161b22" alt="python 3.12, scikit-learn 1.9, pytorch 2.15"></a>
</p>

```text
hafiz@ml-lab:~$ cat ./about
worked notebooks for teb3123 machine learning at utp, one per lab. each one
follows its handout part by part, does the try-it exercises, answers the
questions, and saves every chart and table it draws.

hafiz@ml-lab:~$ cd all_experiments
hafiz@ml-lab:~/all_experiments$ python predict_passenger.py --pclass 2 --sex female --age 30 --fare 20
survival probability: 0.805  ->  survived
(model: logistic regression pipeline, test ROC AUC 0.837)
```

### <samp>hafiz@ml-lab:~$ jupyter lab</samp>

<p align="center">
  <img src=".github/readme/shots/jupyterlab.png" alt="JupyterLab with the Lab 2 notebook open on the hourly bike demand cell: the code, actual and predicted rentals for the first validation week, and the observations underneath" width="850">
</p>

Each part opens with a short note on what it does and closes with an **Observations** cell that
says what the numbers show. Above is Lab 2, Part B: the forest picks up the two commuter peaks of
a working day and misses a rainy Friday morning.

### <samp>hafiz@ml-lab:~$ ls all_experiments/</samp>

| lab | notebook | topic | datasets | status |
|:--|:--|:--|:--|:--|
| 01 | [`lab01_features_worked`](all_experiments/lab01_features_worked.ipynb) | Feature engineering and selection | Titanic, breast cancer, student performance | done |
| 02 | [`lab02_supervised_workflow_worked`](all_experiments/lab02_supervised_workflow_worked.ipynb) | Regression, classification, the workflow | Insurance, bike sharing, Titanic, breast cancer, heart disease | done |
| 03 | [`lab03_supervised_models_worked`](all_experiments/lab03_supervised_models_worked.ipynb) | KNN, naive Bayes, trees, ensembles, SVMs | Breast cancer, Titanic, Ames housing, red wine | done |
| 04 | [`lab04_clustering_pca_worked`](all_experiments/lab04_clustering_pca_worked.ipynb) | K-means, DBSCAN, PCA | Mall customers, digits | done |
| 05 | [`lab05_anomaly_limited_labels_worked`](all_experiments/lab05_anomaly_limited_labels_worked.ipynb) | Isolation Forest, self-training, active learning | Credit card fraud, breast cancer | done |
| 06 | [`lab06_reinforcement_worked`](all_experiments/lab06_reinforcement_worked.ipynb) | Tabular Q-learning | a 4 x 4 grid built in the notebook | done |
| 07 | [`lab07_deep_learning_cnn_worked`](all_experiments/lab07_deep_learning_cnn_worked.ipynb) | A dense network and a CNN in PyTorch | Digits | done |

[`predict_passenger.py`](all_experiments/predict_passenger.py) sits next to the notebooks and
loads the model Lab 2 saves, without retraining. The course notes go on to an eighth lab (an
LSTM on the hourly bike data), but this semester's course stops at Lab 7.

### <samp>hafiz@ml-lab:~$ cat ./marking-guide</samp>

Where each handout task lives. Every notebook is committed with its outputs, so GitHub shows
every result without running anything.

| lab | the handout asks for | where it is |
|:--|:--|:--|
| 01 | Parts A to D | the Part A to Part D sections, each closing with Observations |
| 01 | Try it yourself: cabin initial and fare per family member | Part B, under *Try it yourself* |
| 01 | Try it yourself: SelectKBest with k=5 and k=20 | Part D, next to k=10 |
| 01 | Check your understanding (3 questions) | the last section |
| 02 | Parts A to E | the Part A to Part E sections |
| 02 | Decision memo | the end of Part C, after the ROC and PR curves |
| 02 | Run `predict_passenger.py` from the terminal | Part E, with its output; the script is in `all_experiments/` |
| 02 | Try it yourself: heart disease | the section after Part E |
| 02 | Check your understanding (3 questions), plus Chapter 4's | the last two sections |
| 03 | Parts A to D | the Part A to Part D sections, each closing with Observations |
| 03 | Save, reload and check `models/breast_cancer_svm.joblib` | the end of Part D |
| 03 | Try it yourself: unpruned tree, linear-only SVM search | the *Try it yourself* section after Part D |
| 03 | Verification checklist | the section after *Try it yourself* |
| 03 | Check your understanding (3 questions) | the last section |
| 04 | Parts A to C | the Part A to Part C sections, each closing with Observations |
| 04 | Save and reload `models/digits_pca_logistic.joblib` | the end of Part C |
| 04 | Try it yourself: DBSCAN with eps=0.5, and which result suits marketing | the *Try it yourself* section after Part C |
| 04 | Verification checklist | the section after *Try it yourself* |
| 04 | Check your understanding (3 questions), plus Chapter 15's and Chapter 16's | the last three sections |
| 05 | Parts A and B | the Part A and Part B sections, each result followed by Observations |
| 05 | Open the test set once per policy, after the loop | the end of Part B, which also scores self-training and its labelled-only baseline on the same rows |
| 05 | Try it yourself: review budgets 50 and 300, then ten labels per class | the *Try it yourself* section after Part B |
| 05 | Verification checklist | the section after *Try it yourself* |
| 05 | Chapter 18's and Chapter 19's questions | the last two sections |
| 06 | Parts A and B | the Part A and Part B sections, each closing with Observations |
| 06 | Save `models/gridworld_q_table.npy` and read the policy from the reloaded table | Part B |
| 06 | Try it yourself: change a setting, predict the policy, retrain, check | the *Try it yourself* section: four predictions first, then four retrained policies |
| 06 | Verification checklist | the section after *Try it yourself* |
| 06 | Check your understanding (3 questions) | the last section |
| 07 | Parts A to D | the Part A to Part D sections, each closing with Observations |
| 07 | Inspect the most frequent confusions as images | Part C, after the handout's first ten mistakes |
| 07 | Save `models/digits_cnn.pt` with its card, reload and check | Part D |
| 07 | Try it yourself: 5 against 40 epochs, the CNN without its second block | the *Try it yourself* section after Part D |
| 07 | Verification checklist | the last section |

### <samp>hafiz@ml-lab:~$ open results/lab01/</samp>

<table>
  <tr>
    <td width="50%"><samp>same model, same split, new features</samp></td>
    <td width="50%"><samp>same five tumours, two geometries</samp></td>
  </tr>
  <tr>
    <td><img src="results/lab01/titanic_feature_comparison.png" alt="Validation ROC AUC for five Titanic feature sets on one split: raw columns 0.842, engineered 0.872, plus cabin 0.868, plus fare per family 0.872, plus both 0.868"></td>
    <td><img src="results/lab01/scaling_geometry.png" alt="Distance heatmaps between the first five tumours, in raw units and after standardizing"></td>
  </tr>
  <tr>
    <td>Family size, title and log fare lift Titanic validation ROC AUC from 0.842 to 0.872. The deck letter and fare per family member add nothing on top.</td>
    <td>Raw distances are almost pure tumour area. After standardizing, tumour 5's nearest neighbour changes from tumour 3 to tumour 2.</td>
  </tr>
</table>

<p align="center">
  <img src="results/lab01/student_selection.png" alt="Validation MAE for predicting final grades: all 30 features 2.18, SelectKBest 2.12 to 2.14, lasso 2.08, and 0.76 once the leaked G2 grade is added; next to it, the lasso's nonzero coefficients" width="850">
</p>

Predicting final grades at enrolment: ten columns do as well as thirty (MAE 2.14 against 2.18),
and lasso does best at 2.08 with 16 columns. The orange bar is the trap. Add the second-period
grade `G2` and the error drops to 0.76, a score nobody can get on enrolment day.

### <samp>hafiz@ml-lab:~$ open results/lab02/</samp>

<table>
  <tr>
    <td width="50%"><samp>two models, two metrics, two winners</samp></td>
    <td width="50%"><samp>one model, two thresholds</samp></td>
  </tr>
  <tr>
    <td><img src="results/lab02/titanic_baselines.png" alt="Titanic validation accuracy and ROC AUC for logistic regression and a random forest, against the majority baseline"></td>
    <td><img src="results/lab02/cancer_confusion_matrices.png" alt="Breast cancer confusion matrices at thresholds 0.50 and 0.30"></td>
  </tr>
  <tr>
    <td>The random forest wins on accuracy (0.798 against 0.776) and logistic regression on ROC AUC (0.842 against 0.834). Gaps this small need cross-validation to call.</td>
    <td>Lowering the threshold from 0.50 to 0.30 catches two more malignant tumours (missed ones drop from 4 to 2) and adds no false alarm.</td>
  </tr>
  <tr>
    <td><samp>the smoker bands</samp></td>
    <td><samp>the folds disagree more than the settings</samp></td>
  </tr>
  <tr>
    <td><img src="results/lab02/insurance_residuals.png" alt="Ridge regression on insurance charges: actual against predicted, and residuals, with smokers in orange"></td>
    <td><img src="results/lab02/titanic_cross_validation.png" alt="Cross-validated ROC AUC with fold standard deviations for each C and class weight"></td>
  </tr>
  <tr>
    <td>Smokers split into two residual bands: lean smokers come out about $9,000 too high, smokers with a BMI of 30 or more about $7,500 too low. A linear model without an interaction term cannot fix that.</td>
    <td>All ten settings of C and class weight score between 0.847 and 0.850, inside a fold to fold spread of about 0.02. The pick (C=0.1, balanced) tests at 0.837.</td>
  </tr>
</table>

### <samp>hafiz@ml-lab:~$ open results/lab03/</samp>

<p align="center">
  <img src="results/lab03/cancer_decision_boundaries.png" alt="Decision regions on tumour radius and texture for logistic regression (0.88 accuracy), KNN with k=11 (0.90) and Gaussian naive Bayes (0.86), with the validation tumours plotted on top" width="850">
</p>

Same two features, three model families: logistic regression draws a straight line, naive Bayes
a curve, and KNN a ragged edge that follows local votes. On all 30 features KNN wins on accuracy
(0.958) and naive Bayes on ROC AUC (0.992), so the metrics disagree on the winner, as they did
for Titanic in Lab 2.

<table>
  <tr>
    <td width="50%"><samp>deeper trees memorise</samp></td>
    <td width="50%"><samp>is the gap bigger than the spread?</samp></td>
  </tr>
  <tr>
    <td><img src="results/lab03/titanic_tree_depth.png" alt="Titanic decision tree accuracy for max_depth 1 to 12: training rises to 0.954 while validation peaks at depth 3 with 0.785"></td>
    <td><img src="results/lab03/ames_cv_folds.png" alt="Ames Housing log-RMSE on each of three folds for a random forest and gradient boosting, with the fold means"></td>
  </tr>
  <tr>
    <td>Training accuracy climbs to 0.954 at depth 12 while validation peaks at depth 3 (0.785). Left unpruned, the tree hits 0.978 on training rows and drops to 0.722 on validation.</td>
    <td>Boosting beats the forest on every Ames fold (log-RMSE 0.127 against 0.138), but the folds swing by more than the gap. On red wine the forest wins instead.</td>
  </tr>
</table>

### <samp>hafiz@ml-lab:~$ open results/lab04/</samp>

<p align="center">
  <img src="results/lab04/dbscan_eps05.png" alt="Mall customers by income and spending score: K-means with five clusters next to DBSCAN at eps 0.5, which finds five clusters and marks 66 customers as noise" width="850">
</p>

K-means gives every customer one of five segments. DBSCAN at eps=0.5 also finds five dense
groups, but marks 66 customers (33%) as noise, including 30 of the 39 high-income, low-spending
customers. For marketing, K-means wins: a campaign cannot target noise. At eps=0.75 DBSCAN
finds a single cluster of 186.

<table>
  <tr>
    <td width="50%"><samp>no single score picks k</samp></td>
    <td width="50%"><samp>29 of 64 directions hold 95%</samp></td>
  </tr>
  <tr>
    <td><img src="results/lab04/kmeans_elbow_silhouette.png" alt="K-means inertia and silhouette for k from 2 to 8: inertia bends around k=4 to 6 and the silhouette peaks at k=6"></td>
    <td><img src="results/lab04/pca_cumulative_variance.png" alt="Cumulative explained variance of the 64 digit pixels, crossing 95% at 29 components"></td>
  </tr>
  <tr>
    <td>Inertia bends around k=4 to 6 and the silhouette peaks at k=6 (0.427), with k=5 just behind (0.417). Five segments are easier to act on, so k=5 it is.</td>
    <td>29 PCA components keep 95.4% of the pixel variance, and the classifier on them matches all 64 pixels on the test file: 0.9477 accuracy, 94 errors each.</td>
  </tr>
</table>

### <samp>hafiz@ml-lab:~$ open results/lab05/</samp>

<p align="center">
  <img src="results/lab05/fraud_scores_precision_at_k.png" alt="Isolation Forest anomaly scores for 3,000 test transactions, where the 45 frauds barely show in the right tail, next to fraud precision against review budget: 0.40 among the top 20 alerts, 0.20 at 100 and 0.045 at 1,000, above a 1.5% prevalence line" width="850">
</p>

The Isolation Forest never sees a fraud label and still ranks well: ROC AUC 0.952. The
analyst sees something else. The top 100 alerts hold 20 of the 45 frauds, so four alerts in five
are false alarms. Genuine transactions outnumber frauds 65 to 1, so the 3% of them that outrank
the median fraud come to 94 transactions, almost the whole review budget of 100.

<p align="center">
  <img src="results/lab05/active_learning_ten_per_class.png" alt="Validation accuracy against the number of labelled tumours for uncertainty sampling and random querying: one run from 20 labels, and the mean of 30 random starts from 20 and from 40 labels, where uncertainty sampling leads most clearly near 50 labels" width="850">
</p>

From the handout's 40 starting labels, uncertainty sampling shows no clear gain over random
querying: both score 0.972 on the test tumours. Start from 20 labels and average 30 random starts,
and it pulls ahead where labels are scarcest, 0.9595 against 0.9436 validation accuracy at 50
labels. Self-training added 201 pseudo-labels, 200 of them right, and still scored one tumour
below the same model trained on its 89 real labels alone.

### <samp>hafiz@ml-lab:~$ open results/lab06/</samp>

<table>
  <tr>
    <td width="50%"><samp>the q-table is the model</samp></td>
    <td width="50%"><samp>training never reaches 0.80</samp></td>
  </tr>
  <tr>
    <td><img src="results/lab06/greedy_policy.png" alt="Greedy policy on the 4 by 4 grid: arrows lead down and right from the start to the goal at the bottom right, and the cell above the trap points left; cell colours show values from 0.593 at the start to 1.000 next to the goal"></td>
    <td><img src="results/lab06/q_learning_training_curve.png" alt="Mean return over the last 100 episodes, rising from -0.91 to 0.79 over 5,000 episodes and levelling off just under the best possible 0.80"></td>
  </tr>
  <tr>
    <td>With exploration off, the agent takes the six-move route every time, return 0.80, the best possible. Every cell's value equals the discounted return of its shortest safe route, so the table has converged everywhere, not only along the path. The whole model is a 640-byte file.</td>
    <td>Training returns level off at 0.788, because one move in twenty stays random. That gap is why the greedy policy gets its own evaluation with exploration switched off.</td>
  </tr>
</table>

<p align="center">
  <img src="results/lab06/try_it_policies.png" alt="Four retrained policies: with a step cost of -1.5 the top two rows head into the trap; with the trap moved next to the goal the route enters the goal from above; with discount 0.5 the route is unchanged but the values shrink; with fast exploration decay the route holds but cells off the route are undervalued" width="700">
</p>

Predict, retrain, check. Raise the step cost to -1.5 and the agent walks into the trap on
purpose, because four moves to the trap cost less than six to the goal. Move the trap next to the
goal and the route comes in from above. Drop the discount to 0.5 and the route survives while the
start value falls from 0.593 to -0.046. Cut exploration and the route holds, but cells off the
route keep wrong values. All four predictions were written down before retraining, and all four
held.

### <samp>hafiz@ml-lab:~$ open results/lab07/</samp>

<p align="center">
  <img src="results/lab07/cnn_frequent_confusions.png" alt="All 22 test digits behind the CNN's three most frequent confusions: eleven 7s read as 9, most with a looped top, six 8s read as 9, and five 2s read as 8" width="850">
</p>

Eleven of the CNN's 56 test errors are one confusion, a 7 read as a 9. Most of those sevens close
the top into a loop, one style that points to one or two writers. The test file comes from 13
people who wrote none of the training file, so the network never saw that seven.

<table>
  <tr>
    <td width="50%"><samp>three models, one test file</samp></td>
    <td width="50%"><samp>what the convolution blocks add</samp></td>
  </tr>
  <tr>
    <td><img src="results/lab07/test_accuracy_three_models.png" alt="Official test accuracy on 1,797 digits: logistic regression on PCA 0.9477, dense network 0.9583, CNN 0.9688"></td>
    <td><img src="results/lab07/cnn_block_ablation.png" alt="Validation accuracy over five seeds each: dense network mean 0.9749, one-block CNN 0.9797, two-block CNN 0.9824"></td>
  </tr>
  <tr>
    <td>The CNN cuts Lab 4's 94 test errors to 56. Then the honest part: 1-nearest neighbour, the baseline the dataset ships with, scores 0.9800 on the same file with nothing to train. The CNN wins the handout's comparison, not that one.</td>
    <td>Over five seeds, the first convolution block removes about 4.6 validation errors and the second about 2.6 more, a gain inside the seed-to-seed spread. The one-block network has more weights (17,258 against 13,706), so the gain is not size.</td>
  </tr>
</table>

### <samp>hafiz@ml-lab:~$ cat results/*/summary.json</samp>

| lab | experiment | result |
|:--|:--|:--|
| 01 | Titanic, raw columns against engineered features | validation ROC AUC 0.842 → 0.872 |
| 01 | Student grades at enrolment, lasso | MAE 2.08 grade points, 16 of 56 columns kept |
| 02 | Insurance charges, OLS | MAE $4,181, R² 0.784 |
| 02 | Daily bike rentals, random forest | MAE 1,040 a day (average day 5,898) |
| 02 | Hourly bike rentals, random forest | MAE 56.5 an hour (average hour 249) |
| 02 | Titanic, logistic regression tuned by 5-fold CV | CV ROC AUC 0.850, test 0.837 |
| 02 | Breast cancer, threshold 0.50 → 0.30 | recall 0.925 → 0.962, precision 0.98 at both |
| 02 | Heart disease (try it yourself) | accuracy 0.883, ROC AUC 0.932 |
| 03 | Breast cancer, KNN (k=11) against Gaussian naive Bayes | accuracy 0.958 against 0.944, ROC AUC 0.986 against 0.992 |
| 03 | Titanic decision tree, depth 1 to 12 | validation peaks at depth 3 (0.785), unpruned tree 0.722 |
| 03 | Ames log price, boosting against forest (3-fold CV) | log-RMSE 0.127 against 0.138 |
| 03 | Red wine quality, forest against boosting | MAE 0.432 against 0.476 |
| 03 | Breast cancer SVM, RBF tuned by 5-fold CV | CV ROC AUC 0.995, test 0.997 (a linear kernel ties at 0.997) |
| 04 | Mall customers, K-means for k = 2 to 8 | silhouette peaks at k=6 (0.427); k=5 chosen (0.417) |
| 04 | Mall customers, DBSCAN at eps 0.75 and 0.5 | 1 cluster and 14 noise; 5 clusters and 66 noise |
| 04 | Digits, PCA at 95% variance into logistic regression | 29 components, test accuracy 0.9477, same as all 64 pixels |
| 05 | Card fraud, Isolation Forest fitted without labels | ROC AUC 0.952; 20 of the 45 frauds in the top 100 alerts |
| 05 | Card fraud, review budgets of 50, 100 and 300 | precision 0.28, 0.20, 0.12; recall 0.31, 0.44, 0.82 |
| 05 | Breast cancer, 89 labels plus self-training | 201 pseudo-labels (200 right); test 0.958, against 0.965 without them |
| 05 | Breast cancer, uncertainty sampling against random querying | test 0.972 each at 145 labels; from 20 labels, 0.9595 against 0.9436 at 50 (30 starts) |
| 06 | GridWorld, tabular Q-learning over 5,000 episodes | greedy route of 6 moves, return 0.80, success rate 1.0 with exploration off |
| 06 | GridWorld, step cost -0.04 → -1.5 | the agent heads for the trap: 4 moves, return -5.5 |
| 07 | Digits, dense network against CNN, official test file | 0.9583 against 0.9688 (Lab 4's baseline 0.9477) |
| 07 | Digits, 1-nearest neighbour on the same test file | 0.9800, still ahead of the CNN |
| 07 | Digits, CNN with one convolution block against two (5 seeds) | validation 0.9797 against 0.9824 |

The decision memo for the cancer threshold closes Part C of
[Lab 2](all_experiments/lab02_supervised_workflow_worked.ipynb).

### <samp>hafiz@ml-lab:~$ python -m venv .venv</samp>

Route A from the course setup chapter, on Windows with Python 3.12:

```powershell
git clone https://github.com/hafizmnazman/ml-lab.git
cd ml-lab
py -3.12 -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
jupyter lab all_experiments
```

On macOS or Linux, create it with `python3 -m venv .venv` and activate it with
`source .venv/bin/activate`. Open a notebook and choose **Run > Run All Cells**. In VS Code, open
the notebook, pick the `.venv` interpreter as the kernel and press **Run All**. Both start the
notebook inside `all_experiments/`, which is where the code expects to run.

Lab 7 needs PyTorch, pinned at 2.15.0 in `requirements.txt`. On Windows and macOS that install
is already the CPU build. On Linux, plain pip pulls the much larger CUDA build, so install the
CPU one first:

```bash
pip install torch==2.15.0 --index-url https://download.pytorch.org/whl/cpu
```

### <samp>hafiz@ml-lab:~$ tree -L 2</samp>

```text
all_datasets/        the 12 course datasets, unchanged (the digits zip stays zipped for labs 4 and 7)
all_experiments/     one worked notebook per lab, plus predict_passenger.py
models/              what labs 2 to 7 save: pipelines, a q-table, cnn weights, two model cards
results/labNN/       charts, tables and summary.json, one folder per lab notebook
requirements.txt     the course packages, pinned to the versions the notebooks ran with
course_materials/    the lecturer's handouts, kept on this machine only (gitignored)
.github/readme/      the banner, the card and the screenshot on this page
```

The layout follows the course setup chapter, so each new lab adds one
`labNN_..._worked.ipynb` and one `results/labNN/`.

### <samp>hafiz@ml-lab:~$ cat ./notes</samp>

- Part D of Lab 2 and of Lab 3 each reuse a split from earlier in the lab (Part C and Part A),
  as the handouts do, so those test rows had already been scored once. The tuning never sees
  them, but strictly they are not fresh. Each notebook says so where it happens.
- In Lab 1 the handout's `coef_ != 0` count says lasso kept 18 columns. Two of those
  coefficients are around 1e-15, floating-point noise from one-hot pairs that always sum to 1,
  so 16 is the real count.
- Part B of Lab 5 opens the test set for four methods, not only the handout's two query
  policies, so self-training and its labelled-only baseline are judged on the same rows. The
  gaps between them are one or two tumours out of 143, too small to rank them.
- Lab 6's 200 evaluation episodes are 200 copies of one episode, because the grid and the greedy
  policy are both deterministic. The notebook says so next to the 1.0 success rate.
- Lab 7 goes beyond the handout in two places, both marked in the notebook: a
  1-nearest-neighbour check on the test file, and a five-seed version of the block ablation.
  Its setup cell also prints the interpreter path relative to the project instead of in full,
  so no local folder names end up in the committed output.
- The numbers on this page come from one run with `random_state=42` on the pinned versions.
  Other package versions can move the last decimal. Lab 7 trains on the CPU with
  `torch.manual_seed(42)`; two runs here gave identical results, but another PyTorch version or
  a GPU can move the last digits.

### <samp>hafiz@ml-lab:~$ cat ./credits</samp>

The datasets are the course's copies of these Kaggle datasets, and each source page lists its
licence: [Titanic](https://www.kaggle.com/datasets/yasserh/titanic-dataset),
[Breast Cancer Wisconsin](https://www.kaggle.com/datasets/uciml/breast-cancer-wisconsin-data),
[Student Performance](https://www.kaggle.com/datasets/larsen0966/student-performance-data-set),
[Medical Cost Personal](https://www.kaggle.com/datasets/mirichoi0218/insurance),
[Bike Sharing](https://www.kaggle.com/datasets/lakshmi25npathi/bike-sharing-dataset),
[Heart Failure Prediction](https://www.kaggle.com/datasets/fedesoriano/heart-failure-prediction),
[Ames Housing](https://www.kaggle.com/datasets/shashanknecrothapa/ames-housing-dataset),
[Red Wine Quality](https://www.kaggle.com/datasets/uciml/red-wine-quality-cortez-et-al-2009),
[Mall Customers](https://www.kaggle.com/datasets/vjchoudhary7/customer-segmentation-tutorial-in-python),
[Optical Recognition of Handwritten Digits](https://www.kaggle.com/datasets/yadavhim/optical-recognition-of-handwritten-digits)
and [Credit Card Fraud Detection](https://www.kaggle.com/datasets/miadul/credit-card-fraud-detection-dataset).
The lab handouts belong to the course and stay out of this repo.
