# 添加人物输入（PlayerInput）

<mark>搭载在人物身上</mark>

## (1)将键盘的按键转换为数字Singal

```csharp
using System.Collections;
using System.Collections.Generic;
using System.Net.NetworkInformation;
using UnityEngine;

public class Player : MonoBehaviour
{
    public KeyCode KeyUp = KeyCode.W;
    public KeyCode KeyDown = KeyCode.S;
    public KeyCode KeyLeft = KeyCode.A;
    public KeyCode KeyRight = KeyCode.D;

}
```

## (2)使用Mathf.SmoothDamp()方法，让玩家输入与动画更好的搭配，同时采用bool类型得InputEnable来控制输入功能

```csharp
using System.Collections;
using System.Collections.Generic;
using System.Net.NetworkInformation;
using UnityEngine;

public class Player : MonoBehaviour
{
    ...
    public float Dup;
    public float Dturn;
    public bool InputEnable = turn;

    public TargetDup;
    public TargetDturn;

    public float VelocityDup;
    public float VelocityDturn;
    void Updata()
    {
         TargetDup = (Input.GetKey(KeyUp)?1.0f:0) - (Input.GetKey(KeyDown)?1.0f:0);
         TargetDturn = (Input.GetKey(KeyLeft)?1.0f:0) - (Input.GetKey(KeyRight)?1.0f:0);

         if(InputEnable == flase)
        {
            TargetDup = 0;
            TargetDturn = 0;
        }

        Dup = Mathf.SmoothDamp(Dup,TargetDup,VelocityDup,0.1f);
        Dturn = Mathf.SmoothDamp(Dturn,TargetDturn,VelocityDturn,0.1f);

    }

}
```

## (11.19)修改:添加变量 "  dL " (模长)、"dV"(方向向量)

```csharp
//申明之后


void Updata()
{
    ...//新增
    dL = Mathf.sqrt( (Dup * Dup) + (Dturn * Dturn)  );
    dV = Dup * transform.forward + Dturn * transform.right;
}
```

## （11.21）修改

完成物体刚体移动时，使用到的model.transfrom与源代码的transform.forward  和transform.right相矛盾,

```csharp
 dV = Dup* Vector3.forward + Dturn * Vector3.right;
```

这时，我们修改为Vector3



## （202511.23）修改 使角色的移动范围由原来的正方形改为圆形

### 好处：这样能很好的解决角色在斜方先是坐标轴的1.4倍多点的问题

### 使用到的方法：

<img src="file:///C:/Users/Lenovo/Pictures/Typedown/bc2bc529-bdc4-4c38-9393-152aeb34a230.png" title="" alt="bc2bc529-bdc4-4c38-9393-152aeb34a230" style="zoom:25%;">

```csharp
public class PlayerInput : MonoBehaviour
{
    ...//原来的
    //Dup = Mathf.SmoothDamp(Dup,TargetDup,VelocityDup,0.1f);
    //Dturn = Mathf.SmoothDamp(Dturn,TargetDturn,VelocityDturn,0.1f);
    //dL = Mathf.sqrt( (Dup * Dup) + (Dturn * Dturn)  );
    //dV = Dup * transform.forward + Dturn * transform.right;
    //修改为
     Vector2 TempVc = SqureToCircle(new Vector2(Dturn, Dup));
     float Dturn2 = TempVc.x;    
     float Dup2 = TempVc.y;
     dL = Mathf.Sqrt((Dup2 * Dup2) + (Dturn2 * Dturn2));//角色要走的模长
     dV = Dup2 * Vector3.forward + Dturn2 * Vector3.right;//角色要走的方向

    public Vector2 SqureToCircle(Vector2 input)//这个方法就是用来将平面的二维坐标转化为圆面的二维坐标
    { 
        Vector2 output = Vector2.zero;
        output.x = input.x * Mathf.Sqrt(1 - input.y * input.y / 2);
        output.y = input.y * Mathf.Sqrt(1 - input.x * input.x / 2);
        return output;
    }
}

```

我们新增了一个方法将方块行的二维坐标转化为圆形二维坐标，我们将我们角色要走的x轴和z轴坐标传个这个方法，进行修改，在用Dturn2，Dup2代替原来直接使用坐标



## (2025.11.23 ) 添加: 一次性跳跃信号

```csharp
 public class PlayerInput : MonoBehaviour
{...
    public bool jump;
    private  bool Lastjump;

     void Update()
     {...
         bool newJump = Input.GetKey(KeyB);
         if (newJump != Lastjump && newJump == true)
         {
             jump = true;
             print("Jump is Pressing");
         }
         else
         { 
             jump = false;
         }
         Lastjump = newJump;
    }  
}
```

这里jump是用来控制trigger参数（后面使用动画）的信号，其中使用Lastjump与newJump比较，来实现只有按下”KeyB“键的时候，jump才是true











