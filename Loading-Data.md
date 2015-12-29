IRF relies on data in a comma-separated format. At present there are three types of data that are meaningful in the analysis IRF can perform: subject IDs, outcome names, and rating data. Any of these can be numerical or nominal data (quoted or unquoted characters or character strings).  Other types of data, such as a rater ID, can be included, but are not used. The data are expected to be in columns with the same number of rows, making a rectangle, and with column headers. The columns can be in any order. The program will "fix" any column names that do not fit R's naming convention, e.g. by replacing spaces with dots. These data elements can be arranged in three ways.

Rating data can include blanks, which must be encoded as empty data (two commas with nothing between, like '').  This means that you don't have to have the same number of raters per subject, which is very handy. Some systems encode blanks as zeros or other characters like "NULL". Those will have to be replaced with emptiness before loading the data into IRF.


There are several sample files included with the source code in the sample/ directory:

* wideColumns.csv -- type 1 below
* wideRaters.csv -- type 2 below with a subject ID column 
* narrow.csv -- type 3 below
* random.csv -- random ratings in type 2 format with no ID column
* perfect.csv -- perfect matched ratings in type 2 format with no ID column

### Type 1. Objectives in Columns
This format must have a subject column and any number of objective columns with ratings under each, like:

    SubjectID,Outcome1,Outcome2
    S1234,2,3
    S1234,2,4

Note that subject IDs will need to be repeated if there is going to be any possibility of rater agreement. 

With this data type, you will need to specify the column that holds the subject IDs and then click the button to finish. 
![Type 1 upload](http://i.imgur.com/KLYmkX8.png)

### Type 2. Raters in Columns
This format doesn't have to have a subject ID column; one will be automatically generated under the assumption that each row is a unique subject. If you do provide a subject ID column, that will be used instead. This is a 'wide' format like type 1, but with raters across the top:

    Optional_SubjectID,Rater1,Rater2
    S1234,2,3
    S1235,2,4

![Type 2 upload](http://i.imgur.com/G5hx98d.png)

If you have no ID column, select [None].
By the nature of this data type, you can only have one outcome, which will show up in a column named Outcome, with another column named Rating. 

### Type 3. Narrow format
You may have data that has one piece of information in each row, including a subject ID, the name of an outcome, and a rating for that outcome, looking like this:

    SubjectID,OutcomeName,Rating
    S1234,Writing,2
    S1234,Speaking,3

As with Type 1 data, subjects will appear more than once if we are to calculate agreement. Presumably at least some of the data has repeated ratings by different raters, that might look like:

    S1234,Writing,2
    S1234,Writing,3

![](http://i.imgur.com/6CK54h3.png)

### Checking the Data
The program will automatically scan the data to see what might be useful. You'll see a searchable, sortable table with all the data columns that looks like this:

![Data Summary](http://i.imgur.com/ZOFsG9R.png)

If an outcome has too many unique values (more than 10), it will be dropped from further consideration. So if you have ratings on a 1-100 scale or something, you'll need to bin them first if you want to use IRF. Also, if there are fewer than 10 matches in the data, the column is also dropped.