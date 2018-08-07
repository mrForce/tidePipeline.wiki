I'm just storing notes that I take as I work on the project.

Aug, 7 2018:

The parameter stuff is important, so let's take care of it now. Here are the tables I need to create in the Alembic upgrade script:

* MaxQuantParameterFile
* TideSearchParameterFile
* TideIndexParameterFile
* AssignConfidenceParameterFile
* PercolatorParameterFile

And the following columns:

* idParameterFile in MaxQuantSearch
* idParameterFile in TideSearch
* idParameterFile in AssignConfidence
* idParameterFile in Percolator

For MaxQuantSearch, TideSearch, AssignConfidence and Percolator, we'll take the collection of param files, and group together runs with identical parameter files. For each group of runs, we'll present the run names to the user running the upgrade, who will decide on the name of the parameter file.

Let's try to use the alembic auto-upgrade tool (this will create the skeleton code, but I will need to modify it substantially). 