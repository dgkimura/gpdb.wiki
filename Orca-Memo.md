### Setup

Apply following GUCs in psql session:
```
SET client_min_messages=log;  -- output to console
SET optimizer_print_memo_after_optimization=on;
SET optimizer_print_optimization_context=on;
```

### Reading
Let's start with simplest case
```sql
EXPLAIN SELECT 1;
```

Find `ROOT` label:
```
LOG:  "MEMO after optimization (stage 0):
ROOT 
Group 4 (#GExprs: 2):
  0: CLogicalProject [ 0 3 ]
  1: CPhysicalComputeScalar [ 0 3 ]
    Cost Ctxts:
      main ctxt (stage 0)0.0, child ctxts:[1], rows:1.000000 (group), cost: 0.000005
      main ctxt (stage 0)0.1, child ctxts:[0], rows:1.000000 (group), cost: 0.000005
  Grp OptCtxts:
    0 (stage 0): (req CTEs: [], ...) => Best Expr:1
```
Memo begins at `stage 0` and picked `Expr:1` (`CPhysicalComputeScalar [ 0 3 ]`).  Read `[ 0 3 ]`

```
Group 3 ():
  0: CScalarProjectList [ 2 ]

Group 2 ():
  0: CScalarProjectElement "?column?" (1) [ 1 ]

Group 1 ():
  0: CScalarConst (1) [ ]


Group 0 (#GExprs: 2):
  0: CLogicalConstTableGet Columns: ["" (0)] Values: [(1)] [ ]
  1: CPhysicalConstTableGet Columns: ["" (0)] Values: [(1)] [ ]
    Cost Ctxts:
      main ctxt (stage 0)0.0, child ctxts:[], rows:1.000000 (group), cost: 0.000001
      main ctxt (stage 0)1.0, child ctxts:[], rows:1.000000 (group), cost: 0.000001
  Grp OptCtxts:
    0 (stage 0): (req CTEs: [], ...) => Best Expr:1
    1 (stage 0): (req CTEs: [], ...) => Best Expr:1

                QUERY PLAN                
------------------------------------------
 Result  (cost=0.00..0.00 rows=1 width=1)
 Optimizer: Pivotal Optimizer (GPORCA)
(2 rows)
```