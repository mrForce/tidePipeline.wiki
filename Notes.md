I'm just storing notes that I take as I work on the project.

August 22, 2018:
I'm going to add contaminants to the pipeline. There will be a ContaminantSet table in the database. When creating MSGF+ or Tide indices, we need to link to the ContaminantSet table(s). When exporting peptides, export two files: contaminants and non-contaminants

August 20th, 2018:
Finished alembic upgrade script. Two things left to do: Change existing code to work with the updated schema, and add the "clean" utility to clean up failed jobs (from when I was testing).

August 17th, 2018:
I'm not done with the alembic upgrade script from yesterday, but I have a better idea. Let's have a "clean" utility that will delete FilteredSearchResult (and Q-values -> search -> MGF) that have partOfIterative rows that don't have a linked iterative search, that way we can use the ORM. 

August 16th, 2018:
* Alembic upgrade script:  Link MGF files created in iterative searches via MSGFPlusIterativeRunMGFAssociation and TideIterativeRunMGFAssociation

FilteredSearchResult->QValueBase->SearchBase->MGF links with FilteredSearchResult->TideIterativeSearchRun or FilteredSearch->MSGFPlusIterativeRun search (FilteredSearchResult and TideIterativeSearchRun are linked via TideIterativeFilteredSearchAssociation; FilteredSearchResult and MSGFPlusIterativeSearchRun are linked via MSGFPlusIterativeSearchAssociation)

* Change code so it automatically creates MGF link
* Try deleting searches

August 14th, 2018:
* finish the remove_files functions in DB.py -- done at 11:25 AM
* alembic upgrade script that will adjust the resultFilePath column in the MSGFPlusSearch table so that it doesn't contain the name of the project -- done at 11:57 AM
* Fix generation of column value -- done at 11:57 AM
* Test deletion

August 13th, 2018:

I got MSGF+ Percolator to work with iterative searches. I'm going to add a utility for removing MSGF+ searches. 



August 12th, 2018:
I keep running into small bugs. I'm going to run pylint on Base.py, MSGFPlusEngine.py, Runners.py, PostProcessing.py, RunIterativeMSGFPlusSearch.py and ReportGeneration.py

I should use pylint going forward for checking for dumb little errors. Use this command to check all python files for errors:

`find . -iname "*.py" | xargs pylint -E > errors.txt`

August 10th:

Today, I'll focus on getting MSGF+ iterative search to work with Percolator. I need to modify:

* RunMSGFPlusIterativeSearch.py
* MSGFPlusEngine.py

Some other things to do:

* Make it so the iterative search procedure in MSGFPlusEngine.py can intelligently choose the row names so as to avoid duplicate row names
* Make it so user can avoid printing out rows associated with an iterative search:
* Tide Searches
* MSGF+ Searches
* Percolator runs
* Assign-Confidence runs
* MGF

I'm going to have to add a column to the MGF, SearchBase, QValueBase and FilteredSearchResult called "part_of_iterative_search". I think that's the simplest way of addressing this issue. 
Can we generic-ize the iterative search procedure? 

August 8th:

I'm changing the input to FilteredQValue.py, so that 'type' parameter is either ['assign-confidence', 'msgf', 'percolator'] rather than ['assign_confidence', 'MSGF', 'percolator']. I need to start standardizing things like this. I'll need to go and change any bash scripts that call FilteredQValue.py

I'm done with the DB upgrade script (finally!). I ran the script for doing MSGF+ Percolator on Y3 and B22 with 1% and 2% NetMHC. Here's what else I need to do:

* For all tools, verify the existence of all rows specified by the user before doing anything else
* Finish AddParamFile tool -- done. 
* Get MSGF+ Iterative to also work with Percolator

I also figured out a really cool trick that makes creating custom exceptions quicker: https://bloggingwithforce.wordpress.com/2018/08/08/rapid-exception-definitions-in-python/ 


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