# 将代码和人物动画连接起来（AcorController）

<mark>搭载在人物身上</mark>

## （1）添加人物动画

这里我们采用Blend tree；并将转换参数改为forward

## （2）添加脚本AcorController

```csharp
using System.Collections;
using System.Collections.Generic;
using UnityEngine;


public class ActorController : MonoBehaviour
{
    public GameObject model;
    public PlayerInput pi;

    [SerializeField]//调用Animator组件，但是不希望他能修改，但右希望能检查
    private Animator anim;

    void Awake()
    {
        anim = model.Getcomponent<Animator>();
        pi = GetComponent<PlayerInput>();
    }

    void Update()
    {
        anim.SetFloat("forward",pi.Dup);
    }

}
```

### (11.19) 修改

#### 修改方向键只有w有用

```csharp
//在代码中
 void Update()
    {
        //  源： anim.SetFloat("forward",pi.Dup);
        anim.SetFloat("forward", pi.dL);//在PlayerInput中，dL = Mathf.Sqrt((Dup * Dup) + (Dturn * Dturn));
        //通过向量的模长的方法，将横坐标和竖坐标转换成模长,平方和在求平方
    }

```

#### 修改角色方向不变

```
void Update()
{
    //新增
    model.transform.forward = pi.dV;   //在PlayerInput中, dV = Dup* transform.forward + Dturn * transform.right;
    //将角色面朝的方向，设为横坐标和竖坐标向量和

```





### (11.20)修改

这次修改是为解决玩家不输入时，角色朝向问题

```csharp
 void Update()
 {
     anim.SetFloat("forward", pi.dL);//通过向量的模长的方法，将横坐标和竖坐标转换成模长
     if (pi.dL > 0.1f)
     {
         model.transform.forward = pi.dV;//将角色面朝的方向，设为横坐标和竖坐标向量和
     }


 }
```

#### 代码修改的地方：

##### 目的： 添加if判断语句后，再执行转向

##### 原理：添加这个判断，是为了，避免当玩家没有输入时，他的TargetDug和TargetDturn的变为零，导致角色的面朝方向变为（0,0）

### (11.21)修改

添加物理引擎

```csharp
public Rigidboody rigid;

void Awake()
{...
    //添加
    rigid = GetComponent<Rigidbody>();
}
//新增
private void FixedUpdate()
{
    rigid.positon  += new Vector3(0,0,0.1f)*Time.fixedDelataTime;
}



```

#### rigid.position

让刚体移动，而不是直接改transform.position，这样能够让unity自动处理碰撞，撞墙会停，不会穿过其它物体

使用FixedUpdate使用的物理帧（原则上是50次/s），能够固定时间间隔执行，搭配Time.fixedDelaTime（固定时间步长），这样就能让角色的移动速度不受帧率影响，始终恒定

### （11.22）修改

#### (修改一)角色移动的方式

以前我们的角色移动是直接改相应的位置，可能造成穿墙等Bug

于是我们使用Velocity（速度）速度驱动移动,通过改变角色在坐标轴的速度,进而改变运动方式

```csharp
 private void FixedUpdate()
 {

     rigid.velocity = new Vector3(movingVt.x, rigid.velocity.y, movingVt.z);

 }
```

##### 好处：这样物理系统会自动处理碰撞，角色也能正常下落

#### （新增一）角色跑步

```csharp
 void Update()
 {
     ...
     movingVt = pi.dL * model.transform.forward * movingSpeed * ((pi.run)?RunMultiplier:1.0f);//角色最终要移动的向量


 }
```

##### 在movingVt新增((pi.run)?RunMultiplier:1.0f)

用来修改角色在场景里的移动速度，我们称为移动倍率



```
void Update()
 {
    anim.SetFloat("forward", pi.dL *((pi.run) ? 2.0f: 1.0f));
     ...
 }
```

##### 在anim.SetFloat里新增((pi.run) ? 2.0f: 1.0f))

用来进行角色动画切换

#### （修改二）修改人物转向和动作切换的缓冲区

```
 void Update()
 {
     RunTurn = ((pi.run) ? 2.0f : 1.0f);
     anim.SetFloat("forward", pi.dL * Mathf.Lerp(anim.GetFloat("forward"),RunTurn,0.3f));//Mathf.Lerp(线性插值)让动画参数"forward"在走路和跑步之间平滑过渡的，实际上是由1增加到2


     if (pi.dL > 0.1f) 
     {
         CharacterTurn = Vector3.Slerp(model.transform.forward, pi.dV, 0.3f);//Vector3.Slerp（ 球面插值）是用来做人物转向缓冲的
       model.transform.forward = CharacterTurn;
     }
   ...
 }
```

##### 人物转向使用Vector3.Slerp()（球面插值方法）

Vector3.Slerp(x，y，z)

x为当前人物面朝的方向，y为人物要转向的方向，z可以理解为每次增加值

