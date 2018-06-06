A FilteredSearchResult should point to the assign-confidence, percolator, or MSGF+ run that it was derived from. I'm not entirely sure how to do this. I'll figure it out, and put my strategy and reasoning here before actually implementing it. 

I think an inheritence pattern is probably the best way to address this. The following provides useful information about inheritance in SQLAlchemy: [Mapping Class Inheritance Hierarchies](http://docs.sqlalchemy.org/en/latest/orm/inheritance.html). 

My planned hierarchy is like this:

![database](https://github.com/mrForce/tidePipeline/raw/msgf_plus/HierarchicalDatabase.png)

It isn't possible to do multiple inheritance with SQLAlchemy tables, so I compromised on MSGFPlus