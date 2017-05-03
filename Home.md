# Trope-powered Neural Network for predicting Movie Prestige

### Introduction

#### Story Yardsticks - A Call for Measuring Narrative Content
Stories are incredibly complex creations - capable of study in their structure, properties, composition, mechanisms as well as reactions from an audience. Authors and narratology scholars have produced a breadth of models for interpreting and understanding the structure of narrative characteristics and its various patterns and subcomponents.

<p align="center">
<img src="https://github.com/daltonsi/TropeNeuralNetwork/blob/master/pictures/heros_journey.png?raw=true">
<br><br>
<font color="blue">Figure 1: Joseph Campbell's The Hero's Journey</font>
</p>

<br><br>

<p align="center">
<img src="https://github.com/daltonsi/TropeNeuralNetwork/blob/master/pictures/vonnegut2.gif?raw=true">
<br><br>
<font color="blue">Figure 2: Kurt Vonnegut's The Shape of Stories</font>
</p>

<br><br>

<p align="center">
<img src="https://github.com/daltonsi/TropeNeuralNetwork/blob/master/pictures/Periodic-Table-of-Storytelling.jpg?raw=true">
<br><br>
<font color="blue">Figure 3: James Harris's Periodic Table of Storytelling</font>
</p>

Each of these models suggest a potential for representing narrative in an encoded data structure that may offer utility as a computational tool. Production companies could use such a tool to measure and weigh the narrative content of a project for its potential to resonate with an audience and/or generate profits. Online streaming users could benefit from improved recommendation engines through a more thorough analysis of narrative features. Generative and/or user choice-driven stories for interactive and virtual reality applications may be improved through the insights gleaned from the analysis of narrative structures.   






### Data 
All trope and movie data was scraped from TVTropes.com and Wikipedia by Sam Carton(scarton@umich.edu) in November 2015. 

We are in the process of extracting additional data from IMDB, including genres, box office intake, and review scores, to create additional features for our neural network.

IMDB data was retrieved using the IMDB and OMDB python packages.

### Methods
In order to generate a baseline neural network, we needed to prepare a selection of input vectors to train the neural network. Of the movies available in Sam's data, we had 7,139 movies that had an available IMDB rating.  16380 tropes available. We created a giant, sparse vectors over the trope and movie dimensions with each trope as binary 1 or 0 for its presence in the film row. 

With the master data table constructed and the corresponding IMDB ratings added, we needed to select a sample of tropes to serve as a simple input vector for a baseline neural network. To make a sub-selection of tropes, we ran correlations between a film's IMDB rating and each trope. The Pearson's correlation coefficient could either be positively associated with IMDB rating or negatively associated with IMDB rating. For the initial input vector for the baseline model, we selected the top 25 (most positively correlated) tropes and bottom 25 (most negatively correlated) tropes with IMDB rating. Of the final 50 tropes, the strongest correlation was 0.149 and the weakest was -0.138. 

The 50 trope input vector was trained a neural network model with the following attributes: 1 Hidden layer, Batch size of 5 and 10 folds were used in K-folds cross validation. This achieved a mean squared error of 1.40 with a standard deviation of 0.16.

A notable feature we are using to develop our neural network is time series, that is, how much usage of a trope has changed over time. In particular, we are focusing on the ratio between the number of movies a trope is used in vs. the total number of movies released for each year in order to normalize the relationship. We are achieving this using visualizations for commonly used tropes, as well as calculating linear regression coefficients for a larger number of tropes.

Another feature we are utilizing is the Pearson correlation between a trope and the review scores of films it appears in, allowing us to gain a glimpse of what tropes are prevalent in well-rated and poorly-rated movies. Based on these correlations, we have also developed time series regression coefficients for the top and bottom 2,500 rated tropes.

### Findings & Analysis

Top 5 tropes positively correlated with IMDB data:
   - Oh, Crap  (0.109, 2.60e-19)
   - Deadpan Snarker (0.117, 5.32e-22)
   - Bookends (0.118, 3.09e-22)
   - Foreshadowing (0.124, 2.13e-24)
   - Bittersweet Ending (0.149, 1.81e-34)

Bottom 5 tropes negatively correlated with IMDB data:
   - Super Persistant Predator (-0.0870 , 1.008e-12)
   - B-Movie (-0.0880, 1.01e-12)
   - Final Girl (-0.0900, 1.77e-13)
   - Stock Footage (-0.105, 6.17e-18)
   - Dull Surprise (-0.138, 5.09e-30)

### Conclusions

### Further Work 
