## Distributions
We'll illustrate the distribution reports with some real data from Amazon.com. These are over half a million product ratings, for on-demand videos, which are rated from one to five stars. On the distribution tab we have three options. The first is to show all the data.

![Rating distribution bar graph](http://i.imgur.com/IbPftoD.png)

We can see that the users are handing out more five-star reviews than anything else. This is not desirable, since it diminishes our ability to discriminate between good and bad videos. The second option is a similar graph of just those products that had more than one rater. It looks just like the one above, so we won't bother to reproduce it. This is useful, however, if you have a lot of ratings but only a portion of them are rated more than once--it allows you to check to see if the rated ones have a similar distribution to the whole set. 

### Expected versus Actual Matches

Using the Fleiss Kappa formula, we compute the conditional match rates for each rating assignment, and compare this to the "null hypothesis" where ratings are just drawn randomly from the distribution in the first graph above. 

![Expected vs Actual match rates](http://i.imgur.com/Kzmiy81.png)

The black plus sign is where we would expect random match rates to be, and the bars of the graph are the actuals. The difference in raw percentages is shown at the top, along with the kappa for the rating. The percentage is more interesting than kappa much of the time, because the latter is a ratio with each of these rating categories having a different denominator. 

At the upper end, even though lots of five-star ratings are happening, we don't see much excess agreement--only 3% above random. At the lower end, we have more than double that. There is still a much better chance that if I rate the product with five stars, that a randomly-chosen other rater will agree with me. But this is largely due to the fact that most people just give five stars. There is some evidence that raters are more discerning when assigning one star than they are when assigning five.

## Facets

On the Facets tab, large files will cause a slider to pop up to ask how many samples we want to use. This is to save time for large data sets like this one. The graph that appears shows all the comparisons between possible ratings. 

![Rating facets graph](http://i.imgur.com/GqiwZlx.png)

Notice the numbers across the top and along the right side. Those are the rating choices--one to five stars. By cross-indexing them, we can see the combination of the pair of ratings. For example, the lower right graph compares four-star ratings to five-star ratings. The darker, broken, line is the actual ratings, with one dot per product. Under it is a thin solid line that contrasts what random ratings would look like. The further above the thin line the ratings are, the more non-random agreement there is. If all agreements were perfect, they would look like this (from the "perfect.csv" file in the Samples folder).

![Facets with perfect agreement](http://i.imgur.com/K02E9IT.png)

Notice that the way the facets are designed, the main diagonal from top left to bottom right shows all the comparisons that differ by one rating: 1 vs 2, 2 vs 3, 3 vs 4, and 4 vs 5. Take a look at the Kappas for these in the product rating facets: .13, .08. .07, .09. Again we see better differentiation at the bottom than the top. The second diagonal shows the differences of two: 1 vs 3, 2 vs 4, and 3 vs 5. Because we are now two apart, we would hope to see more differentiation than before, translating into larger Kappas, and we do: .18, .16, .13. These are a long way from perfect, signified by Kappa = 1, but we already knew that from the expected vs actual graph. 

As we continue the separation distance, we see increasing Kappas, up to 1 vs 5 at K = .27. This is based on a sample, and we might get a slightly different answer if we regenerate the graph. Running it with all half-million ratings is possible, but it takes a while. 

If we want, we can zoom in on one of the facets using the selector to choose the two rating values we want to compare. The graph below was based on a larger number of samples.

![Zoomed facet](http://i.imgur.com/0xMqea1.png)

Notice how the zoomed view spreads out the graph so we can see it better, in addition to making larger. The scale remains the same, though, and represents the relative frequency of the two ratings. In this case, there are relatively few ratings of one star compared to five-star ratings.

## Kappa

Each of the reports on rater agreement includes a kappa statistic. On the distribution tab, the title of the report includes a kappa for the whole distribution, based on the [Fleiss formula.](https://en.wikipedia.org/wiki/Fleiss%27_kappa). Within the bars of the graph there are conditional reports for each rating choice. These are calculated with a slightly different formula in order to focus on one outcome choice at a time, with the code based on the R [library(irr)](https://cran.r-project.org/web/packages/irr/irr.pdf). In the facets report, a different kappa is calculated, using the method describe in [this paper](https://dl.dropboxusercontent.com/u/31786941/InterRaterFacets.pdf). In all cases, the kappa is a _relative_ measure of agreement, comparing the actual level to what we might expect given random ratings. These random ratings that form the comparison set are drawn from the distribution of the actual ratings, so that if, say, the 5 rating occurs more often than the 1 rating, this is taken into account. This is in contrast to random ratings that are drawn from a uniform distribution, e.g. 20% chance for each of 1 to 5. 