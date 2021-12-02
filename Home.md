Welcome to the Inter-Rater Facets wiki! This project came out of trying to give good feedback to users of assessment data, who often had rubric ratings they didn't know what to do with. One thing we can do is evaluate the reliability of the ratings by calculating rater agreement. Unfortunately, the statistics I could find, like the Cohen or Fleiss Kappa, or any number of others, did not give me the level of detail I was looking for. This app gives conditional reports that tunnel down to the level of individual response choices (like "strongly agree") and the interactions between these. It may be that a rating scale has good agreement on the ends, where exceptional cases are categorized, but muddy in the middle. With use, it becomes easy to spot these and other patterns of rater agreement, and to investigate the data in a detailed way that's not possible with a single index. If you're looking for more traditional measures of agreement and reliability, try [the R package 'irr'](https://cran.r-project.org/web/packages/irr/irr.pdf). In IRF, the conditional Kappas on each response choice are computed by using the method from that package's function kappam.fleiss(ratings,exact=FALSE,detail=TRUE).

For more description and use cases, see [here](https://highered.blogspot.com/2019/11/transforming-ordinal-scales.html), [here](https://highered.blogspot.com/2019/11/variations-on-latent-scales.html), and [here](https://highered.blogspot.com/2019/12/finding-latent-mean-scores.html). 

## The Online App

If you want to try out the application without installing any software, you can find it [here](https://surveyprospector.shinyapps.io/Inter-Rater). If you use it for analysis of educational data, be mindful of FERPA requirements, and don't use real student IDs. This site is a free service provided by shinyapps.io, and once it reaches its monthly quota it will cease working until the next month. 

## Installation

Everything that you need is free, and can be downloaded in a few minutes.
1. R from http://www.r-project.org/
2. RStudio from http://www.rstudio.com/products/rstudio/download/
3. The three source files in this repository that end with .R. 

Create a folder somewhere called InterRaterFacets, and put the source files in it (all you really need is the three .R files). Then launch RStudio and load the necessary libraries by running at the command prompt (lower left window):

install.packages(c("shiny","tidyr","ggplot2"))

Now use the File menu to find and open ui.R in the InterRaterFacets folder. Look for a green arrow with "Run App" near the top of the screen. Click that to run the app.

# Citation
Please cite DOI 10.5281/zenodo.44999 if you publish work based on this software.

## Acknowledgements

Thanks to Josie Welsh for her collaboration on the first version of this software, to Joe Moxley for a great data set to test with, and to the long list of other people I've bugged to give me data to try out. 

Thanks to Matthias Gamer, Jim Lemon, Ian Fellows, and Puspendra Singh for library(irr), and to Hadley Wickham for all the wonderful parts of R that wouldn't have existed without his hard work, and to all those out there working on R/RStudio and the packages that make it so productive.

## Contact Information

David Eubanks
deubanks.office@gmail.com