##### 动画转变使用的是Mathf.Lerp()（线性插值方法）

Mathf.Lerp(x,y,z)

x为当前动画控制参数的，y为目标参数值，z为每次的修改量

### (2025.11.23)

#### 添加一:OnJumpEnter和OnJumpExit两个方法

都是用来显示jump动画的状态的

```csharp
...
    public void OnJumpEnter()
    {
        print("Jumping");
    }

    public void OnJumpExit()
    {
        print("Jump down");
    }
```

#### 添加二：bool类型变量PlanLock（锁住平面坐标）

##### 目标：是想解决人物在跳跃时还能改变方向的bug

这里还要做一个修改将这个脚本里的movingVt全部改为planVc（平面坐标）

##### 思路：借助OnJumpEnter和OnJumpExit两个方法，当OnJumpEnter调用时，角色进入跳跃动画，锁住planVc（平面坐标），玩家不能输入方向键位；当OnJumpExit调用时，角色结束跳跃动画，打开平面坐标

问题：角色怎么在平面坐标锁住的情况下移动的？



### (2025.11.24)修改：

#### （新增一）：完成跳跃动作在垂直方向上的位移

```csharp
public class ActorController : MonoBehaviour
{
    ...
     public Vector3 JumpImpulse;//向上跳跃的冲量
     public float JunmpHight = 10.0f;//向上跳跃的高度        

     private void FixedUpdate()
     {
     //修改
         rigid.velocity = new Vector3(planVc.x, rigid.velocity.y, planVc.z) + JumpImpulse;
         JumpImpulse = Vector3.zero;
     }
    public void OnJumpEnter()

    {
        ...
        //新增
        JumpImpulse = new Vector3 (0,JunmpHight,0);
    }
}
```

这里我们新增了两个变量，一个是坐标向量的JumpImpulse,把它加到我们刚体移动的向量上，只改变其y坐标的值，使用后，立马置为零，不影响后续移动；另外一个则是float类型得变量JumpHight，它就是刚体运动要改变的具体值。



## (3)添加信号接收区

### （2025.11.30）接收来自GoundSensor脚本传来的信号

```csharp
public class ActorController : MonoBehaviour
{
         public void Ingroud()
     {
         print("is groud");
         anim.SetBool("isgroud", true)        ;
     }

     public void NotIngroud()
     {
         print("not is groud");
         anim.SetBool("isgroud", false);
     }
}
```

## （4）添加下落状态

### （2025.23.7）

#### 添加:下落状态

1.简单：在变量区添加bool变量，应为在空中的时候，而且跳跃之后有一段时间rigid.velocity.y是小于0的

利用这两个条件，我们给Animator传动画fall的参数isfall

```csharp

        if (!isGround && rigid.velocity.y < 0)
        {
            isFall = true;
            if (isFall)
            {
                anim.SetTrigger("isfall");
            }
        }
 }
```

2.添加变量isGround，当方法Inground()触发时，将其设置为真；NotInground()触发时，将其设置为假。

3.我们还需要在FixedUpdate()里，给人物刚体的Y轴方向传一个速度

```csharp
if (isFall && rigid.velocity.y > -fallSpeed)
{
    rigid.velocity += Vector3.down * fallSpeed * Time.fixedDeltaTime;
}
```

## (5)添加翻滚动作

### 2025.12.7

1.添加下落翻滚

在Update方法里面，添加if判定条件

```csharp
if (rigid.velocity.magnitude > 9.0f && isGround)
```

角色的三维速度大于9.0f，且角色处于地面上

我们就让Animator传roll参数，实现翻滚





# FSMCLearSignals（触发器清理脚本）

- <mark>搭载在动画编辑器（Animator）的ground混合树里</mark>

## （2025.11.23）

### 添加：添加动画进入（Enter）动画出来（Exit）信号清除数组

```csharp
public class FSMCLearSignals : StateMachineBehaviour
{
    //          =======================       定义两组数组      ==============================
    public string[] clearEnterSignals; 
    public string[] clearExitSignals;


    //          =======================       进入状态执行一次       ==============================
    // OnStateEnter is called when a transition starts and the state machine starts to evaluate this state
    override public void OnStateEnter(Animator animator, AnimatorStateInfo stateInfo, int layerIndex)
    {
        foreach (var signal in clearEnterSignals)
        {
            animator.ResetTrigger("jump");
        }
    }

    //          =======================       在状态里执行60次/s       ==============================
    // OnStateUpdate is called on each Update frame between OnStateEnter and OnStateExit callbacks
    //override public void OnStateUpdate(Animator animator, AnimatorStateInfo stateInfo, int layerIndex)
    //{
    //    
    //}

    //          =======================       离开状态执行一次       ==============================
    // OnStateExit is called when a transition ends and the state machine finishes evaluating this state
    override public void OnStateExit(Animator animator, AnimatorStateInfo stateInfo, int layerIndex)
    {
        foreach (var signal in clearExitSignals)
        {
            animator.ResetTrigger("jump");
        }
    }
```

