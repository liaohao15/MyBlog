---
title: Unity傅老师15至19 编码
date: 2025-10-10
permalink: /Unity/Unity傅老师15至19 编码/
---

Basic Cooding![de67c226-3299-4324-bdbe-aca997f76c58](/UnityStudy/images/Unity/de67c226-3299-4324-bdbe-aca997f76c58.png)

<img title="" src="/UnityStudy/images/Unity/438bf281-c167-4d01-af96-7e05d0271daa.png" alt="438bf281-c167-4d01-af96-7e05d0271daa" style="zoom:25%;">

点击参数栏里的Add Component

<img src="/UnityStudy/images/Unity/c1eae07c-584c-491a-8038-c2f0786bd0b3.png" title="" alt="c1eae07c-584c-491a-8038-c2f0786bd0b3" style="zoom:25%;">

这里，我们新增一个组件

<img title="" src="/UnityStudy/images/Unity/9fce22f4-198c-4ce1-bebf-8b4183b93024.png" alt="9fce22f4-198c-4ce1-bebf-8b4183b93024" style="zoom:33%;">

这里我们又可以点击Edit→preference,切换到External Tools，在External Scipt Editor 选择我们要使用的编译器

<img src="/UnityStudy/images/Unity/6c28bb0c-3c55-4ef3-bd4c-1159fa62af7e.png" title="" alt="6c28bb0c-3c55-4ef3-bd4c-1159fa62af7e" style="zoom:33%;">

跟着写之后运行得到

<img src="/UnityStudy/images/Unity/1c4cbef4-fd7f-42fe-bf3b-91d1388ec803.png" title="" alt="1c4cbef4-fd7f-42fe-bf3b-91d1388ec803" style="zoom:33%;">

到目前为止，我们都是在我们自己创建Irongate组件里修改，那么我们现在要尝试在Transfrom里修改

假设我们现在要取得Transform的position的x值

我们先要取得它

![5ecb9a4b-9e56-4b1e-81f8-d11466dc7267](/UnityStudy/images/Unity/5ecb9a4b-9e56-4b1e-81f8-d11466dc7267.png)

在去取的他的Transform物件

```csharp
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class Irongate : MonoBehaviour
{

    //1.Variables 变速定义区
   // public int x;
    //public float y;
    //[Range(1,15)]//z变成滑杆了
    //public float z;

   // public string a;


    // Start is called before the first frame update
    void Start()
    {
        //2.一次性程式码区
        //print(a);
    }

    // Update is called once per frame
    void Update()
    {
        //3. 重复性程式码区 60次/s
        print( gameObject.transform.position.x  );
    }
}

```

如果

![05f142df-d61c-4583-8fa9-1361d1e9bb2f](/UnityStudy/images/Unity/05f142df-d61c-4583-8fa9-1361d1e9bb2f.png)

在编译时这里出现杂文件，我们需要，检查我们的编译器

然后找到文件，将其删除，再重新打开，当杂文件没有了就可以了

![6c98fbc1-5cf0-478e-8371-70181436f85c](/UnityStudy/images/Unity/6c98fbc1-5cf0-478e-8371-70181436f85c.png)

特别注意：我们要调取的物品一定不能是子类，因为在我们的Unity参数栏中的值会显示父亲的，与控制台的不一样，但控制台的是正确的



如果我们想要把这个铁栅栏一上去

![53bdc8fb-6370-4d8b-aa64-c8690b6d6637](/UnityStudy/images/Unity/53bdc8fb-6370-4d8b-aa64-c8690b6d6637.png)

单独这样写是不行的，因为不能直接用position去修改x,y,z的值

要指定的话，就要一次性指定x,y,z的值，怎么来实现呢

我们需要创建一个新的三维坐标，强行给他赋值

![7612ad9e-3441-4045-9d8e-3a70d00dc4dd](/UnityStudy/images/Unity/7612ad9e-3441-4045-9d8e-3a70d00dc4dd.png)

这样就行了

<img src="/UnityStudy/images/Unity/8fe8df8c-9e93-439d-9a1c-dde3e97e8865.png" title="" alt="8fe8df8c-9e93-439d-9a1c-dde3e97e8865" style="zoom:33%;">

但是如果直接这样会有点单调，我们可以让他变成动态的

```csharp
 void Update()
 {
     //3. 重复性程式码区 60次/s
     //print( gameObject.transform.position.x  );8.629f
     gameObject.transform.position = new Vector3(transform.position.x, transform.position.y + 0.01f, transform.position.z) ;
 }
```

这样它每秒就会移动0.6个单位，但是这样他会无限往上加，这时我们就要考虑给它加一上限

我们设定一个值

```csharp
 public float maxY = 8.7f;
```

我们将代码修改成

```csharp
 void Update()
 {
     //3. 重复性程式码区 60次/s
     //print( gameObject.transform.position.x  );8.629f
     if (Input.GetKey(KeyCode.E)) //如果E键被按住，大门就会升起
             {
                 gameObject.transform.position = new Vector3(transform.position.x, transform.position.y + 0.01f, transform.position.z);
             }
     if (Input.GetKey(KeyCode.K))//如果K键被按住，大门就会下降
     {
         gameObject.transform.position = new Vector3(transform.position.x, transform.position.y - 0.01f, transform.position.z);
     }
 }
```

