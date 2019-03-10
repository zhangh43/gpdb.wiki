Why When How What


What to dispatch
GPDB dispatcher对象：

1. Query with plan

主要相关函数：CdbDispatchPlan， cdbdisp_dispatchX， AssignGangs， cdbdisp_buildPlanQueryParms， buildGpQueryString， cdbdisp_makeDispatchResults， cdbdisp_makeDispatchParams， cdbdisp_dispatchToGang， cdbdisp_waitDispatchFinish

2. Utility statement
3. Set Command
4. Command(sql字符串)


When to dispatch
1. Query with plan对象
 Query with plan对象什么时候触发dispatch由planner决定。
Plan 和Initplan
在Plan结构体中，字段DispatchMethod dispatch; 用来表明是否需要dispatch到segment节点。
看一下DispatchMethod的定义
typedef enum DispatchMethod
{
	DISPATCH_UNDETERMINED = 0,	/* Used prior to determination. */
	DISPATCH_SEQUENTIAL,		/* Dispatch on entry postgres process only. */
	DISPATCH_PARALLEL		/* Dispatch on query executor and entry processes. */

} DispatchMethod;
DISPATCH_UNDETERMINED是plan的DispatchMethod初始值，DISPATCH_SEQUENTIAL目前出orca优化器外没有显示赋值，可以将DISPATCH_UNDETERMINED和DISPATCH_SEQUENTIAL统一认为单节点运行。
优化器会根据以下条件，将DispatchMethod设置为DISPATCH_PARALLEL。
cdbparallelize():负责为CreateTableAsStmt(并没有motion节点)语句设置DISPATCH_PARALLEL。
adjustPlanFlow()和make_motion()函数，负责为添加了motion的plan设置DISPATCH_PARALLEL
create_plan_recurse()函数，负责为plan path的locus type为CdbLocusType_SegmentGeneral，CdbLocusType_Replicated，CdbLocusType_Hashed，CdbLocusType_HashedOJ或者CdbLocusType_Strewn的plan设置DISPATCH_PARALLEL。以上几类locus type都要求query必须在segment上执行，因此DispatchMethodDISPATCH_PARALLEL


Go through code.
plan->nMotionNodes is set in apply_motion() which is called in cdbparallelize().核心是context->initPlanParallel
```
	if (context->dispatchParallel || context->initPlanParallel)
	{
		/*
		 * Implement the parallelizing directions in the Flow nodes attached
		 * to the root plan node of each root slice of the plan.
		 */
		Assert(root->parse == query);
		plan = apply_motion(root, plan, query);

		/*
		 * Mark the root plan to DISPATCH_PARALLEL if prescan() says
		 * it is parallel. Init plan has it's own flag to indicate
		 * whether it's a parallel plan.
		 */
		if (context->dispatchParallel)
			plan->dispatch = DISPATCH_PARALLEL;
	}
```
