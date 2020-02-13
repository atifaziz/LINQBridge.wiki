[Jon Skeet] has done a [blog series on re-implementing LINQ to Objects][series]
that is very educational if you want to dig deeper and understand how each of
the [Standard Query Operators] may be implemented. For example, topics like
deferred execution are often misunderstood. Walking through the implementation,
however, can go a long way to clarify things.

1. [Introduction](https://msmvps.com/blogs/jon_skeet/archive/2010/09/03/reimplementing-linq-to-objects-part-1-introduction.aspx)
2. [Where](https://msmvps.com/blogs/jon_skeet/archive/2010/09/03/reimplementing-linq-to-objects-part-2-quot-where-quot.aspx)
3. [Select](https://msmvps.com/blogs/jon_skeet/archive/2010/12/23/reimplementing-linq-to-objects-part-3-quot-select-quot-and-a-rename.aspx)
4. [Range](https://msmvps.com/blogs/jon_skeet/archive/2010/12/24/reimplementing-linq-to-objects-part-4-range.aspx)
5. [Empty](https://msmvps.com/blogs/jon_skeet/archive/2010/12/24/reimplementing-linq-to-objects-part-5-empty.aspx)
6. [Repeat](https://msmvps.com/blogs/jon_skeet/archive/2010/12/24/reimplementing-linq-to-objects-part-6-repeat.aspx)
7. [Count and LongCount](https://msmvps.com/blogs/jon_skeet/archive/2010/12/26/reimplementing-linq-to-objects-part-7-count-and-longcount.aspx)
8. [Concat](https://msmvps.com/blogs/jon_skeet/archive/2010/12/27/reimplementing-linq-to-objects-part-8-concat.aspx)
9. [SelectMany](https://msmvps.com/blogs/jon_skeet/archive/2010/12/27/reimplementing-linq-to-objects-part-9-selectmany.aspx)
10. [Any and All](https://msmvps.com/blogs/jon_skeet/archive/2010/12/28/reimplementing-linq-to-objects-part-10-any-and-all.aspx)
11. [First, Single, Last and the *OrDefault versions](https://msmvps.com/blogs/jon_skeet/archive/2010/12/29/reimplementing-linq-to-objects-part-11-first-single-last-and-the-ordefault-versions.aspx)
12. [DefaultIfEmpty](https://msmvps.com/blogs/jon_skeet/archive/2010/12/29/reimplementing-linq-to-objects-part-12-defaultifempty.aspx)
13. [Aggregate](https://msmvps.com/blogs/jon_skeet/archive/2010/12/30/reimplementing-linq-to-objects-part-13-aggregate.aspx)
14. [Distinct](https://msmvps.com/blogs/jon_skeet/archive/2010/12/30/reimplementing-linq-to-objects-part-14-distinct.aspx)
15. [Union](https://msmvps.com/blogs/jon_skeet/archive/2010/12/30/reimplementing-linq-to-objects-part-15-union.aspx)
16. [Intersect](https://msmvps.com/blogs/jon_skeet/archive/2010/12/30/reimplementing-linq-to-objects-part-16-intersect-and-build-fiddling.aspx)
17. [Except](https://msmvps.com/blogs/jon_skeet/archive/2010/12/30/reimplementing-linq-to-objects-part-17-except.aspx)
18. [ToLookup](https://msmvps.com/blogs/jon_skeet/archive/2010/12/31/reimplementing-linq-to-objects-part-18-tolookup.aspx)
19. [Join](https://msmvps.com/blogs/jon_skeet/archive/2010/12/31/reimplementing-linq-to-objects-part-19-join.aspx)
20. [ToList](https://msmvps.com/blogs/jon_skeet/archive/2011/01/01/reimplementing-linq-to-objects-part-20-tolist.aspx)
21. [GroupBy](https://msmvps.com/blogs/jon_skeet/archive/2011/01/01/reimplementing-linq-to-objects-part-21-groupby.aspx)


[Jon Skeet]: http://msmvps.com/blogs/jon_skeet/
[series]: http://msmvps.com/blogs/jon_skeet/archive/tags/Edulinq/default.aspx
[Standard Query Operators]: http://msdn.microsoft.com/en-us/library/bb394939.aspx
