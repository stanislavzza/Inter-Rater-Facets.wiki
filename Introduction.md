# Introduction to _Inter-Rater Facets_

IRF is a R/Shiny application (for installation instructions, see the READ.ME file in the distribution) intended to help with the analysis of discrete data where we have multiple perspectives on the same subject. This could include product reviews, course evaluations of teachers, or rubric ratings of some object of study, where multiple raters assign scores. The usefulness of the software is in providing detail about how well the ratings agree with one another (i.e. how well we can distinguish them from random numbers), and specifically where within the rating scale we find strengths and weaknesses. 

For example, here's some real rating data on a five point (0-4) scale, with one of the graphs from IRF shown.

![Bar graph showing actual vs expected match rates](http://i.imgur.com/BwoMJe8.png) 

The bars in the graph show the actual rater agreement frequencies for each response category, and the plus signs mark where we would expect the rates to be if the ratings were randomly assigned from the given distribution of ratings. The percentage at the top shows the increase of actuals over expected. We generally want high rater agreement so we want to see large numbers at the top. Here we see good positive numbers at the right of the scale, but not at the left. For the zero and one ratings, our raters are agreeing at a rate no better than chance. In this case, it is likely a consequence of the way the lower end of the rating rubric is described, and that will be fixed next time around. 

This is great information, but we can take an even more detailed look by comparing ratings from each category 0-4 to each other one. The method used to do this is based on ["A Geometric Approach to Conditional Inter-Rater Agreement"](https://dl.dropboxusercontent.com/u/31786941/InterRaterFacets.pdf).

![Facets graph showing comparisons of each outcome to each other outcome.](http://i.imgur.com/mh18wlM.png)

This graph consists of facets that compare one rating value to another, such as 3 vs 4 in the lower right. Represented in each facet are two kinds of information, drawn in parallel for comparison. The solid line represents the average “by chance” agreement of raters, as if all the ratings were put into a salt cellar and then dispensed by shaking them out. This is not the worst possible agreement, but the average one would expect from purely random assignment. In comparison, the dotted line shows each of the actual ratings in the data set, one dot for one subject. Where the dotted line lies above the solid reference line represents greater than chance agreement. The vertical and horizontal segments show exact agreements that a case is one value or the other (in the lower right, horizontal means all 3s and vertical means all 4s). The horizontal segments similarly show perfect agreement about failing a portfolio. In comparison to the solid line, we can see that there are more agreements than random for some facets but not others.

By design, the facets along the main diagonal (top left to bottom right) show the agreement between _adjacent_ ratings. In the case of ordinal ratings, which these are, this is meaningful because we would expect the raters to have a harder time distinguishing between 3 and 4 than they do between 2 and 4. We can see this comparison in the bottom right two graphs. Use the K (kappa) statistic for a rough guide as to the effect size of the raters over randomness. K increases from .42 to .64 as we move from separation by one to separation by two. We want to see this for ratings that are working well. 

On the other hand, we see a problem at the top of the facet graphs in that 1 versus 2 and 1 versus 3 are distinguishing cases no better than random (the p-value being large tells us these are not distinguishable from random). This reiterates what we found in the previous graph, but with more detail. 

See the [Reports page](https://github.com/stanislavzza/Inter-Rater/wiki/Reports) in the wiki for more information.