在动画的进入和退出之后，会清理触发器因素（对应的信号），在本次添加中主要是为了进行一次性跳跃设置，避免多次跳跃；foreach循环把数组里的每一个信号，逐个拿出来进行清空



# 动画状态显示脚本（2025.11.23）

## 1.FSMOnEnter(进入显示)

<mark>挂载在动画编辑器（Animator）的动画jump上</mark>

```csharp
public class FSMOnEnter : StateMachineBehaviour
{
    public string[] OnEnterMessages;
    // OnStateEnter is called when a transition starts and the state machine starts to evaluate this state
    override public void OnStateEnter(Animator animator, AnimatorStateInfo stateInfo, int layerIndex)
    {
        foreach (var msg in OnEnterMessages)
        {
            animator.gameObject.SendMessageUpwards(msg);
        }
    }
}
```

在动画刚进入时，对外公开msg,并在他的父类里寻找对应的方法（msg）并调用

## 2.FSMOnExit(结束显示)

<mark>挂载在动画编辑器（Animator）的动画jump上</mark>

```csharp
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class FSMOnExit : StateMachineBehaviour
{
    public string[] OnExitMessages; 
    override public void OnStateExit(Animator animator, AnimatorStateInfo stateInfo, int layerIndex)
    {
        foreach (var msg in OnExitMessages)
        {
            animator.gameObject.SendMessageUpwards(msg);
        }
    }
}
```

在动画刚结束时，对外公开msg,并在他的父类里寻找对应的方法（msg）并调用



# GoundSensor（地面碰撞传感器）

## （2025.11.26）：

### 添加一：落地检测

我们使用Overlap方法，所以要获取到四个东西（胶囊体的上下两个端点，胶囊体的半径，检测与谁的碰撞）

#### 胶囊体的上下两个端点

我们定义两个Vector3变量poinT1,poinT2，用他们来存储。

#### 胶囊体的半径

我们则是使用float类型得radius

```csharp
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class GroundSensor : MonoBehaviour
{
    //  *******************      这个脚本我们要实现物体碰撞的检测        **********************
    //  ***************************************************************************************
    //我们要是使用到Overlap的方法，需要知道四个东西，胶囊体的上下两个端点，胶囊体的半径，检测与谁的碰撞

    public CapsuleCollider cpC;//人物碰撞体通常都是CapsuleCollider（胶囊碰撞体）
    //下面定义碰撞体的上下两个圆心
    [SerializeField]
    private Vector3 poinT1;
    [SerializeField]
    private Vector3 poinT2;
    //下面是定义的半径
    private float radius;

    private void Awake()
    {
        radius = cpC.radius;//这个碰撞体半径是我们物体的胶囊半径
    }

    void FixedUpdate()
    {
        poinT1 = transform.position + transform.up * radius;
        poinT2 = transform.position + transform.up * cpC.height - transform.up * radius;
        //LayerMask layerMask1 = LayerMask.GetMask("Ground");
        Collider[] outcolliders = Physics.OverlapCapsule(poinT1, poinT2, radius, LayerMask.GetMask("Ground"));
        if (outcolliders.Length != 0)
        {
            foreach (var col in outcolliders)
            {
                print("" + col.name);
            }
        }

    }

}

```

#### <mark>碰撞传感的实现：</mark>

定义一个数组outcolliders，只要有符合碰撞条件的存入这个数组，那么只要这个数组不为空，就说明发生了碰撞，这里面的元素就是发生碰撞的碰撞体，再打印它的名字就能显示

##### 注意：

###### (1)这个碰撞传感定义在FixedUpdate()里面

###### (2)后面的LayerMask.GetMask("Ground")，一方面能够根据需要指明碰撞的物体，另一方面是为了不检测出自己与自己碰撞

```csharp
Physics.OverlapCapsule(poinT1, poinT2, radius, LayerMask.GetMask("Ground"));
```

## （2025.11.30）

### 修改一：碰撞体的胶囊位置设置错了

我们一开始使用到的

```
poinT1 = transform.position + transform.up * radius;
poinT2 = transform.position + transform.up * cpC.height - transform.up * radius;
```

来定义我们这个胶囊，但是在我们的这个项目中，我们是把所有的代码以及碰撞体都放到了他的子物体里面，导致我们的胶囊体设置出现偏差，就出现了一直报与地面碰撞的Bug。

### 添加一：使用落地检测

```csharp
...
         if (outcolliders.Length != 0)
        {
            SendMessageUpwards("isgroud");
        }
         else
        {
            SendMessageUpwards("notisgroud");
        }

```

如果发生碰撞，则说明在地面上，往父类发送isgroud的信号（调用父类的isgroud方法），如果没有发生碰撞，往父类发送notisgroud的信号



