---
title: Unity傅老师20粒子特效
date: 2025-10-10
permalink: /Unity/Unity傅老师20粒子特效/
---

# 目的：给踩上魔法阵时添加粒子特效

Assert Store网站搜索：3D Game Effects pack Free

       导入后，选择我们需要的特效，因为我们选的这个他是内做了一个预制方块，选择好后直接拖入场景就行



接下来我们要干三件事

第一件事：要将特效扩大2~3培

选中Particle System点击场景内的Restart,我们还要在它的参数栏中找到Scaling Mode将它切换成local,再进行缩聚

第二件事：实现我们踩上去才进行提示，不要点击播放就进行

先在树状列表中选中他的Partical System,再在它的参数列表中取消Play On Awake(如果勾选，则该物体在塑性之后就会进行)-----这里是取消

第三件事：编写对应的程序码

        因为我们之前有了MagicCircle的脚本，为了使这个提醒特效能受魔法阵的控制，所以我们先要让它成为魔法阵的子类（直接拖拽就行）

然后打开我们原来的MagicCircle脚本，给他public 一个变量

```csharp
 public ParticleSystem ps;
```



这样他的参数栏中就会有提示，我们只要把这个特效拖进去就行

![315bd3b9-5805-439d-99f7-b72027cb980b](/UnityStudy/images/Unity/315bd3b9-5805-439d-99f7-b72027cb980b.png)

再然后，填上这个代码

```csharp
 void Update()
 {
     if (Input.GetKeyDown(KeyCode.F))//如果按键F被按下
     {
         ps.Play();//让粒子喷发；
     }
 }
```

改完后确实能控制粒子，但是他被设定成了在5秒的时间中闪烁48次，接下来我们要实现闪烁一秒后“消失”

```csharp
 void Update()
 {
     if (Input.GetKeyDown(KeyCode.F))//如果按键F被按下
     {
         ps.Play();//让粒子喷发；
         Destroy(ps.gameObject);
     }
 }
```

现在我们要过渡到不用按键，用我们碰撞魔法阵来实现

通过观察发现这个粒子有点慢，我们可以在他的参数栏中找到Emission,将Rate over Time改为10倍会更加明显

最后我们再生成一个魔法阵的预制方块