就可以实现简单的大门控制



如果我们要实现一个场景：玩家站在一个魔法阵上让大门打开

        在放好物件后，如果贴图的白边消完后在Unity中还显现，我们可以点击它，在他的材料球下面，对Rendering Mode,进行修改（通常改为Fade）    

        <img src="/UnityStudy/images/Unity/48bf4b84-287c-4fdd-a3db-6b476a92fa19.png" title="" alt="48bf4b84-287c-4fdd-a3db-6b476a92fa19" style="zoom:25%;">

之后，我们选着这个物件，将其改名为MagicCircle，并生成一个同名的C#代码



为了实现我们的玩家按压MagicCircle，我们得把MagicCircle的Convex（凸边型）勾选上，这是为了避免碰撞失败；然后还要把 Is Trigger（软化）也勾选上，这是为了：碰撞的时候，不让玩家上升。

<img title="" src="/UnityStudy/images/Unity/9738c7c1-0e18-461e-987c-0ee4bfe74dab.png" alt="9738c7c1-0e18-461e-987c-0ee4bfe74dab" style="zoom:50%;">

在玩家和MagicCircle碰撞的时候我们修改

![5da2c3d6-429a-43ce-805a-04c8a80677d8](/UnityStudy/images/Unity/5da2c3d6-429a-43ce-805a-04c8a80677d8.png)

```csharp
  private void OnTriggerEnter(Collider other)
  {
      print("Trigger Enter");
  }
```

就能实现每当我们碰撞的时候，她都会进行一次打印，但如果我们这时取消Is Trigger的勾选，我们在碰撞的时候就不会打印，我们需要修改我们的程序

![cb1540ea-abaa-4884-9cc0-ed6b8c78704c](/UnityStudy/images/Unity/cb1540ea-abaa-4884-9cc0-ed6b8c78704c.png)

```csharp
private void OnCollisionEnter(Collision collision)
{
    print("OnCollision Enter");
}
```



这样我们就是实现了

![b67073a8-655c-4445-873d-28e5b3bfcbef](/UnityStudy/images/Unity/b67073a8-655c-4445-873d-28e5b3bfcbef.png)



可以通过

```csharp
 private void OnTriggerEnter(Collider other)
 {
     print("Trigger Enter");
     print(other.name + " is hitting me");//通过这行代码，可以显示是谁碰撞

 }
```

![204ee4b8-affa-404d-b4a3-067538608d07](/UnityStudy/images/Unity/204ee4b8-affa-404d-b4a3-067538608d07.png)

进一步我们可以发送信息给我们的玩家（我们要门交由这个魔法阵控制）



![ad76ccab-eb1b-4daa-b3b0-d0b9ee5cd00c](/UnityStudy/images/Unity/ad76ccab-eb1b-4daa-b3b0-d0b9ee5cd00c.png)

再然后，我们可以通过列表选择或者直接拖拽的方式进行选择

![3585ef88-f08f-4749-8e31-c670ec1af994](/UnityStudy/images/Unity/3585ef88-f08f-4749-8e31-c670ec1af994.png)

再然后我们在项目Irongate里加一个Echo的方法，在MagicCiecle里的碰撞类OnTiggerEnter里调用，实现以下结果



![8d13b56a-02b0-465d-81a1-0cf9b7588b75](/UnityStudy/images/Unity/8d13b56a-02b0-465d-81a1-0cf9b7588b75.png)

这一是碰撞一次发一次讯息，接下来我们将会实现站在这上面就一直发讯息

```csharp
 private void OnTriggerEnter(Collider other)//在侵入时触发一次
 {
     //print("Trigger Enter");
     //print(other.name + " is hitting me");//通过这行代码，可以显示是谁碰撞
    // irongate.SendMessage("Echo");//调用irongate里的"Echo"方法
 }

 private void OnTriggerStay(Collider other)//一直停在上面的时候一直触发
 {
     irongate.SendMessage("Echo");
 }

 private void OnTriggerExit(Collider other)//会在离开时触发一次
 {
    // irongate.SendMessage("Echo");
 }

```



![98ef8e63-0da7-4beb-82ca-f6efa0ed48e5](/UnityStudy/images/Unity/98ef8e63-0da7-4beb-82ca-f6efa0ed48e5.png)



接下来,我们要实现：踩到魔法阵使大门移动的效果

我们只要将以前的,改为

```csharp
 void Update()
 {
     //3. 重复性程式码区 60次/s
     //print( gameObject.transform.position.x  );8.629f
     if (Input.GetKey(KeyCode.E)) //如果E键被按住，大门就会升起
     {
         Lift();//每次按E调用Lift方法
     }
 }
```




```csharp
 public void Lift()
 {
     if (transform.position.y <= (startY + 4.0f))
     {
         gameObject.transform.position = new Vector3(transform.position.x, transform.position.y + 0.01f, transform.position.z);

     }
 }
```

并在MagicCircle里将"Echo"改为“Lift”就能实现


