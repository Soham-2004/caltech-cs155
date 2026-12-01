# Caltech CS 155 — Machine Learning and Data Mining

Eight coursework notebooks by Soham Dasgupta, including collaborative projects. CS 155 covered foundational machine learning and data mining methods, with an emphasis on applying them in practice.

## Projects

| Notebook | What it covers |
| --- | --- |
| [MovieLens recommender](movielens-recommender.ipynb) | Compares matrix factorization approaches for movie ratings, including biased SGD and Surprise SVD. Includes model selection and visualizations of learned factors. |
| [Poem generation](poem-generation.ipynb) | Trains hidden Markov and recurrent neural models on sonnets and explores rhyme and syllable constraints. |
| [Poem generation development notebook](poem-generation-development.ipynb) | An earlier notebook for the same project, with preprocessing, model experiments, and visualization. |

## Exercises

| Notebook | What it covers |
| --- | --- |
| [SGD and regularization](sgd-and-regularization.ipynb) | Experiments with stochastic gradient descent and regularization on course-provided wine data. |
| [SGD visualization](sgd-visualization.ipynb) | Compares optimization trajectories across starting points and step sizes. |
| [MNIST with PyTorch](mnist-with-pytorch.ipynb) | Defines, trains, and evaluates a neural network on handwritten digits. |
| [Matrix factorization](matrix-factorization.ipynb) | Applies matrix factorization to a ratings dataset. |
| [Hidden Markov models](hidden-markov-models.ipynb) | Explores HMM algorithms, model training, sampling, and visualizations of states and emissions. |

## Running the notebooks

Open a notebook in Jupyter with Python 3 and install the packages it imports. The MovieLens notebook uses pandas, NumPy, and Surprise. The MNIST notebook uses PyTorch and torchvision. Some cells were designed for Colab and some notebooks download original course data. For the two SGD notebooks, supply the original course inputs locally. The setup cells list the required filenames.

## Credit

These notebooks include collaborative coursework and Caltech CS 155 starter material. Original attribution is preserved where present, including Fabian Boemer, Sid Murching, Suraj Nair, and Alex Cui in the matrix factorization notebook and Andrew Kang in the HMM exercise.
