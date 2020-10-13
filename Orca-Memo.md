### Setup

Apply following GUCs in psql session:
```
-- output to console
SET client_min_messages=log;
-- print memo to log so that we can read memo.
SET optimizer_print_memo_after_optimization=on;
-- print optimization context so that we can follow memo decisions
SET optimizer_print_optimization_context=on;
```

### How to traverse a memo
Let's start with simple case with multiple paths.
```sql
CREATE TABLE t(a int);
EXPLAIN SELECT * FROM t t1 JOIN t t2 ON t1.a=t2.a;
```

First find `ROOT` label. In this example `ROOT` began at Group 5:
```
ROOT
Group 5 (#GExprs: 8):
  0: CLogicalNAryJoin [ 0 1 4 ]
  1: CLogicalInnerJoin [ 0 1 4 ]
  2: CLogicalInnerJoin [ 1 0 4 ]
  3: CPhysicalInnerHashJoin (High) [ 1 0 4 ]
    Cost Ctxts:
      main ctxt (stage 0)1.0, child ctxts:[6, 6], rows:1.000000 (group), cost: 862.000429
      main ctxt (stage 0)1.2, child ctxts:[5, 5], rows:1.000000 (group), cost: 862.000643
      main ctxt (stage 0)1.3, child ctxts:[4, 4], rows:1.000000 (group), cost: 862.000537
      main ctxt (stage 0)0.3, child ctxts:[4, 4], rows:1.000000 (group), cost: 862.000537
  4: CPhysicalInnerNLJoin [ 1 0 4 ]
    Cost Ctxts:
      main ctxt (stage 0)1.3, cost lower bound: 1324031.092755   PRUNED
      main ctxt (stage 0)0.3, cost lower bound: 1324031.116949   PRUNED
  5: CPhysicalInnerHashJoin (High) [ 0 1 4 ]
    Cost Ctxts:
      main ctxt (stage 0)1.0, child ctxts:[3, 3], rows:1.000000 (group), cost: 862.000429
      main ctxt (stage 0)1.2, child ctxts:[2, 2], rows:1.000000 (group), cost: 862.000643
      main ctxt (stage 0)1.3, child ctxts:[0, 0], rows:1.000000 (group), cost: 862.000537
      main ctxt (stage 0)0.3, child ctxts:[0, 0], rows:1.000000 (group), cost: 862.000537
  6: CPhysicalInnerNLJoin [ 0 1 4 ]
    Cost Ctxts:
      main ctxt (stage 0)1.3, cost lower bound: 1324031.092755   PRUNED
      main ctxt (stage 0)0.3, cost lower bound: 1324031.116949   PRUNED
  7: CPhysicalMotionGather(master) [ 5 ]
    Cost Ctxts:
      main ctxt (stage 0)0.0, child ctxts:[1], rows:1.000000 (group), cost: 862.000458
  Grp OptCtxts:
    0 (stage 0): (req CTEs: [], ...) => Best Expr:7
    1 (stage 0): (req CTEs: [], ...) => Best Expr:5
```
In `ROOT` group we begin at group optimization context (`Grp OptCtxts`) 0.

```
Group 5 (#GExprs: 8):
  ...
  Grp OptCtxts:
    0 (stage 0): (req CTEs: [], ...) => Best Expr:7
```

In this case, it picks best expression 7 (`Best Expr:7`). If we look at `Expr:7`...

```
Group 5 (#GExprs: 8): 
  ...
  7: CPhysicalMotionGather(master) [ 5 ]
    Cost Ctxts:
      main ctxt (stage 0)0.0, child ctxts:[1], rows:1.000000 (group), cost: 862.000458 
```

We see `CPhysicalMotionGather(master) [ 5 ]`. This tells us that the next group is again Group 5. There is also a single entry in cost context with cost 862.000458 and `child ctxts:[1]`.  This tells us that the next group optimization context is 1.

```
Group 5 (#GExprs: 8):
  ...
  Grp OptCtxts:
    ...
    1 (stage 0): (req CTEs: [], ...) => Best Expr:5
```

Group optimization context 1 indicates that the next expression is `Expr:5`.

