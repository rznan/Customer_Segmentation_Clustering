# Customer Segmentation and Clustering

Based on [this](https://www.youtube.com/watch?v=iwUli5gIcU0), this project applies Segmentation
and Clustering on a customer dataset to:

- problem: `understand the target customers for the marketing team to plan a strategy.`
- context: `need to indentify the most important shopping groups based on income, age and mall shopping score.`
- search : `the ideal number of groups.`

## Libs:

- pandas        <- data manipulation
- seaborn       <- data visualization
- matplotlib    <- data visualization
- scikit-learn  <- Clustering with KMeans

## Results:
View the notebook: `./nb.ipynb`; the exported csv and scatterplot on `out/`.

The summary: Cluster 4 is the ideal due to high income and high spending score.
This cluster is made of 53.8% female and 46.2% male customers, with a avg age 
of 32 years.
