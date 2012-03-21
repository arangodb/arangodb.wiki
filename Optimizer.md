# Query optimizer

The AQL query optimizer inspects incoming select queries and applies
simple transformations to optimize them. The goal of all optimization is
to do less work when executing the query and produce the results faster.

<a name="1OptimizerTransformations"></a>
## Optimizer transformations

Currently, the AQL query optimizer applies the following
transformations:
<ul><li>
constant folding: numeric literals, boolean values and null are folded
if possible in the select part, on clause, where clause and order by
parts of queries. Constant folding is applied for arithmetic and logical
operators if both operands are constants. Furthermore, constant string
literal comparisons are evaluated during parsing and replaced with their
results. Idem comparisons of collection attributes (e.g. <tt>users.id ==
users.id</tt> or <tt>locs.lat != locs.lat</tt>) are also replaced with
the boolean result of the comparison.
</li><li>
where clause removal: if the where clause evaluates to a constant value,
it is removed completely. If this constant always evaluates to false,
the entire query execution is skipped because the result would be empty
anyway.
</li><li>
order by removal: all order by expressions in a query that evaluate to a
constant value are removed as they would not influence the sorting. This
might lead to all order by parts being removed.
</li><li>
join removal: if a collection is left join'd, right join'd, or list
join'd but is not referenced anywhere in the select, where, or order by
clauses, it will not influence the results produced by the query. There
is no need to execute the join on the collection and thus the join is
removed.
</li><li>
range optimization: invalid value ranges in the where clause are
detected for fields if the values are numbers or strings and the
operators equality, greater/greater than, less/less than are used, and
the range conditions are combined with logical ands. For example, the
following range condition will be detected as being impossible and
removed: <tt>users.id \> 3 && users.id < 3</tt>
</li></ul>


<a name="1OptimizerIssues"></a>
## Optimizer issues

The optimizer currently cannot optimize subconditions combined with a
logical <tt>||</tt>. Furthermore, it will not optimize negated
conditions or subconditions. It can only combine multiple subconditions
on the same attribute if the compare values have the same type (numeric
or string). The optimizer will not merge conditions from the where
clause and any of the on clauses although this might be theoretically
possible in some cases.
