I'm just storing notes that I take as I work on the project.

Aug, 7 2018:

The parameter stuff is important, so let's take care of it now. 
Do it for:

* MaxQuantSearch -- code written
* TideSearch -- code written
* TideIndex -- code written
* AssignConfidence -- code written
* Percolator -- code written


For MaxQuantSearch, TideSearch, AssignConfidence and Percolator, we'll take the collection of param files, and group together runs with identical parameter files. For each group of runs, we'll present the run names to the user running the upgrade, who will decide on the name of the parameter file.

Let's try to use the alembic auto-upgrade tool (this will create the skeleton code, but I will need to modify it substantially). 

Now I need to modify tools so that they work with the parameter files stored in the project.

* Percolator -- done
* Assign-confidence -- done
* Tide Search -- done
* Tide Index -- done
* Maxquant -- done (already done!)