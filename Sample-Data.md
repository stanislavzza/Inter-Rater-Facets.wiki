If you download the Git repository, it comes with a folder of small data sets to try out. Below you can find links to larger sets of ratings selected from public sources.

### Supreme Court Rulings
This is a simplified version of the data found at [the supreme court database](http://supremecourtdatabase.org/data.php). I filtered out all the votes except 1 and 2 codes, which mean voted with the majority or dissented. This coding is a problem because it has distributional properties built in (there will necessarily be more 1s than 2s), so for each case I randomly switched the 1 and 2 codes to break that dependency. Each case is unique, and we can interpret the mapped codes as voting one way or another, without being attached to the majority or not. 

[Download File 522KB](https://www.dropbox.com/s/h8qbx6omtdgg5pc/voteSimple.csv?dl=0)

This is an interesting dataset, because it may represent a benchmark for decision-making by highly trained and competent judges in a very complex domain. The agreement is quite good.

![SCOTUS Simplified voting agreement](https://www.dropbox.com/s/fa8jyukfwxx23h7/voting.png?dl=0)

**For each of the data sets below, a higher number means a more favorable rating.**

### On-Demand Video Ratings
This is a public data set of reviews from Amazon.com. Choose the first data option, with ProductID as the subject ID.

[Download File 8Mb](https://www.dropbox.com/s/61r9j2khr1hztk2/VideoRatings.csv?dl=0)

### Joke Ratings
This comes from [a public source](http://www.ieor.berkeley.edu/~goldberg/jester-data/), and comprises 100 jokes rated by thousands of raters on a -10 to +10 scale. I have normalized these to a 5-point scale and put it in a rater format (second option when you upload, with no ID).

[Download File 4Mb](https://www.dropbox.com/s/ok7l14k5haxj8lr/JokeRatings.csv?dl=0)

### Book Ratings
This file comes from [a public source](http://www2.informatik.uni-freiburg.de/~cziegler/BX/) and contains ratings from 1-10 for books, which I have normalized to a nearly uniform distribution with 6 levels. Use the first data option, with ISBN as the subject ID.

[Download File 10Mb](https://www.dropbox.com/s/7wbrvgi18xunll5/BookRatings.csv?dl=0)

### Online Dating Profile Ratings
This one is fascinating, especially if you've looked at the previous data sets. The source is [here](http://www.occamslab.com/petricek/data/). I've taken a 500,000 sample from their 17 million. When you load it, use the first data option and select 'SubjectID'. There are two files--one normalized to a five point rating, and the original 10 point version.

[Download normalized 5-point scale 7Mb](https://www.dropbox.com/s/owcfu11hoynp6ga/OnlineDating.csv?dl=0)

[Download ratings with the original 10-point scale 7Mb](https://www.dropbox.com/s/wonb0fbspoyyynn/OnlineDating10.csv?dl=0)

### Movie Ratings
This is a set of about a million movie ratings, with large multiplicities of raters, making it a great data set to understand agreement on movies. The source is [here.](http://grouplens.org/datasets/movielens/). These are five-point ratings, with five being the most favorable. Use the first data load option and select MovieID as the subject ID.

If we look at the raters in this data set to see what their average chance it to match other raters for a given movie, the distribution looks nice. A report on the app like this would be nice in order to assess the quality of individual raters, but it can be very slow for a large data set.

![Average probability a rater will match other raters for the same movie.](http://i.imgur.com/omnpuZH.png)

[Download large data set 12Mb](https://www.dropbox.com/s/0osue9zb3ca55rw/movieRatings.csv?dl=0)

[Download 50K ratings 600Kb](https://www.dropbox.com/s/ndi9z51an5i6jxq/moveRatingsSm.csv?dl=0)
