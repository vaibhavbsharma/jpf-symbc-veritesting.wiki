I've been trying to figure out if and how we can find the correct meet point of a multi-path region even if the region contains a thrown exception. The meet point will always be the immediate post-dominator of the branching node in the control-flow graph. At the source-level, the meet point corresponds to the first line of source code that appears after the closing curly brace of the branch where the region starts. This post addresses meet point computation of exceptional regions at the Java bytecode level.

Consider the following source code:

```java
public int simpleRegionThrowsException(int i) {
  int ret = -1;
  TempClass tempClass = new TempClass();
  if (i < 0) throw new NullPointerException("negative");
  else ret = ret + tempClass.getTempInt();
  ret += 1;
  return ret;
}
```

The control-flow graph of ```simpleRegionThrowsException(I)I``` is as below where each basic block contains WALA IR statements.
![simpleRegionThrowsException-then](https://github.com/vaibhavbsharma/jpf-symbc-veritesting/wiki/figures/simpleRegionThrowsException-then.jpg)

The meet point of this region is at the statement ```ret += 1```. A simple strategy for making the basic block containing ```ret+=1``` be the immediate post-dominator of the branching node is to replace the ```throw``` instruction with a noop. On doing this, we get the following control-flow graph. 

![simpleRegionThrowsException-then-replaceThrow](https://github.com/vaibhavbsharma/jpf-symbc-veritesting/wiki/figures/simpleRegionThrowsException-then-replaceThrow.jpg)

As we can see, BB7, which corresponds to the `else` side of the ```if (i < 0)``` is made the immediate post-dominator of BB3 (the last statement of which is ```if (i < 0)```. This is incorrect because the WALA IR statements in BB7 appear on the else side of BB3, not after both branches of BB3 have met. This happens because, while we correctly replaced the ```throw``` in BB6 with a noop, the Java compiler never placed a `goto` statement after this ```throw```. This causes the outgoing edge of BB6 to go to the basic block corresponding to the Java bytecode that appears after the noop-ed ```throw```. This code happens to be whatever is on the `else` side of ```if (i < 0)``` and it happens to be in BB7. 

Lets say we change the source code to throw the NullPointerException on the else side and get the following control-flow graph:
![simpleRegionThrowsException-then](https://github.com/vaibhavbsharma/jpf-symbc-veritesting/wiki/figures/simpleRegionThrowsException-else.jpg)

This control-flow graph shows that throwing the exception on the `else` side causes the `then` side to end with a ```goto (from index = 14 to index = 20)```. This ```goto``` statement is useful because if we now replace the ```throw``` with a noop, we will get the following control-flow graph.

![simpleRegionThrowsException-else-replaceThrow](https://github.com/vaibhavbsharma/jpf-symbc-veritesting/wiki/figures/simpleRegionThrowsException-else-replaceThrow.jpg)

As we can see, the meet point in BB9 corresponds to the source code and is the immediate post-dominator of BB3.

Conclusion: Replacing `throw` instructions with noops in a multi-path region will let us find the correct meet point of the region only if the `throw` occurs on the `else` side of the branch. This is because if a `throw` occurs on the `then` side of a branch, the unexceptional code on the `else` side will not have a `goto` to jump to the meet point of the region. 