# 实现角色移动的方法、角色跳跃下落翻滚、角色刚体与动画适配

## PlayerInput（玩家输入器）

挂载在人物身上

```csharp
using System.Collections;
using System.Collections.Generic;
using System.Net.NetworkInformation;
using UnityEngine;

public class PlayerInput : MonoBehaviour
{

    //设置玩家的移动键
    //public string KeyUp = "W";
    //public string KeyDown = "S";
    //public string KeyLift = "A";
    //public string KeyRight = "D";
    //这种写法是将按键变量名存为字符串，但是Input.GetKey()的参数，不能识别这类，得用KeyCode类型
    [Header("===   key based    ===")]
    public KeyCode KeyUp = KeyCode.W;
    public KeyCode KeyDown = KeyCode.S;
    public KeyCode KeyLeft = KeyCode.A;
    public KeyCode KeyRight = KeyCode.D;

    public KeyCode KeyA;
    public KeyCode KeyB;
    public KeyCode KeyC;
    public KeyCode KeyD;

    //用正负值来决定上下左右键，其实就是将输入键转化为数值Image

    [Header("===  key signal  ===")]
    public float Dup;//当前前后输入值
    public float Dturn;//当前左右输入值

    public float TargetDup;//目标前后输入值
    public float TargetDturn;//目标左右输入值

    public float VelocityDup;// 调用Mathf.SmoothDamp方法时的速度参数，不赋值
    public float VelocityDturn;

    public bool InputEnable = true;//通过判断InputEnable的值来控制玩家输入

    //Pressing signal
    public bool run;
    //Trigger signal
    public bool jump;//通过对jump的判断来触发触发器
    private  bool Lastjump;//在对jump判断之前，增加Lastjump与newJump的判断来控制跳跃次数

    [Header("=== other  === ")]
    public float dL;//(Direction Magnitude)方向模长
    public Vector3 dV;//(Direction Vector)方向向量

    // Update is called once per frame
    void Update()
    {

        // =============            控制方向向量     ===============
        //把按键转化为目标值
        TargetDup = ((Input.GetKey(KeyUp) ? 1.0f : 0) - (Input.GetKey(KeyDown) ? 1.0f : 0));
        TargetDturn = ((Input.GetKey(KeyRight) ? 1.0f : 0) - (Input.GetKey(KeyLeft) ? 1.0f : 0));

        if (InputEnable == false)//使用InputEnable开关来控制玩家的输入功能
        {
            TargetDturn = 0;
            TargetDup = 0;

        }

        // ==============         使用平滑输入              ================

        //(平滑输入)第一个参数是当前值，第二个数是目标值，第三个数是速度引用（引用参数而不是实数）,第四个数是平滑时间
        Dup = Mathf.SmoothDamp(Dup, TargetDup, ref VelocityDup, 0.1f);
        Dturn = Mathf.SmoothDamp(Dturn, TargetDturn, ref VelocityDturn, 0.1f);//平滑输入是为了，更好的与动作动画搭配


        //===================      将正方形输入化为圆形输入    ================
        Vector2 TempVc = SqureToCircle(new Vector2(Dturn, Dup));
        float Dturn2 = TempVc.x;
        float Dup2 = TempVc.y;

        dL = Mathf.Sqrt((Dup2 * Dup2) + (Dturn2 * Dturn2));//角色的速度大小
        dV = Dup2 * Vector3.forward + Dturn2 * Vector3.right;//角色要走的方向
        run = Input.GetKey(KeyA);

        bool newJump = Input.GetKey(KeyB);//控制只进行一次跳跃
        if (newJump != Lastjump && newJump == true)
        {
            jump = true;
            //print("Jump is Pressing");
        }
        else
        { 
            jump = false;
        }
        Lastjump = newJump;
    }

    //   ============     将方形范围改为圆形范围的方法    ==============
    public Vector2 SqureToCircle(Vector2 input)//这个方法就是用来将平面的二维坐标转化为圆面的二维坐标
    { 
        Vector2 output = Vector2.zero;
        output.x = input.x * Mathf.Sqrt(1 - input.y * input.y / 2);
        output.y = input.y * Mathf.Sqrt(1 - input.x * input.x / 2);
        return output;
    }



}
/*知识点回顾
 * 1.三元运算符（ TargetDup = ((Input.GetKey(KeyUp) ? 1 : 0) - (Input.GetKey(KeyDown) ? 1 : 0))   ）
 * 2.引用参数（Mathf.SmoothDamp）
 * 3.布尔值、条件判断（InputEnable）
 */
```

## ActorController（人物控制器）

挂载在人物身上

