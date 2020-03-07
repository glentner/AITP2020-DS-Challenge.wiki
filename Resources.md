ITaP [Research Computing](https://www.rcac.purdue.edu) is providing exclusive access to high performance compute nodes
for each team. This includes not just a powerful system with many cores and abundant memory, but also a high performance
file system to work with the [dataset](Dataset). You can get the full details on all the information available regarding
Purdue's community cluster program on their website.

<br>

Account
-------

Each team should have been given a temporary username (something like "trainXX") and its associated password.
Each member of the team will use the same credentials to access resources.

<b style="background-color: pink !important;">
Note: Since you will be on the same account as your teammates be sure to isolate your work in a separate
folder (i.e., clone the repository under <em>your</em> name so you don't clobber each other)!
</b>


<br><br>


Computing
---------

You can get on the cluster in a few different ways. The original, classic thing to do is to login via a secure
shell on the command line (i.e., `ssh trainXX@brown.rcac.purdue.edu`). Alternatively, there is a 
[remote desktop](https://desktop.brown.rcac.purdue.edu) interface available via your browser:

    https://desktop.brown.rcac.purdue.edu

Both of these and more are accessible via the new [Gateway](https://gateway.brown.rcac.purdue.edu) interface.
To access _your_ node you'll need to request an interactive job using the _queue_ we've setup for this competition
(e.g., `-q dscomp` from the command line or by selecting `dscomp` from the dropdown on Gateway).


<br>

Data Storage
------------

High performance computing clusters employ multiple data storage systems, each designed for a specific purpose. Each of these
file systems are networked and available on each and every node in the cluster in exactly the same way 
(i.e., at the same path). With your account, you will have both a _home_ directory and a _scratch_ directory.

Your _home_ directory (e.g., `/home/trainXX/`) is extremely limited in capacity (25 Gb) and will not be
sufficient for this competition. Your _scratch_ directory is on a different file system but available in the
same way (e.g., `/scratch/brown/trainXX/`). There is a per user 200 TB quota, so plenty of space.

Your first order of business should be to clone the fork you made of this repository there and then copy over the
datasets from the public space.

```
trainXX ~$ cd /scratch/brown/trainXX
trainXX ~$ mkdir data
trainXX ~$ scp /home/glentner/public/datasets/noaa/gsod.*.csv data/
```


<br>

Software
--------

More details will be provided on the [Technology](Technology) wiki page.  Most of the software tools, frameworks,
and compilers you could want are already provided on the cluster, and available via the _module_ system.

<br>

---

Previous: **[Scoring](Scoring)** &nbsp; | &nbsp;
Next: **[Technology](Technology)**
