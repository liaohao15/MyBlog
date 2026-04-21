## 添加攻击动作

首先我们在unity引擎中的Animator(动画制作者)新定义一个层级叫做attack，专门用来做与攻击相关的动画

### 普攻1：

实现条件（1）将攻击信号attack设置为真

他的定义与跳跃的实现基本类似，在PlayerInput脚本中读取攻击键，同时利用attacknew与attacklast两个辅助函数<mark>[1]</mark>来帮忙限制attack的次数，只有当attacknew与attacklast不同时并且攻击键被按下，才将attack设置为真。

实现条件（2）攻击动画次数清理

我们ActorController脚本检测到attack变为true之后播放攻击动画<mark>[2]</mark>

实现条件(3)攻击层的占比设置

通过FSMOnEnter（进入信号发送器）开始播放动画时，会向父类发送信号，父类接收信号后就会调用相应的方法<mark>[3]</mark>



#### 完善普攻1:

我们现有的代码已经基本上能够完成普攻1了，但是还会有一些bug（比如：会跳起来攻击，翻滚没有结束突然之间站起来攻击）

为了修改我们这些问题，我们采用的方法是添加判断条件（这次的条件都是交在ActorController里·）

新增条件（1）检测Animator是不是在第一层（Base layer）这里有个<mark>新方法</mark>

![Animator层级检测方法](C:\Users\Lenovo\Desktop\Animator层级检测方法.png)

1. 用`anim.GetLayerIndex(layerName)`获取指定动画层的索引；
2. 用`anim.GetCurrentAnimatorStateInfo(layerIndex)`拿到该层当前的动画状态信息；
3. 用`IsName(stateName)`判断这个状态是否是目标状态；
4. 返回判断结果（true/false）。

新增条件（2）是否在地面

直接加     isground

新增条件（3）canAttack信号bool类型

当进入跳跃 或翻滚时，将其赋值为false

当落地后，将其赋值为true



### 普攻2

步骤一：添加普攻1的步骤相同，要注意的是由普攻1进入到普攻2的这个状态，优先考虑的是由普攻1转为普攻2，而不是待机状态

步骤二：这个攻击连续性问题，注意状态转换的优先级以及转换条件

### 普攻3

依照之前的，添加攻击三段

#### 添加完三段攻击后出现了攻击累计的问题(添加时间2026.3.9)

这里我们学习到的问题是：在攻击动画播放到指定时间点时，定义一个名为 cleanTrigger的动画事件；给承载这个动画的角色挂载 TriggerController脚本，脚本里的 `cleanTrigger` 方法会调用 ResetTrigger，把 "attack" 这个攻击触发信号清零；这样必须重新输入攻击指令，才能触发下一段攻击动画，避免动画不受控播放。

```csharp
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class TriggerController : MonoBehaviour
{
    private Animator anim;

    private void Awake()
    {
        anim = GetComponent<Animator>();
    }
    public void cleanTrigger(string triggername)
    {
        anim.ResetTrigger(triggername);
    }
}

```



#### 控制RootMotion

攻击 2、攻击 3 等动画中，本身已内置了位移量。如果直接勾选 Animator 的 `Apply Root Motion` 选项，会导致角色移动速度叠加过快，破坏手感与平衡性。

解决方案：我们新建一个脚本RootMotionControl挂载到角色上，在OnAnimatorMove通过 anim.deltaPosition获取当前动画帧产生的根运动位移。以 object类型包装位移数据，通过 SendMessageUpwards("OnUpdateRM", ...) 向上发送给父级对象，在 ActorController脚本中，接收并拆解 object 类型参数，还原成 Vector3位移。仅在指定攻击状态（attack1hB、attack1hC）下，将位移数据附加到 Rigidbody上，实现精准可控的根运动效果。

## 全局的摩擦力设置

因为我们之前没有使用过，所以一直都是默认值，这也造成了一个bug:角色撞上有碰撞体且层级为ground的物体会卡在空中

因此我们要设置两个摩擦系数一个为0，一个为1，角色在地面上时摩擦系数为1，不在地面上是为0



[^1]: 将attacknew赋值为攻击键是否被按压，进行一次对attack赋值的判定后,将此时的attavknew赋值给attacklast

[^2]: 凭借FSMclearSignals（动画进入信号清除器），进入以及退出动画都清理相关信号，避免重复播放

[^3]: 接受信号后，调用的方法分为两个，一个是将attack层占比调为1，进行攻击，锁住用户输入；在一个是将占比调为0，退出攻击，恢复用户输入
