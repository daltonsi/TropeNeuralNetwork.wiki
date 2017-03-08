# Trope-powered Neural Network for predicting Movie Prestige

### Introduction
Movie producers make a simple but important decision: do we produce a movie or do we not?


### Data 
All trope and movie data was scraped from TVTropes.com and Wikipedia by Sam Carton(scarton@umich.edu) in November 2015. 

We are in the process of extracting additional data from IMDB, including genres, box office intake, and review scores, to create additional features for our neural network.

### Methods
A notable feature we are using to develop our neural network is time series, that is, how much usage of a trope has changed over time. In particular, we are focusing on the ratio between the number of movies a trope is used in vs. the total number of movies released for each year in order to normalize the relationship. We are achieving this using visualizations for commonly used tropes, as well as calculating linear regression coefficients for a larger number of tropes.

Another feature we are utilizing is the Pearson correlation between a trope and the review scores of films it appears in, allowing us to gain a glimpse of what tropes are prevalent in well-rated and poorly-rated movies. Based on these correlations, we have also developed time series regression coefficients for the top and bottom 2,500 rated tropes.

### Findings & Analysis

### Conclusions

### Further Work 
