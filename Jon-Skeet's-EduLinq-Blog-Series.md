[Jon Skeet] has done a [blog series on re-implementing LINQ to Objects][series]
that is very educational if you want to dig deeper and understand how each of
the [Standard Query Operators] may be implemented. For example, topics like
deferred execution are often misunderstood. Walking through the implementation,
however, can go a long way to clarify things.

1. [Introduction](https://codeblog.jonskeet.uk/2010/09/03/reimplementing-linq-to-objects-part-1-introduction/)
2. [Where](https://codeblog.jonskeet.uk/2010/09/03/reimplementing-linq-to-objects-part-2-quot-where-quot/)
3. [Select](https://codeblog.jonskeet.uk/2010/12/23/reimplementing-linq-to-objects-part-3-quot-select-quot-and-a-rename/)
4. [Range](https://codeblog.jonskeet.uk/2010/12/24/reimplementing-linq-to-objects-part-4-range/)
5. [Empty](https://codeblog.jonskeet.uk/2010/12/24/reimplementing-linq-to-objects-part-5-empty/)
6. [Repeat](https://codeblog.jonskeet.uk/2010/12/24/reimplementing-linq-to-objects-part-6-repeat/)
7. [Count and LongCount](https://codeblog.jonskeet.uk/2010/12/26/reimplementing-linq-to-objects-part-7-count-and-longcount/)
8. [Concat](https://codeblog.jonskeet.uk/2010/12/27/reimplementing-linq-to-objects-part-8-concat/)
9. [SelectMany](https://codeblog.jonskeet.uk/2010/12/27/reimplementing-linq-to-objects-part-9-selectmany/)
10. [Any and All](https://codeblog.jonskeet.uk/2010/12/28/reimplementing-linq-to-objects-part-10-any-and-all/)
11. [First, Single, Last and the *OrDefault versions](https://codeblog.jonskeet.uk/2010/12/29/reimplementing-linq-to-objects-part-11-first-single-last-and-the-ordefault-versions/)
12. [DefaultIfEmpty](https://codeblog.jonskeet.uk/2010/12/29/reimplementing-linq-to-objects-part-12-defaultifempty/)
13. [Aggregate](https://codeblog.jonskeet.uk/2010/12/30/reimplementing-linq-to-objects-part-13-aggregate/)
14. [Distinct](https://codeblog.jonskeet.uk/2010/12/30/reimplementing-linq-to-objects-part-14-distinct/)
15. [Union](https://codeblog.jonskeet.uk/2010/12/30/reimplementing-linq-to-objects-part-15-union/)
16. [Intersect](https://codeblog.jonskeet.uk/2010/12/30/reimplementing-linq-to-objects-part-16-intersect-and-build-fiddling/)
17. [Except](https://codeblog.jonskeet.uk/2010/12/30/reimplementing-linq-to-objects-part-17-except/)
18. [ToLookup](https://codeblog.jonskeet.uk/2010/12/31/reimplementing-linq-to-objects-part-18-tolookup/)
19. [Join](https://codeblog.jonskeet.uk/2010/12/31/reimplementing-linq-to-objects-part-19-join/)
20. [ToList](https://codeblog.jonskeet.uk/2011/01/01/reimplementing-linq-to-objects-part-20-tolist/)
21. [GroupBy](https://codeblog.jonskeet.uk/2011/01/01/reimplementing-linq-to-objects-part-21-groupby/)


[Jon Skeet]: http://msmvps.com/blogs/jon_skeet/
[series]: http://msmvps.com/blogs/jon_skeet/archive/tags/Edulinq/default.aspx
[Standard Query Operators]: http://msdn.microsoft.com/en-us/library/bb394939.aspx
