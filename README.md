# Machine-Learning-I
 
Practicals and projects completed as part of **Machine Learning I**, a ColumbiaX course taught by Prof. John Paisley (Columbia University). All credit for the lecture notes, project designs, and datasets belongs to the course instructors. This repo holds my completed work and notes.
 
## Python Setup Practical
`Python Setup Practical/`
 
The first practical, used to check the Python environment (Anaconda, scikit-learn, Jupyter). It runs the scikit-learn example on Poisson regression with a non-normal loss and compares it with other regression models. The notebook is saved with its outputs.
 
## Module 3 Project: Ridge Regression and Active Learning
`Module 3/`
 
One notebook with two parts:
- **Part 1** — ridge regression, `w_RR = (λI + XᵀX)⁻¹Xᵀy`, for any value of λ
- **Part 2** — active learning: starting from the posterior covariance, pick the test point with the largest predictive variance, update the covariance, and repeat for 10 points
 
Part 2 updates the covariance with the outer product `xxᵀ`. The course's sample solution adds `xᵀx` to every entry of the matrix, so its picks differ from this notebook after the first one.
 
Data: `Module 3/Resources/` (`X_train.csv`, `y_train.csv`, `X_test.csv`).
 
## Module 6 Project: Bayes Classifier with Gaussian Classes
`Module 6/`
 
A 10-class Bayes classifier built from scratch with NumPy:
- Maximum likelihood estimates of the class priors, and of a mean and a full covariance matrix for each class
- Class probabilities for each of the 500 test points, saved to `probs_test.csv`
- 88.2% accuracy on the training set
 
The course's sample solution divides by `|Σ|^(-1/2)` where the Gaussian density needs a multiplication. With that one line corrected, its output matches this notebook.
 
Data: `Module 6/Resources/` (`X_train.csv`, `y_train.csv`, `X_test_all.csv`).
 
## Setup
Install [Anaconda](https://www.anaconda.com/), open Anaconda Prompt, and go to the folder of the module you want. Then run `jupyter notebook`, open the notebook, and choose **Kernel → Restart & Run All**. The projects only need NumPy. Each notebook reads its data from the `Resources` folder next to it.
 
