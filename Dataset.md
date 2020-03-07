The data for this year's challenge comes from the _Forest Inventory and Analysis Database_.
This database represents decades of detailed observations of trees in the United States.

An overview of these data and the research being done in this area will be covered
briefly at the beginning of the challenge by our faculty sponsor.

<br>

## Background

_Quoted from the FIA User Guide._

> The Forest Inventory and Analysis (FIA) research program has been in existence since
> mandated by Congress in 1928. FIA's primary objective is to determine the extent,
> condition, volume, growth, and use of trees on the Nation's forest land. Before 1999,
> all inventories were conducted on a periodic basis. The passage of the 1998 Farm
> Bill requires FIA to collect data annually on plots within each State. This kind of
> up-to-date information is essential to frame realistic forest policies and programs.
> USDA Forest Service regional research stations are responsible for conducting these
> inventories and publishing summary reports for individual States.

<br>

Description
-----------

The dataset is composed of multiple separate tables. For the purposes of this challenge
we are interested in the _TREE_, _PLOT_, and _SPECIES_ table. The _TREE_ table contains
all of the observations of specific trees. The _PLOT_ table contains meta-data regarding
the plot areas where the tree specimens were observed. The _SPECIES_ table contains
meta-data on the species of trees represented in the inventory.

A complete [user guide](https://www.fia.fs.fed.us/library/database-documentation/current/ver60/FIADB%20User%20Guide%20P3_6-0-1_final.pdf) to the database is available via the forest service's
[website](https://www.fia.fs.fed.us). Detailed descriptions of the columns within each
table, what they do/don't represent, and how they relate to other columns can be found in
the user guide.

An explanation of how the inventory is constructed will be provided by the faculty
sponsor at the beginning of the challenge.

<br>

## Files

You can find all three tables as CSV files in a publicly accessible directory on the cluster.
Copy these files into your _scratch_ space!

```
trainXX ~ $ wc -l /home/glentner/public/dataset/fiadb/*.csv
    1694988 PLOT.csv
       2678 SPECIES.csv
   21950004 TREE.csv
   23647670 total
```



<br>

---

Previous: **[Overview](Overview)** &nbsp; | &nbsp;
Next: **[Challenge](Challenge)**
