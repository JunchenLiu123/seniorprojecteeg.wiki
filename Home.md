# Week One

  ## Terminology
  * Epochs: Specific time  windows that are chosen from a continuous time signal. Epochs are the result of clean data, sans artifacts.
  * Artifacts: Any other electrical signals NOT produced by the brain. The most common sources of artifacts are ocular and muscular. 
  * Evoked Potential: electrical activity of the brain in response to a stimulus. 
  * ISI:  inter-stimulus rest interval.
 ## Problem Statement
* Can we generate EEG waves from images? 
 ## EDA
 * Exploring different EDA to visualize our raw data
 * EDA of Raw versus preprocessed data
 * Raw data had many artifacts and noise
 * Preprocessed data was split into epochs

# Week Two

* Goals: Predicting Real versus Scrambled 
Data
* Our data are three-dimensional composed of [Epoch, Frequency, Time]
* Each Epoch has an event associated with it.
* There are in total four events in our data: New Scramble Before After
* We are only considering the New and Scramble
## Classification
* Logistic Regression and SVM
* Classification Pipeline for Logistic Regression: XDAWN-VECTORIZE-MINMAXSCALAR-LOGISTICAL REGRESSION
* Predicted Score: 0.67
* Classification Pipeline for SVM:Monte Carlo CV-CSP-SVM
* Predicted Score: 0.68


