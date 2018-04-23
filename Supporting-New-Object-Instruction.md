This page details how New Object Instruction inside a region is handled.

* Case of Simple Regions:
    * Case one sided-if with "new" in it:
Skip summarization of this branch, yet have a region for this if-statement, that basically summarizes the case where the if-condition is unsatisfied and thus the state before the if-statement is maintained. The region still has the pathLabel where the "new" instruction lies, and this is later to be used with SPF cases to push SPF onto exploring that part.
    * Case two sided-if with "new" in both of them: 
Also in this case is treated as the summarization of the pathLabel of each branch. The reason that it is no ignored all together is to allow it to be embedded inside an outer region. If we'd create no region for it, we won't be able to create an outer region that contains it.
    * Case two sided-if with "new" in one of them:
Same as above, we skip the summarization of this if-branch while keeping the summary for the other side. A region is still created, and summary for the branch where the "new" instruction is, is just the pathLabel. This label should be used by SPFCases.

    * Case if the "new" is in the if-condition:

* Case of Complex Regions: