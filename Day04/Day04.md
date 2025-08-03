敌人的逻辑
即使是不同的敌人，但是也会有一些相同之处。因此此时应该使用类继承。首先创建一个敌人类，里面指定敌人共有属性，例如血量，移动速度，刚体和碰撞体等。之后编写敌人的移动逻辑，死亡逻辑等。
![[Pasted image 20241205170103.png]]

在继承时，只需要额外添加不同的动画播放即可
![[Pasted image 20241205170159.png]]

关于踩死敌人的逻辑，就是在物理检测类中判断脚底是否和敌人接触，若接触，则敌人死。
注意一个新操作，动画事件。在动画播放到第x帧时会执行一个函数，这个函数可以在任何地方被定义。注意死亡动画要取消循环播放，点击动画文件，把inspector中的loop取消掉。
![[Pasted image 20241205170727.png]]
来到制作动画的地方，选中一个动画，先点击想添加事件的时间数字，然后点左边的竖条。选择一个函数绑定即可。
![[Pasted image 20241205170518.png]]
![[Pasted image 20241205170628.png]]

由于人在上面可以踩死怪，而在左右就会被怪打死。所以为怪设置一个胶囊触发器。在怪碰到人时，判断人的脚下是不是怪，是的话，怪就自杀。怪死亡时，播放动画，同时设置怪速度为0，不然怪会一边死一边走路。踩死怪时，人要跳一下。

怪巡逻，就是为怪的左右两侧设两个空物体。让他们两个变成触发器，并且只和怪触发，如果怪触发了，就调用怪的调头函数。调头包括翻转图片和速度。同时怪身上的碰撞体必须要设置成可以和那两个空物体触发碰撞
![[Pasted image 20241205171739.png]]

调整摄像机按照我们在scene窗口的视角拍照，点击摄像机，点击上方菜单里的gameObject--> ailgn with view

在Awake里调用Application.targetFrameRate=60；函数可以让unity尽量以每秒60帧的方式更新。

在实现物体移动时，使用transform.Translate(dx，dy，dz，space)可以通过传入每次运动的位置增量来进行运动，其中第四个参数指的是此次运动是相对世界坐标系还是相对于自己坐标系(Space.World和Space.Self)，这样就不用直接修改position，以及new Vector3了。

关于自己的坐标系并不是指和父物体的相对坐标，而是对应unity当中的global和local

transform.LookAt(一个position) 这个方法会让物体转向，让它的z轴指向position所在的方向。

当相机跟随一个物体时，只会在game窗口跟随，但是不会在scene窗口跟随。为了解决这个问题。我们先选中关注的物体，然后点击顶部菜单Edit-->Lock view to selected，这样就会在scene中跟随，但不会在game中跟随，它跟摄像机跟随是完全相反的

在旋转一个物体时，不要在代码里调用transform.rotation，这个是一个四元组，很复杂，要想得到和transform里面的相同的东西，应该修改transform.eulerAngles = new Vector3(x，y，z)这样来改。或者transform.localEulerAngles = new Vector3(x，y，z)，这样的话改的是相对于父物体的旋转。
**调节任意物体Inspector界面的rotation的x坐标和z坐标都是绕自身（也就是物体坐标系）旋转，当调整y坐标时是绕父物体的物体坐标系（与之相对的是世界坐标系）的y轴旋转。**
**修改localEulerAngles等价于修改Inspector界面上的Rotation。**

旋转也有简化版（就像transform.Translate(dx,dy,dz,space)一样），就是transform.Rotate(dx，dy，dz，space)。

实现物体A绕物体B公转。为物体A创建一个空父物体，把空父物体放到和物体B轴点相同的位置，让父物体自转带动物体A转，视觉上就实现了A绕B公转的效果。

在unity面板中取消勾选一个脚本时，生命周期函数中的start不会被调用，但awake仍然会被调用

Object.instantiate(A，B)通过调用object类的静态方法，可以在hierarchy窗口中，在runtime时刻创造出新的gameobject，这个gameobject的类型是A，被创造在B下面，即B是创造出来的gameobject的父节点。b若为null，表示在根创造，该函数返回值类型为A，得到返回值后，应该对创造出来的物体做一些初始化工作。

设置天空盒。 windows-->rendering-->Lighting-->Environment 修改天空盒的材质