```csharp
using System.Collections;
using System.Collections.Generic;
using Unity.VisualScripting;
using UnityEngine;


public class ActorController : MonoBehaviour
{
    public GameObject model;//抓取要控制的模型
    public PlayerInput pi;//调用PlayerInput脚本
    [SerializeField]
    private Animator anim;//获取组件Animator
    [SerializeField]
    private Rigidbody rigid;//获取刚体

    public float movingSpeed = 1.0f; //基础速度
    private float RunMultiplier = 2.0f;//当跑步键按下时，乘以这个速度倍率

    public Vector3 JumpImpulse;//向上跳跃的冲量
    public float JunmpHight = 5.0f;//向上跳跃的高度
    public float RollHight = 1.5f;//向上翻滚的高度
    //public float JabHight = 2.0f;//后跳的高度      不需要这个了，有curbur曲线控制就够了

    private bool isGround = true;//标记是否在地面（由GroundSensor设置）

    private Vector3 CharacterTurn;//为角色转向而设计的变量
    private float RunTurn;//为动画切换而设计的变量

    private Vector3 planVc;//角色移动的最终量

    private bool PlanLock;

    // Start is called before the first frame update
    void Awake()
    { //                         ============     获取当前物体的组件   ===================
        anim = model.GetComponent<Animator>();
        pi = GetComponent<PlayerInput>();
        rigid = GetComponent<Rigidbody>();
    }

    // Update is called once per frame
    void Update()
    { //                             ===========   转向转换缓冲区      ============
        //1.动画转换缓冲
        RunTurn = ((pi.run) ? 2.0f : 1.0f);
        anim.SetFloat("forward", pi.dL * Mathf.Lerp(anim.GetFloat("forward"), RunTurn, 0.3f));//Mathf.Lerp(线性插值)让动画参数"forward"在走路和跑步之间平滑过渡的，实际上是由1增加到2

        //2.人物转向缓冲
        if (pi.dL > 0.1f) //添加这个判断，是为了，避免当玩家没有输入时，他的TargetDug和TargetDturn的变为零，导致角色的面朝方向变为0,0
        {

            CharacterTurn = Vector3.Slerp(model.transform.forward, pi.dV, 0.3f);//Vector3.Slerp（ 球面插值）是用来做人物转向缓冲的
            model.transform.forward = CharacterTurn;
        }

        //                  ==================     移动   ==================
        //1.移动，还使用到FixedUpdate方法
        if (PlanLock == false)
        {
            planVc = pi.dL * model.transform.forward * movingSpeed * ((pi.run) ? RunMultiplier : 1.0f);//角色最终要移动的向量

        }

        //2.跳跃
        if (pi.jump && isGround)
        {
            anim.SetTrigger("jump");
        }
        /*
         * 这里有一个类与对象的成员访问（pi是PlayerInput里的一个实例；jump是PlayerInput里的字段）
         */

        //4.落地翻滚在Ingroud里面
        //4.下落翻滚
        if (rigid.velocity.magnitude > 1.6f && isGround)
        {
            anim.SetTrigger("roll");
        }
    }
    private void FixedUpdate()
    {
        //1.物理移动：把输入的移动向量赋值给刚体速度
        rigid.velocity = new Vector3(planVc.x, rigid.velocity.y, planVc.z) + JumpImpulse ;
        //2.用完冲量后清空，避免持续施加
        JumpImpulse = Vector3.zero;
    }

    //                          ******************************  信息接收区    *************************************
    //                              ==================      跳跃动作状态的显示     ============================
    //由动画状态机触发的跳跃逻辑（FSMOnEnter发消息调用）
    public void OnJumpEnter()
    {
        pi.InputEnable = false;
        PlanLock = true;
        JumpImpulse = new Vector3(0, JunmpHight, 0);
    }

    //                              ==================      翻滚动作状态的显示     ============================
    public void OnRollEnter()
    {
        pi.InputEnable = false;
        PlanLock = true;
        JumpImpulse = new Vector3(0, RollHight, 0);
    }

    //                              ==================      后跳动作状态的显示     ============================
    public void OnJabEnter()
    {
        pi.InputEnable = false;
        PlanLock = true;
        //JumpImpulse = model.transform.forward * (-1) * JabHight;//这里不能使用newVector3(0, 0, -JabHight);因为这样不管你是面朝前还是面朝后。她永远只会往你Z轴的负坐标移动
        ////所以我们使用模型的方向
        ///但是不再Enter里而是在Update里是想让他时时刻刻都在更新这个冲量
    }

    //                           ==================      人物下落检测区    ============================
    //地面检测回调（GroundSensor发消息调用）
    public void Ingroud()
    {
        //print("is groud");
        //isGround = true;
        anim.SetBool("isgroud", true);

        //pi.InputEnable = true;
        //PlanLock = false;
        //anim.SetBool("isfall", false);
    }

    public void NotIngroud()
    {
        //print("not is groud");
        //isGround = false;
        anim.SetBool("isgroud", false);
    }

    public void OnGroundEnter()
    {
        pi.InputEnable = true;
        PlanLock = false;
    }

    public void OnFallEnter()
    {
        pi.InputEnable = false;
        PlanLock = true;
    }

    public void OnJabUpdate()
    {
        JumpImpulse = model.transform.forward * anim.GetFloat("jabVelocity") ;//这里不能使用newVector3(0, 0, -JabHight);因为这样不管你是面朝前还是面朝后。她永远只会往你Z轴的负坐标移动
        //所以我们使用模型的方向
    }
}

/*知识点回顾
 * 1.动画参数设置
 * 2.刚体速度、向量运算
 * 3.方法调用
 */

//跳跃
```

