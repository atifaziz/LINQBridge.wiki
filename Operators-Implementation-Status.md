# Operators Implementation Status

Implementation status of all Standard Query Operators:

![Meter](https://chart.apis.google.com/chart?chs=225x125&cht=gom&chd=t:100)

All of the following standard query operators are implemented and
supported:


## Restriction operators

* [`Where`](https://msdn.microsoft.com/en-us/library/system.linq.enumerable.where.aspx)


## Projection operators

* [`Select`](https://msdn.microsoft.com/en-us/library/system.linq.enumerable.select.aspx)
* [`SelectMany`](https://msdn.microsoft.com/en-us/library/system.linq.enumerable.selectmany.aspx)


## Partitioning operators
* [`Take`](https://msdn.microsoft.com/en-us/library/bb503062.aspx)
* [`Skip`](https://msdn.microsoft.com/en-us/library/bb358985.aspx)
* [`TakeWhile`](https://msdn.microsoft.com/en-us/library/system.linq.enumerable.takewhile.aspx)
* [`SkipWhile`](https://msdn.microsoft.com/en-us/library/system.linq.enumerable.skipwhile.aspx)


## Join operators

* [`Join`](https://msdn.microsoft.com/en-us/library/system.linq.enumerable.join.aspx)
* [`GroupJoin`](https://msdn.microsoft.com/en-us/library/system.linq.enumerable.groupjoin.aspx)


## Concatenation operator

* [`Concat`](https://msdn.microsoft.com/en-us/library/bb302894.aspx)


## Ordering operators

* [`ThenBy`](http://msdn.microsoft.com/en-us/library/system.linq.enumerable.thenby.aspx)/[`OrderBy`](https://msdn.microsoft.com/en-us/library/system.linq.enumerable.orderby.aspx)
* [`Reverse`](https://msdn.microsoft.com/en-us/library/bb358497.aspx)


## Grouping operators

* [`GroupBy`](https://msdn.microsoft.com/en-us/library/system.linq.enumerable.groupby.aspx)


## Set operators

* [`Distinct`](https://msdn.microsoft.com/en-us/library/system.linq.enumerable.distinct.aspx)
* [`Union`](https://msdn.microsoft.com/en-us/library/system.linq.enumerable.union.aspx)
* [`Intersect`](https://msdn.microsoft.com/en-us/library/system.linq.enumerable.intersect.aspx)
* [`Except`](https://msdn.microsoft.com/en-us/library/system.linq.enumerable.except.aspx)


## Conversion operators

* [`ToArray`](https://msdn.microsoft.com/en-us/library/bb298736.aspx)
* [`ToList`](https://msdn.microsoft.com/en-us/library/bb342261.aspx)
* [`ToDictionary`](https://msdn.microsoft.com/en-us/library/system.linq.enumerable.todictionary.aspx)
* [`ToLookup`](https://msdn.microsoft.com/en-us/library/system.linq.enumerable.tolookup.aspx)
* [`OfType`](https://msdn.microsoft.com/en-us/library/bb360913.aspx)
* [`Cast`](https://msdn.microsoft.com/en-us/library/bb341406.aspx)


## Equality operator

* [`SequenceEqual`](https://msdn.microsoft.com/en-us/library/system.linq.enumerable.sequenceequal.aspx)


## Element operators

* [`First`](https://msdn.microsoft.com/en-us/library/system.linq.enumerable.first.aspx)
* [`FirstOrDefault`](https://msdn.microsoft.com/en-us/library/system.linq.enumerable.firstordefault.aspx)
* [`Last`](https://msdn.microsoft.com/en-us/library/system.linq.enumerable.last.aspx)
* [`LastOrDefault`](https://msdn.microsoft.com/en-us/library/system.linq.enumerable.lastordefault.aspx)
* [`Single`](https://msdn.microsoft.com/en-us/library/system.linq.enumerable.single.aspx)
* [`SingleOrDefault`](https://msdn.microsoft.com/en-us/library/system.linq.enumerable.singleordefault.aspx)
* [`ElementAt`](https://msdn.microsoft.com/en-us/library/bb299233.aspx)
* [`ElementAtOrDefault`](https://msdn.microsoft.com/en-us/library/bb494386.aspx)
* [`DefaultIfEmpty`](https://msdn.microsoft.com/en-us/library/system.linq.enumerable.defaultifempty.aspx)


## Generation operators

* [`Range`](https://msdn.microsoft.com/en-us/library/system.linq.enumerable.range.aspx)
* [`Repeat`](https://msdn.microsoft.com/en-us/library/bb348899.aspx)
* [`Empty`](https://msdn.microsoft.com/en-us/library/bb341042.aspx)


## Quantifiers

* [`Any`](https://msdn.microsoft.com/en-us/library/system.linq.enumerable.any.aspx)
* [`All`](https://msdn.microsoft.com/en-us/library/bb548541.aspx)
* [`Contains`](https://msdn.microsoft.com/en-us/library/system.linq.enumerable.contains.aspx)


## Aggregate operators

* [`Count`](https://msdn.microsoft.com/en-us/library/system.linq.enumerable.count.aspx)
* [`LongCount`](https://msdn.microsoft.com/en-us/library/system.linq.enumerable.longcount.aspx)
* [`Sum`](https://msdn.microsoft.com/en-us/library/system.linq.enumerable.sum.aspx)
* [`Min`](https://msdn.microsoft.com/en-us/library/system.linq.enumerable.min.aspx)
* [`Max`](https://msdn.microsoft.com/en-us/library/system.linq.enumerable.max.aspx)
* [`Average`](https://msdn.microsoft.com/en-us/library/system.linq.enumerable.average.aspx)
* [`Aggregate`](https://msdn.microsoft.com/en-us/library/system.linq.enumerable.aggregate.aspx)


## Other

* [`AsEnumerable`](https://msdn.microsoft.com/en-us/library/bb335435.aspx)
