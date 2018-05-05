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

The control-flow graph of ```simpleRegionThrowsException(I)I``` is as below:
![a](https://github.com/vaibhavbsharma/jpf-symbc-veritesting/wiki/figures/simpleRegionThrowsException-then.pdf)