## FSMCLearSignals(动画进入信号清除器)

挂载在groud混合树上

```csharp
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class FSMCLearSignals : StateMachineBehaviour
{
    //          =======================       定义两组数组      ==============================
    public string[] clearEnterSignals; 
    public string[] clearExitSignals;


    //          =======================       进入状态执行一次       ==============================
    // OnStateEnter is called when a transition starts and the state machine starts to evaluate this state
    override public void OnStateEnter(Animator animator, AnimatorStateInfo stateInfo, int layerIndex)
    {
        foreach (var signal in clearEnterSignals)
        {
            animator.ResetTrigger(signal);//清空
        }
    }

    //          =======================       在状态里执行60次/s       ==============================
    // OnStateUpdate is called on each Update frame between OnStateEnter and OnStateExit callbacks
    //override public void OnStateUpdate(Animator animator, AnimatorStateInfo stateInfo, int layerIndex)
    //{
    //    
    //}

    //          =======================       离开状态执行一次       ==============================
    // OnStateExit is called when a transition ends and the state machine finishes evaluating this state
    override public void OnStateExit(Animator animator, AnimatorStateInfo stateInfo, int layerIndex)
    {
        foreach (var signal in clearExitSignals)//foreach循环把数组里的每一个信号，逐个拿出来进行清空
        {
            animator.ResetTrigger(signal);
        }
    }


}


```

## GroundSensor(地面传感器)

挂载在Sensor物体上，将信息发送给ActorController上

```csharp
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class GroundSensor : MonoBehaviour
{
    //  *******************      这个脚本我们要实现胶囊体重叠的检测        **********************
    //  ***************************************************************************************
    //我们要是使用到Overlap的方法，需要知道四个东西，胶囊体的上下两个端点，胶囊体的半径，检测与谁的碰撞

    public CapsuleCollider cpC;//人物碰撞体通常都是CapsuleCollider（胶囊碰撞体）
    //下面定义碰撞体的上下两个圆心
    [SerializeField]
    private Vector3 poinT1;
    [SerializeField]
    private Vector3 poinT2;

    public float radius;//定义的半径
    public float offest = 0.1f;

    private void Awake()
    {
        radius = cpC.radius - 0.05f;//这个碰撞体半径是我们物体的胶囊半径

    }

    void FixedUpdate()
    {
        //poinT1 = transform.position + transform.up * radius;
        //poinT2 = transform.position + transform.up * cpC.height - transform.up * radius;
        //Vector3 realCenter = cpC.center;这个是胶囊相对于物体的中心位置
        //计算胶囊体的两个端点
        Vector3 realCenter = transform.TransformPoint(cpC.center);
        poinT1 = realCenter - transform.up * (cpC.height - radius - offest);
        poinT2 = poinT1 - transform.up *  + 0.2f;

        //胶囊体检测：检测与“Ground”层的碰撞
        //LayerMask layerMask1 = LayerMask.GetMask("Ground");
        Collider[] outcolliders = Physics.OverlapCapsule(poinT1, poinT2, radius, LayerMask.GetMask("Ground"));

        //给父类发消息，通知是否在地面
        if (outcolliders.Length != 0)
        {

               // SendMessage("Inground");只往子类或本身发

            SendMessageUpwards("Ingroud");//往父类发送信息
        }
        else 
        {
            SendMessageUpwards("NotIngroud");
        }
        Debug.DrawLine(poinT1, poinT2, Color.red); // 中轴线（红）

    }

}

/*
 * 知识点回顾
 * 1.这里的坐标转换:由本地→世界（transform.TramPoint）
 * 2.数组和层掩码（Physics.OverlapCapsule）
 * 3.消息通信（SendMessageUpwards）
 * 
 */

```

## FSMOnEnter（进入状态发送器）

挂载在需要检测的动画上，将信息发送给ActorController上

```csharp
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class FSMOnEnter : StateMachineBehaviour
{
    public string[] OnEnterMessages;
    // OnStateEnter is called when a transition starts and the state machine starts to evaluate this state
    override public void OnStateEnter(Animator animator, AnimatorStateInfo stateInfo, int layerIndex)
    {
        foreach (var msg in OnEnterMessages)
        {
            animator.gameObject.SendMessageUpwards(msg);
        }
    }
}


```

