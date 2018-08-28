1.大作业给的代码似乎有问题？

答：已经修改源代码，并更新了readme。最新版本为v1.4 。

更新历史：
* v1.1:修复了程序无法处理非8X8网络的问题。
* v1.2：
* v1.3：
* v1.3.1：
* v1.4：修改了readme，添加了引用约束，“本程序只能处理所有输入与输出管道都连通的芯片，即i1与i2,o1,o2,o3都是可连通的情况”。修改了

2.芯片的宽度对于电阻是如何影响的？

答：芯片管道的界面是矩形的。初始时，芯片的管道截面是200*200的正方形，当管道的宽度改变时，管道截面的高不变。所以芯片的横截面可以用 200L 的形式表示（L为管道的宽度）。在物理学中，电阻的大小与电阻的长度成正比，与电阻的横截面成反比。在本次的程序中，也可以如此操作。

3.芯片的宽度变化后，与其交叉的管道长度是否会变化？

答：在本次大作业中，可以认为所有的管道长度是一直不变的。

4.大作业题目中芯片的管道长度为1600，是否包含交点？

答：为了防止误解，我们在下图中标记了图片的管道长度，1600为不包含交点的长度。

[Question4.png](images/1.png)

5.大作业题目中芯片管道的宽度改变后，在图像中是什么样子？

答： 管道宽度改变时，修改非节点区域的管道宽度。相邻管道（同一行或同一列）边界的最小值应大于200。互相垂直的管道同时变宽会相交，不考虑两者之间的影响。如下举例。

原始的结构： [Question5-1.png](https://github.com/darknessnone/2018-summerwork/blob/master/image/5-1.png)

一个管道变宽后的结果： [Question5-2.png](https://github.com/darknessnone/2018-summerwork/blob/master/image/5-2.png)

同一列管道之间间距的约束： [Question5-3.png](https://github.com/darknessnone/2018-summerwork/blob/master/image/5-3.png)

互相垂直管道同时变宽的结果： [Question5-4.png](https://github.com/darknessnone/2018-summerwork/blob/master/image/5-4.png)



助教邮箱：674725808@qq.com，jwq18@mails.tinghua.edu.cn

助教位置：助教一般坐在9-222最后一排靠近门的位置。