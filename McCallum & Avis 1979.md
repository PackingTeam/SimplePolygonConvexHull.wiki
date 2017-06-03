> McCallum D., Avis D., "A linear Algorithm for Finding the Convex Hull of a Simple Polygon", Information Processing Letters, v.9 #5, p.201, 1979.

​	第一个正确的算法由McCallum和Avis于1979年提出。算法以坐标最大和最小的点（横坐标和纵坐标均可，这里不妨取纵坐标，记最上面的点为A，最下面的点为B为分界，分别构造凸包的两半部分。以右半部分为例，算法以Sklansky 1972算法为基础，从  往  按逆时针方向依次处理各顶点。

​	与Sklansky 1972算法的不同之处在于，算法还维护一个栈T，包含构成当前凸包（当前凸包即当前处理完的顶点加上A 所生成的凸包右半部分的额外顶点。以下图例，算法从2开始，处理完4后当前凸包的右半部分为2-4-7，而2,4已被算法加入构成最终凸包的点集，因此T包含唯一的点7。有了 T的信息，这个算法就能排除掉Sklansky 1972算法里错误加进去的顶点，从而得到正确的结果。

![Sklansky1-1](Sklansky1-1.jpg)