FSMOnUpdate(状态进行持续发送器)

挂载在需要检测的动画上，将信息发送给ActorController上

```csharp
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class FSMOnUpdate : StateMachineBehaviour
{
    public string[] OnUpdateMessages;
    // OnStateUpdate is called on each Update frame between OnStateEnter and OnStateExit callbacks
    override public void OnStateUpdate(Animator animator, AnimatorStateInfo stateInfo, int layerIndex)
    {
        foreach (var msg in OnUpdateMessages)
        {
            animator.SendMessageUpwards(msg);
        }
    }
}


```

## 这几个代码目前实现的功能是：

### 1.人物移动和转向：（使用到ActorController和PlayerInput两个脚本）

关键是先通过PlayerInput将“按键信息”转化为数字信息

1.在PlayerInput里面

        我们通过公开定义四个KeyCode类型得变量（KeyUp、KeyDown、KeyLeft、KeyCode）分别表示四个方向；然后使用三元运算符计算KeyUp与KeyDown的输入量并赋值给TargetUp(目标前后值)、将KeyLift与KeyCode的输入量并赋值给TargetDturn(目标左右值)；然后我们通过<mark>Mathf.SmoothDamp</mark>方法缓慢的将Dup、Dturn往目标值转；然后我们需要额外写一个SqureToCircle方法：他的功能就是将平面的<mark>二维坐标转化为圆形的二维坐标</mark>，在通过这个方法将 float Dturn2 = TempVc.x、float Dup2 = TempVc.y；最后通过勾股定理的方式求得最终的移动强度、以及求得移动方向。
2.在ActorController里面

        因为我们的动画阀值forward>0.1时，由待机状态转化为走路状态；forward>1,1时，由走路转化为跑；因此我们定义一个变量RunTurn，通过双目运算符来决定他是1还是2，通过<mark>Mathf.Lerp（target,origin）</mark>缓慢的将forward值怎加到RunTurn,进一步控制动画播放。

        人物转向的设计上，我们也使用Vector3.Slerp慢慢的让模型面朝方向向左转动Dturn2的大小，不过这里还有一个精确的设计，在进行转向的之前我们需要判断Dup2的输入量是否大于0.1放置转向归零。

### 2.人物跳跃：（使用到PlayerInput、ActorController、 FSMClearSignals以及FSMOnEnter）

关键是要限制跳跃次数，一次按压只进行一次跳跃动画的播放,我们使用到的方法简称为<mark>bool值方法</mark>

1.在PlayerInput中，我们设置了三个bool值（<mark>jump、Lastjump、newJump</mark>）

用在Unity编译器中设置公开Keycode类型的KeyB；当KeyB被按下时，newJump为真，这是我们设置一个if语句（当newJump与Lastjump的状态不同且newJump状态为ture时）我们将jump的状态设置为true。

2.在ActorController中，我们设置了跳跃的高度<mark>JunmpHight</mark>，然后我们会使用 变量<mark>JumpImpulse</mark>向上冲量的方式将我们的jumpHight加入到我们的跳跃动画中

当PlayerInput中的jump为真时并且isground也为真，我们会通过ActorController给动画控制器发送jump动画的诱发因素;

在FixedUpdate（）里面,在移动的代码行加上JumpImpulse，使用完后记得归零。

而这个jumpImpulse的值是通过OnJumpEnter()方法来赋值。

3.在FSMOnEnter中，我们会使用到 override public void OnStateEnter方法

这个方法主要是在unity编辑器中，添加需要检测的信号（这里是OnJumpEnter），而我们的ActorController检测到后，就会调用相对应的方法。

4.在GroundSensor当中通过OverlapCapsule胶囊碰撞体来个父类物体传Ingroud和NotIngroud信号

简单的来将就是设置完胶囊碰撞体以及碰撞的物体然后就进行检测，调用ActorController里的Ingroud和NotIngroud方法设置isground的值



## 添加摄像头控制脚本(CameraController)

先说结论：这个比直接将摄像头设为人物的子物体更方便的是： （1）通过键盘右边的方向键来控制摄像头的移动，更加的灵活

1.在PlayerInput中

添加了键盘右边方向键，使用和决定角色移动强度相同的三元运算符，将四个方向键转化为垂直方向以及水平方向两个变量

2.在CameraController中：

先保存初始角度；

获取了摄像机在水平方向转动的强度pi.Jrigh，在通过Rotate（绕什么轴旋转，转动的角度）进行水平方向的转动；

垂直方向的欧拉角则是通过加减一个变量来进行改变，设置tempEulerX ，先让它等于现在的欧拉角。然后 - 垂直转动强度*转动速度*与每帧联系

注意的是这个tempEulerX在赋值前会进行限制。限制它的上限和下限，

然后局部设置欧拉角的方法

```csharp
 CameraHandle.transform.localEulerAngles = new Vector3(tempEulerX, 0, 0);
```
