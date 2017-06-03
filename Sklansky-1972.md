> Sklansky J., "Measuring Concavity on a Rectangular Mosaic", IEEE Transactions on Computing, 21, p1355, 1972.
>
> Toussaint G.T., Avis D., "On convex hull algorithm for polygons and its application to triangulation problems", Pattern Recognition, vol.15, #1, p.23, 1982.

​	该方法是第一个线性时间的简单多边形凸包的算法。它使用了一个非常简单的算法过程来构造凸包。假设简单多边形的点顺序以逆时针方向给出，具体流程如下所示：

1. 每次处理a,b,c共三个点，初始化时凸包队列中即为简单多边形的起始三个点。
2. 若(a,b,c)构成一个left turn，即(bc) ⃗在(ab) ⃗的左侧。那么则将c也加入暂存的凸包队列中，并对(b,c,c.next)作为下一次计算的对象。
3. 若(a,b,c)构成一个right turn，那么将点b从凸包队列中删除，并将(a.pre,a,c)作为下一次计算的对象。

  ​但很不幸，这个看起来非常简洁的算法是错误的。因为当删除掉的点破坏了原来的简单多边形互相不交叉的条件后，仅仅一个left-turn测试并不能保证当前三个点中中间的那个处在当前线段链的凸出的位置上。结合下图所示的反例可以看的更清楚：

![图1-1](Sklansky1-1.jpg)

​	可以看到，在对于(2,3,4)删除3后，在处理(1,2,4),(2,4,5)和(4,5,6)时都是left-turn，所以并没有删除点。最后得到的凸包为(1,2,4,5,6,7)显然是错误的。

​	虽然这个算法是错误的，但是因为该算法的过程简单高效，具有很强的参考价值，后续有很多方法都使用了left-turn测试这一判定方法。并且这个Sklansky算法被证明对于外部可见的简单多边形，是正确的。