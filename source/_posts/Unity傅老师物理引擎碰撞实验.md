---
title: Unity傅老师物理引擎碰撞实验
date: 2025-10-10
permalink: /Unity/Unity傅老师物理引擎碰撞实验/
---

![b988e579-cee1-4a1c-b176-e1ad650377ce](/UnityStudy/images/Unity/b988e579-cee1-4a1c-b176-e1ad650377ce.png)

首先我们创建两个Cube，然后在资源管理器上创建一个C# Script,编辑一个碰撞打印的代码

```csharp
private void OnCollisionEnter(Collision collision)
{
    print("发生碰撞");
}
```

将其脚本移动至任一个Cube，然后点击播放键，去观察工作台

此时是（static Collision Static）

<img src="/UnityStudy/images/Unity/c9e65981-99e9-4f8f-acac-125dc79b338b.png" title="" alt="c9e65981-99e9-4f8f-acac-125dc79b338b" style="zoom:25%;">

然后我们在通过参数列表底下的Add Component，给有脚本的Cube添加Rigidbody(随便一个)

再去碰撞此时是（dynamic Collision static）

<img title="" src="/UnityStudy/images/Unity/b2f75639-dec9-4efe-9c5c-31ed25d426dc.png" alt="b2f75639-dec9-4efe-9c5c-31ed25d426dc" style="zoom:25%;">

这时我们在给另一个没有Rigidbody的Cube添加Rigidbody

此时是（dynamic Collision dynamic）

<img src="/UnityStudy/images/Unity/af7670fd-f091-4fff-abe1-69bbea73cba2.png" title="" alt="af7670fd-f091-4fff-abe1-69bbea73cba2" style="zoom:25%;">

我们在选一个Cube在其的参数列表中勾选Is Kinematic

在碰撞，此时是（Kinematic Collision dynamic）

![068f64c5-21ce-439c-8074-607dd3b60491](/UnityStudy/images/Unity/068f64c5-21ce-439c-8074-607dd3b60491.png)

我们再给另一个也加勾选 Is Kinematic

这时碰撞是（Kinematic Collision Kinematic）

<img title="" src="/UnityStudy/images/Unity/dbb0821e-84a9-420d-8aad-0b57046fd787.png" alt="dbb0821e-84a9-420d-8aad-0b57046fd787" style="zoom:25%;">



好接下来我们，去实验另外几个

![b988e579-cee1-4a1c-b176-e1ad650377ce](/UnityStudy/images/Unity/b988e579-cee1-4a1c-b176-e1ad650377ce.png)

我们先创建两个Cube,然后在资源管理区里创建脚本Collision2

```csharp
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class Collision2 : MonoBehaviour
{
    private void OnTriggerEnter(Collider other)
    {
        print("发生碰撞");
    }

}

```

将脚本放到A里，让后在A的参数列表中，在Box Collider中勾选 Is Trigger

这时候碰撞就是（Static Trigger Collider Collision Static ）

![c1beeb21-f87d-4a02-b71c-5cba38351946](/UnityStudy/images/Unity/c1beeb21-f87d-4a02-b71c-5cba38351946.png)



再将Static的物块加上Rigidbody 变成dynamic

这时就是（static Trigger Collider Collision dynamic）

<img src="/UnityStudy/images/Unity/e96ed1c7-c3d1-435c-8342-517c1213f72b.png" title="" alt="e96ed1c7-c3d1-435c-8342-517c1213f72b" style="zoom:25%;">


