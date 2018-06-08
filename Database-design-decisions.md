A FilteredSearchResult should point to the assign-confidence, percolator, or MSGF+ run that it was derived from. I'm not entirely sure how to do this. I'll figure it out, and put my strategy and reasoning here before actually implementing it. 

I think an inheritence pattern is probably the best way to address this. The following provides useful information about inheritance in SQLAlchemy: [Mapping Class Inheritance Hierarchies](http://docs.sqlalchemy.org/en/latest/orm/inheritance.html). 

My planned hierarchy is like this:

![database](https://github.com/mrForce/tidePipeline/raw/msgf_plus/HierarchicalDatabase.png)


The classes representing the tables FilteredSearchResult, FilteredNetMHC, TargetSet and PeptideList all implement the AbstractPeptideCollection class. That way, each one is forced to implement the get_peptides method. However, this is _not_ a table hierarchy.

