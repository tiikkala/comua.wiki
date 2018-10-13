## Data wrangling

Our starting point with the data was a dataset published in [Kaggle](https://www.kaggle.com/edumucelli/spotifys-worldwide-daily-song-ranking/home) consisting of the daily ranking of the 200 most listened songs in 53 countries between 1st January 2017 and 9th January 2018. This data set contains more than 2 million rows, which comprises 6629 artists, 18598 songs and a total count of one hundred five billion streams. 

As we were not interested in the daily fluctuations of the top 200 lists, we aggregated the data by summing the daily stream counts of each song in each of the regions. This resulted in a data set that contained 74 949 rows, each row identified by a track id and a country code. As a final step we fetched the audio features of each track from the [Spotify API](https://developer.spotify.com/documentation/web-api/), and as a result we had the final data set that we used in training and testin our model.
