I'd like to make my pipeline work with MS-GF+, Andromeda (from MaxQuant), and X!Tandem. 

Before I start adding these search engines, I need to clean up and organize my codebase. tPipeProject.py is massive, and the utility names (all beginning with tPipe) give the impression that this pipeline is only for use with Tide. 

There are three categories of utilities. The first are utilities that have no dependence on the search engine used. We'll call these "base utilities" These are:

* AddHLA
* AddMGF
* AddFASTA
* RunNetMHC
* KChop
* ShowCommandHistory
* CreateTargetSet
* Intersect
* Initialize
* ListFASTA
* ListHLA
* ListMGF
* ListPeptideLists

The following utilities should also be in this category, but have not been created yet as of June 5th, 2018:

* ListNetMHCRuns
* ListTargetSets
* ExportPeptides (use this to export peptides found in FilteredSearchResult, TargetSet or PeptideList)


Each of these utilities relies on functions found in tPipeProject.py. We should have a file called PipelineBase.py that these functions can be moved to. Any function that does not depend on the search engine being used should be moved to this file (and create a class called PipelineBase). 

The second category of utilities interface directly with the search engine. Call these "engine utilities" Each should have an argument specifying which search engine to use (tide, andromeda, msgf+ or x!tandem):

* CreateIndex
* RunSearch
* ListIndices (currently called "ListTideIndex")
* ListSearches (currently called "ListTideSearch")

The functions in tPipeProject.py that these utilities rely on should be moved to SearchEngine.py. 


The third category of utilities are those used for post-processing. 

* RunAssignConfidence
* RunPercolator
* FilterQValue

Note that FilterQValue has not been created yet, as of June 5th, 2018. FilterQValue should filter an AssignConfidence run, MS-GF+ search, or Percolator run by q-value, and save the results as a FilteredSearchResult (which can then be exported using ExportPeptides). Then, we can remove the FilterAssignConfidence, SaveAssignConfidencePeptides, and SavePercolatorPeptides utilities. The functions in tPipeProject.py that these three utilities rely on, that cannot be moved to SearchEngine.py or PipelineBase.py should be moved to PostProcessing.py

So, here is the to-do:

1. Seperate the functions in tPipeProject.py into PipelineBase.py, SearchEngine.py and PostProcessing.py (this includes modifying the utilities that rely on these functions to use them in their new file/class).
2. Write about any architectural changes done in step 1 in the wiki. 
3. Create missing utilities: ListNetMHCRuns, ListTargetSets, ExportPeptides, FilterQValue, and remove FilterAssignConfidence, SaveAssignConfidencePeptides and SavePercolatorPeptides.
4. Rename all utilities
5. Figure out how to link FilteredSearchResult with whatever assigned it the q-values (percolator, assign-confidence, or MS-GF+)
6. Modify the pipeline to work with MS-GF+.
