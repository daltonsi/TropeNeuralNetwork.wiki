# Trope-powered Neural Network for predicting Movie Prestige

### Introduction
Movie producers make a simple but important decision: do we produce a movie or do we not?


### Data 
All trope and movie data was scraped from TVTropes.com and Wikipedia by Sam Carton(scarton@umich.edu) in November 2015. 

We are in the process of extracting additional data from IMDB, including genres, box office intake, and review scores, to create additional features for our neural network.

### Methods
In order to generate a baseline neural network, we needed to prepare a selection of input vectors to train the neural network. Of the movies available in Sam's data, we had 7,139 movies that had an available IMDB rating.  16380 tropes available. We created a giant, sparse vectors over the trope and movie dimensions with each trope as binary 1 or 0 for its presence in the film row. 

With the master data table constructed and the corresponding IMDB ratings added, we needed to select a sample of tropes to serve as a simple input vector for a baseline neural network. To make a sub-selection of tropes, we ran correlations between a film's IMDB rating and each trope. The Pearson's correlation coefficient could either be positively associated with IMDB rating or negatively associated with IMDB rating. For the initial input vector for the baseline model, we selected the top 25 (most positively correlated) tropes and bottom 25 (most negatively correlated) tropes with IMDB rating. Of the final 50 tropes, the strongest correlation was 0.149 and the weakest was -0.138. 

The 50 trope input vector was trained a neural network model with the following attributes: 1 Hidden layer, Batch size of 5 and 10 folds were used in K-folds cross validation. This achieved a mean squared error of 1.40 with a standard deviation of 0.16.

A notable feature we are using to develop our neural network is time series, that is, how much usage of a trope has changed over time. In particular, we are focusing on the ratio between the number of movies a trope is used in vs. the total number of movies released for each year in order to normalize the relationship. We are achieving this using visualizations for commonly used tropes, as well as calculating linear regression coefficients for a larger number of tropes.

Another feature we are utilizing is the Pearson correlation between a trope and the review scores of films it appears in, allowing us to gain a glimpse of what tropes are prevalent in well-rated and poorly-rated movies. Based on these correlations, we have also developed time series regression coefficients for the top and bottom 2,500 rated tropes.

### Findings & Analysis

### Conclusions

### Further Work 