```
Group 5 (#GExprs: 8):
  ...
  5: CPhysicalInnerHashJoin (High) [ 0 1 4 ]
    Cost Ctxts:
      main ctxt (stage 0)1.0, child ctxts:[3, 3], rows:1.000000 (group), cost: 862.000429
      main ctxt (stage 0)1.2, child ctxts:[2, 2], rows:1.000000 (group), cost: 862.000643
      main ctxt (stage 0)1.3, child ctxts:[0, 0], rows:1.000000 (group), cost: 862.000537
      main ctxt (stage 0)0.3, child ctxts:[0, 0], rows:1.000000 (group), cost: 862.000537
```

If we look at `Expr:5`, we see `CPhysicalInnerHashJoin (High) [ 0 1 4 ]`.  This is read as `[ outer, inner, scalar ]`. There are 4 cost contexts and the lowest cost is `862.000429`.

```
main ctxt (stage 0)1.0, child ctxts:[3, 3], rows:1.000000 (group), cost: 862.000429
```

The lowest cost has child contexts `[3, 3]` which is read as `[ outer, inner ]`.  If we stitch this together we get:
- outer child: group 0, optimization context 3
- inner child: group 1, optimization context 3
- scalar child: group 4, no optimization context.

Let's continue with the outer child (group 0 with context 3):
```
Group 0 (#GExprs: 4):
  0: CLogicalGet "t" ("t"), Columns: ["a" (0), "ctid" (1), "xmin" (2), "cmin" (3), "xmax" (4), "cmax" (5), "tableoid" (6), "gp_segment_id" (7)] Key sets: {[1,7]} [ ]
  1: CPhysicalTableScan "t" ("t") [ ]
    Cost Ctxts:
      main ctxt (stage 0)3.0, child ctxts:[], rows:1.000000 (group), cost: 431.000019
      main ctxt (stage 0)6.0, child ctxts:[], rows:1.000000 (group), cost: 431.000019
      main ctxt (stage 0)1.0, child ctxts:[], rows:1.000000 (group), cost: 431.000019
      main ctxt (stage 0)2.0, child ctxts:[], rows:1.000000 (group), cost: 431.000019
  2: CPhysicalMotionGather(master) [ 0 ]
    Cost Ctxts:
      main ctxt (stage 0)0.0, child ctxts:[1], rows:1.000000 (group), cost: 431.000071
      main ctxt (stage 0)4.0, child ctxts:[1], rows:1.000000 (group), cost: 431.000071
  3: CPhysicalMotionBroadcast  [ 0 ]
    Cost Ctxts:
      main ctxt (stage 0)5.0, child ctxts:[1], rows:1.000000 (group), cost: 431.000241
  Grp OptCtxts:
    0 (stage 0): (req CTEs: [], ...) => Best Expr:2
    1 (stage 0): (req CTEs: [], ...) => Best Expr:1
    2 (stage 0): (req CTEs: [], ...) => Best Expr:1
    3 (stage 0): (req CTEs: [], ...) => Best Expr:1
    4 (stage 0): (req CTEs: [], ...) => Best Expr:2
    5 (stage 0): (req CTEs: [], ...) => Best Expr:3
    6 (stage 0): (req CTEs: [], ...) => Best Expr:1
```

Group 0 with group optimization context 3 tells us the best expression is 1.
```
Group 0 (#GExprs: 4):
  ...
  Grp OptCtxts:
    3 (stage 0): (req CTEs: [], ...) => Best Expr:1
```

In Group 0 with expression 1 we see a table scan:
```
Group 0 (#GExprs: 4):
  ...
  1: CPhysicalTableScan "t" ("t") [ ]
    Cost Ctxts:
      main ctxt (stage 0)3.0, child ctxts:[], rows:1.000000 (group), cost: 431.000019
      main ctxt (stage 0)6.0, child ctxts:[], rows:1.000000 (group), cost: 431.000019
      main ctxt (stage 0)1.0, child ctxts:[], rows:1.000000 (group), cost: 431.000019
      main ctxt (stage 0)2.0, child ctxts:[], rows:1.000000 (group), cost: 431.000019
```