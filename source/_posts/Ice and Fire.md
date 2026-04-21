# 冰与火 实验

## 1.基础搭建

### （1）完成基本地基和人物主要动作的搭建

#### 遇到困难：

##### 一、导入人物模型时，有材质丢失：

##### 解决办法 ：首先，在Window ->Pakage Manager -> PackagesP:Unity Registry ->导入 Universal RP

##### 然后在Edit -> Project Settings -> Graphics 在他的scriptable Render Pipeline Setting挂上（New Universal Render PipeLine Asset）,点击clear

##### 最后点击Project -> reading ->

##### URP Asset(With Universal Renderer).这样就可以了

##### 如果还有个别资源丢失，我们需要全选这些资源，然后在Mesh Renderer中的Shader -> Universal Render Pipeline ->选择Lit,重进一下，就可以了



![aaad5b6d-e693-422d-916a-1cb632918191](file:///C:/Users/Lenovo/Pictures/Typedown/aaad5b6d-e693-422d-916a-1cb632918191.png)

## 2用代码来控制人物

### （1）控制人物移动

```csharp
public float Movespeed;
public float Sport=0;


void Update()
{
    Movement();
}

public void Movement// 控制前进
{
    if(Input.GetKey(KeyCode.W)
    {
        Mathf.Max(Sport+0.5f,1.0f);
    }
    else
    {
        Mathf.Min(Sport-0.3f,0);
    }
    anim.SetFloat("Sport",Sport);

    if(Sport > 0,005f)
    {
        transform.Translate(Vector3.forward * MoveSpeed * Sport *Time.delatime);//向前*移动速度*时间
    }
}
```

我们通过Unity编译器的Input功能监测是否输入,进而对速度倍率Sport进行修改，当速度倍率Sporet>0.005时，通过transform.Translate。让人物朝着Vector３.forward的方向移动（Movespeed * Sport * Time.delatime）个单位

### （2）控制人物转向

```csharp
public float Corner;
public float Turnspeed;


void Update()
{
    turn();
}


public void turn()
{
    if(Input.GetKey(KeyCode.A)
    {
        Corner = -1;
    }
    if(Input.GetKey(KeyCode.D)
    {
        Corner = 1;
    }
    anim.SetFloat("Corner",Corner);
    tansform.Rotate(0,Corner * Turnspeed * Time.delatime,0);//对于y轴,旋转方向*旋转角度（旋转速度*旋转时间）
}
```

同样也是先监测是否有“A”或“D”的输入，通过Coener的正负来控制要转的方向，在通过tansform.Rotate对Y轴进行x,z平面的旋转



### （3）控制人物跳跃

```csharp
public Rigidbody rb;

[Header("跳跃高度")]
public float  Jumpheight;
public bool isJumping = false;

void Update()
{
    Jump();
    if(isJmping && Physics.Raycast(transform.position,Vector3 down,2.0f)

}

public void Jump()
{
    if(Input.GetKey(KeyCode.K)&&  !isjumping )
    {
        anim.SetTirrger("Jump");
        rb.addForce(Vector3.up* Jumphright,ForceMode.Impulse);//向上*跳跃高度，力的施加方式：瞬间冲击力
        isjumping = true;//刷新跳跃状态
    }
}
```



## 3.实现按压板控制开门

### （1）碰撞挂件准备

给人物添加刚体（Rigidbody），和Capsule Collider(胶囊碰撞体)，需要给被碰撞物（魔法阵）的Capsule Collider勾选上 Is Trigger

### （2）脚本door和gatewayblue

我们的gatewayblue和gatered都只需要检测碰撞然后调用door里的lift方法

#### gatewayblue

```csharp
using System.Collections;
using System.Collections.Generic;
using Unity.VisualScripting;
using UnityEngine;   


public class gatewayblue : MomoBehaviour
{
   public door door;//挂载要控制的door

    void onTriggerStay(Collider other)
    {
        door.Lift(1);
    }

}



```

#### door

在door脚本中，我们需要创建一个Lift方法来让门上升；且上升分为两个阶段，踩其中空一个魔法阵，门上升一半，再踩另一魔法阵，门才继续上升

因此我们需要一个变量point,来记录进行的阶段，通过planID和planX比较来控制阶段进行，才通过startY,middleY,endY来

```csharp
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class door : MonoBehaviour
{

    public float startY;
    public floa t middleY;
    public float endY;
    public int point = 0;//用来登记门的上升阶段
    public int planID = -1;//用来判断是不是一个板子连续碰撞
    // Start is called before the first frame update
     void Start()
 { 
     middleY = transform.position.y + 2.5f;
     endY = transform.position.y + 8.5f;
 }



    public void Lift(int planX)
{
    if(point == 0)//门还未升起
     {
       planID = planX;//用planID来记录传来的魔法阵的信息，确保一个魔法阵只进行一个阶段
        if(planID == planX)
        {
           if(transform.position.y < middleY)
           {
               gameObject.transform.position = new      vector(transform.position.x,transform.position.y+0.1f,transform.position.z);
               if(transform.position >= middleY)//完成一阶段，进入二阶段
               {
                  point = 1
               }
           }
        }
     }

     if(point == 1)
     {
        if(planID != planX)
        {
            if(transform.position.y < emdY)
            {
              gameObject.transform.position = new      vector(transform.position.x,transform.position.y+0.1f,transform.position.z);
              if(transform.position >= middleY)//完成二阶段，结束
               {
                  point = 2
               }
            }
        }
     }

     if(point == 2)//结束
     {
        return;
     }


}
```



## 4.实现人物和Boss的互相伤害

### 功能一：血量显示

#### 人物设置

##### （1）ActorData人物信息

将ActorData挂载到人物身上，通过ActorData脚本给角色添加基本信息

```csharp
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.UI;

public class ActorData : MonoBehaviour
{
    [Header("=== Essential information  ===")]
    [Space(10)]
    [Header("攻击力")]
    public float ATK;     
    [Header("防御值")]
    public float DFT;
    [Header("血量")]
    public float HP;
}
```

提供完人物的基础信息后，我们还要将血条的UI挂载到ActorData上，让血条随着PH/MaxPH的变化而变化

```csharp
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.UI;

public class ActorData : MonoBehaviour
{
    [Header("=== Essential information  ===")]
    [Space(10)]
    [Header("攻击力")]
    public float ATK;     
    [Header("防御值")]
    public float DFT;
    [Header("血量")]
    public float HP;
    [Range(0,200.0f)]
    public float MaxHP;

//新添加的
    public Image Bloom;//获取Unity引擎里UI的Image组件
}

    void Update()
{
    HaemalStrand();//实时更新UI
}

public void HaemalStrand()//血条
{
    Bloom.fillAmount = HP /MaxHP;
}
```

在此基础上，我们要添加一个更新血量血条的方法

```csharp
public class ActorData : MonoBehaviour
{
    ......



    public void AddHP(float value)//要提供一个变化值，实际上就是攻击者造成的伤害
    {
        HP =  Mathf.Clamp (HP + value ,0 , MaxHP);//更新血量，(x,min,max)将HP + value固定在最小值到最大值的区间中
        HaemalStrand();//更新血条
    }
} 

```



##### （2）ActorDataController人物信息管理

然后在把ActorData挂载到ActorDataController脚本上由ActorDataController来直接引用ActorData里的数值

在ActorDataController里面调用ActorData信息

```csharp
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.Rendering.Universal;

public class ActorController : MonoBehaviour
{
    public ActorData ad;
    public float ATK()
    {
        return ad.ATK;
    }
     public float DFT()
    {
        return ad.DFT;
    }
    public float HP()
    {
        return ad.HP;
    }
}


```

这样由ActorData来存储人物数据，由ActorDataController来处理人物数据，可以让多个脚本实现数据共享，避免了ActorData的重复创建，同时对于两者的修改也很方便

##### (3)WeaponData武器信息

挂载到武器身上，添加武器信息

```csharp
using System.Collections;
using System.Collections.Generic;
using UnityEngine; 



public class WeaponData : MonoBehaviour
{
    public float ATK;
    public float DFT;
}
 
```

在此基础上，我们要添加一个碰撞检测方法OnTriggerEnter ()，如果玩家使用的武器，与boss发生碰撞，我们就要把我们的攻击力提供给被攻击者也就是boss

```csharp
using System.Collections;
using System.Collections.Generic;
using UnityEngine; 



public class WeaponData : MonoBehaviour
{ 
   ...

    public void OnTriggerEnter(Collider col)//Collider col 被攻击者
    {
        if(state == STATE.ACTION)
        BossInteractionM boss = col.GetComponent<BossInteravtionM>();//获取被攻击者的交互组件
        if (boss != null)
          {
              float totalDamage = ad.ATK + ATK;//人物攻击力，武器攻击力
              boss.Dodamage(totalDamage,wdc.ATKID);
              Debug.Log("玩家武器命中Boss，伤害：" + totalDamage + "，ATKID：" + wdc.ATKID);
          }
    }



```



##### (4)WeaponDataController武器信息管理

挂载到人物身上

```csharp
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class WeaponDataController : MonoBehaviour
{
    public WeaponData wdt;
    public float ATK()
    {
        return wdt.ATK;
    }
    public float DFT()
    {
        return wdt.DFT;
    }
}
```

##### （5）ActorController人物控制器

过载到人物身上，通过ActorController控制人物动画的播放

在这之前，需要先给人物添加相应的动画以及对应动画触发的参数

```csharp
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.Rendering.Universal;

public class ActorController : MonoBehaviour
{
    public Animator anim;//引用动画控制者

    //实现移动
     public float Sport;
     public Animator anim;         
     public Rigidbody rb;
     public ActorData data;
     public float Corner;
     [Header("移动速度：")]
     public float MoveSpeed = 3.0f;

     [Header("转速：")]
     public float RotateSpeed;

     [Header("跳跃高度")]
     public float  Jumpheight;
     public bool isJumping = false;

     void Update()
     {
         Movement();//移动

         Turn();//转向

         Jump();//跳跃
         if (isJumping && Physics.Raycast(transform.position, Vector3.down, 2f))
         { 
             isJumping = false;
         }

     }



     public void Movement()
 {
     if (Input.GetKey(KeyCode.W))
     {
         Sport = Mathf.Min(Sport + 0.05f, 1f);

     }
     else
     {
         Sport = Mathf.Max(Sport - 0.03f, 0);
     }
     anim.SetFloat("Sport", Sport);

     if (Sport > 0.05f)
     {
         transform.Translate(Vector3.forward * MoveSpeed * Sport * Time.deltaTime);//（现在的方向走（原始速度*速度的倍率*时间））
     }
 }

 public void Turn()
 {

     Corner = 0;
     //用来告诉anim往哪里转
     if (Input.GetKey(KeyCode.A))//向左转
     {
         Corner = -1;
     }

     if (Input.GetKey(KeyCode.D))//向右转
     {
         Corner = 1;
     }
     anim.SetFloat("Corner", Corner);
     //
     if (Corner != 0)
     {
         transform.Rotate(0, Corner * RotateSpeed * Time.deltaTime, 0);//(0,x,0)表示不饶x,z轴转
     }

 }

 public void Jump()
 {
     if (Input.GetKey(KeyCode.K)&& !isJumping)
     {
         anim.SetTrigger("Jump");
         rb.AddForce(Vector3.up * Jumpheight, ForceMode.Impulse);
         isJumping = true;
     }
 } 

//新的：
public void Attack()
{

    if (Input.GetKey(KeyCode.J))
    {

        anim.SetTrigger("attack");
    }
}

}


```



##### （6）InteractionM交互器管理

挂载到人物身上，提供攻击者造成的伤害，让ActorDataController，进行数值更新

因此我们要先给ActorController添加一个血条变化的方法，这个方法需要的参数value,由InteractionM脚本里的Dodamage()提供，但是调用Dodamage()需要提供攻击者攻击力值attackerATK和attackATKID攻击次数，我们这里是通过对方的WeaponData里的碰撞检测提供的

```csharp
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class InteractionM : MonoBehaviour
{
    public ActorDataController adc;
    public ActorController ac;
    public ActorData ad;
    public WeaponDataController wdc;  


     public void Dodamage(float attackerATK,int attackerATKID)
     {
     //this.adc.HP = this.adc.HP -
     // this.adc.data.AddHP(Mathf.Min((-1 * (attacker.adc.TAK() + attacker.wdc.TAK() - this.adc.DEF())), 0));

     //this.ad.AddHP(Mathf.Min((-1* (attacker.ad.ATK - this.ad.DFT)  ),0) );
     if (LastTAKID != attackerATKID)
     {
         float damage = Mathf.Min(-1 * (attackerATK - this.ad.DFT), 0);
         this.ad.AddHP(damage);
         CheckHP();
         Debug.Log($"玩家受到伤害：{damage}，剩余HP：{ad.HP}");
         LastTAKID= attackerATKID;
     }


  }    
}



```

我们这里选择直接传地攻击者造成的伤害而不是和视频里的一样传递交互脚本，这是应为，在我们的这个项目中，BOSS的交互脚本与人物的命名不一样，不方便传递交互脚本

#### 难点总结

##### （1）首要的就是：

在实现血条血量更新AddHP()时，这个功能的实现是由，WeaponData检测到碰撞，将自己的攻击力值传递给被攻击者的InteractionM脚本里的Dodamdge（）方法，在由被攻击者Dodamage方法给自身的ActorData里的AddHP方法传参数value，实现血条血量的更新

##### （2）一次攻击只造成一次伤害

这里我们使用了3个方法

首先：

给武器设置两种攻击状态{IDLE,ACTION}

只有在ACTION状态时才由WeaponData给ActorData传参数

然后：

给攻击设置有效事件，和无效事件(在WeaponDataController里设置)

只有当攻击处于有效事件时，武器的攻击状态才处于Action，

相反当攻击处于无效事件时，武器的攻击状态处于IDLE

其中有效事件EQenable和无效事件EQdisable都需要在Uniy编辑器里动画设置哪里添加

![f6d765e5-f7ef-4427-bc11-8454e8acff40](file:///C:/Users/Lenovo/Pictures/Typedown/f6d765e5-f7ef-4427-bc11-8454e8acff40.png)

最后：

在WeaponDataController里设置一个变量ATKID;

每进行一次攻击，也就是由EQenable -> EQdaiable时，ATKID++

并通过本身的WeaponData将ATKID传入被攻击者InteractionM与它的变量LastATK进行比较，不同，由它则将此次攻击传给它的ActorController进行更新，之后在InteractionM里将ATKID赋给LastATK

##### (3)在ActorController里

控制跳跃时使用到Rigidbody组件,给刚体提供一个瞬间的冲力

##### （4）在设计boss时

让它为一个站桩boss,在它的一定侦测范围内，如果检测到玩家（player）这个Tag，就会自动 朝着玩家的方向进行攻击



在设计侦测范围的时候，我们是在boss物件的脚下添加一个挂载了碰撞体的空物块

```csharp
private void OnTriggerStay(Collider other)
{
        if(other.CompareTag("Player")
    {
        ...
    }
}
```

这样就能检测发生碰撞时，被碰撞的物体的Tag是不是"Player"



在设计攻击的时候我们是用了协程

```csharp
    private void OnTriggerStay(Collider other)
    {
            if(other.CompareTag("Player")
        {
            ...
             StartCoroutine("Attack");
        }
    }
     IEnumerator Attack()
 {
     isWaiting = true; 
     yield return new WaitForSeconds(2.0f);
    ...
    this.Banim.SetTrigger("attack");
 }
```

定义IEnumerator类型得Attack事件，通过关键字yield return new 关键字来设置停顿时间（单位是s）

在通过StartCoroutine()来开启协程，用用 `StopCoroutine` 停止。





攻击时，先调整方向，面向玩家

```csharp
using System.Collections;
using System.Collections.Generic;
using UnityEditor.Experimental.GraphView;
using UnityEngine;

public class BossActorController : MonoBehaviour
{...
    private Transform     targetPlayer; 
     private void OnTriggerStay(Collider other)
    {
        ...
        targetPlayer = other.transform;//保存玩家的位置
    }
}

IEnumerator Attack()
{
    FacePlayer(targetPlayer);
}

 private void FacePlayer(Transform player)
 {
     Vector3 targetPosition = new Vector3(player.position.x, transform.position.y, player.position.z);
     transform.LookAt(targetPosition);
 }


```

定义一个变量targetPlayer,用它来保存player的坐标，创建一个FacePalyer,让挂载这个代码的物体朝着targetPosition这个坐标，把它加入到协程方法里的攻击之前就行，并由协程方法提供（Transform player）参数


