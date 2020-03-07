The goal for today is somewhat open ended, but follows a logical sequence of stages not
all too different from what people in the data science community would recognize as the
typical order of affairs in any new exploratory data analysis project.

The expectation is that participants will not only demonstrate their skill in data
analysis and coding, but their knowledge and ingenuity with regard to the possible
directions to take a project.

The following are stages to be completed in this competition. They follow roughly a
progressive sequence, but are not necessarily chronological. It is upon the participant
to assess whether sufficient work has been done in each area.

<br>

## Stage 1: Data Extraction

All too often it is necessary to wrangle some large dump of data in a problematic format
before real analysis can even begin. The meta-data tables are not an issue, but the
tree-level data lives in a massive CSV file. Because of the sparse nature of this table
and the prevalence of small integers, the file explodes in memory when loaded.

Many popular platforms (e.g., Python and R) have methods that, deprived of context, are
greedy in assigning types to these data. The compute nodes have sufficient memory to load
the table regardless, but maybe only just. Typically, one would need to find a way of
partitioning the data in some way to work with it in pieces; or use techniques that allow
for out-of-core processing (e.g., using _Dask_ or _Spark_).

The first challenge will be to preprocess the tree data into a more memory efficient
structure and save it to a format that is significantly more performant in terms of
read/write speeds. There is not an exact solution here. Points will be given for
demonstrated understanding of the problem and a solution.

*Note: Participants have the option to neglect this stage and brute-force their way
through. Doing so is at the loss of any points here. An already preprocessed, more memory
efficient copy of the data can be provided upon request.*

<br>

## Stage 2: Data Validation

One of the difficult aspects of data science is in assessing the quality of data
available for a given purpose. The expectation is that participants will investigate the
quality of the data present, either in full or in part.

Any specific line of inquiry (in visualization or in pursuing particular insights) is
expected to have been assessed for missing or bad data. Specifically, the degree to which
missing/bad data is imputed or dealt with, points will be awarded for reasoning about why
it is or isn't appropriate to use a particular method or make a specific assumption.

<br>

## Stage 3: Descriptive Analysis

There is some overlap in the notion of descriptive analysis and the specific lines of
inquiry to be described in stage 5. This section exists to give space to any number of
analyses that could be done to understand the nature of the dataset.

E.g., investigate the frequency of observations (by species, over time, by region, ...).

<br>

## Stage 4: Informative Visualizations

Out of the millions of observations that compose the raw data, charts and visualizations;
both classic and exotic, can be the most compelling output of a data science project.
Especially to the degree that it allows one to convey a story to an audience that would
otherwise be inaccessible.

This dataset provides multiple dimensions across both space and time. Points will be
awarded for the density of information carried by a visualization and in particular its
quality and elegance. Better graphics capture the attention of more people.

<br>

## Stage 5: Insights

The following are the specific questions that teams should pursue during the challenge.
All of the previous stages may be satisfied in the pursuit of these questions. Although,
participants are not limited to only investigating these areas.

**Height**<br>
The omnipresent characteristic of a tree is it's height. What is the tallest tree? This
isn't a simple question, simple as it may seem. We have a representative sample of the
trees in the United States. How do the statistical distributions of heights differ
between species? By region? Are heights consistent over time? Are there significant
outliers that betray expectations?

* What is the tallest observed height of a tree for each species, what year was it 
  observed? Is the extreme value the appropriate representative of this metric?

**Diameter**<br>
The next most obvious thing you can measure for a tree is it's diameter. This is arguably
more strait forward than height. How do the statistical distributions of diameter differ
between species. How do they relate to height?

* What is the largest diameter tree for each species, what year was it observed?
  Is the extreme value the appropriate representative of this metric?

**Populations**<br>
This is a more advanced topic that every team may not get to. Using the observed trees, 
derive an approximation for population density and visualize the population density of
different species of tree over time.

* Compare the decadal mean population density over time of both White Oak and Maple
  trees. What might be the cause of this?

<br>

---

Previous: **[Dataset](Dataset)** &nbsp; | &nbsp;
Next: **[Submission](Submission)**
