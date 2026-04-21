---
title: Unity傅老师物理引擎的解答
date: 2025-10-10
permalink: /Unity/Unity傅老师物理引擎的解答/
---

# 本节是为了讲一些Unity物理引擎的说明



两种物理交互Collision(碰撞)和Trigger(交互)

上网搜寻Unity collider manual

![b988e579-cee1-4a1c-b176-e1ad650377ce](/UnityStudy/images/Unity/b988e579-cee1-4a1c-b176-e1ad650377ce.png)

![b65b95ac-8f73-4465-99fc-01c1028b640d](/UnityStudy/images/Unity/b65b95ac-8f73-4465-99fc-01c1028b640d.png)



Unity没有自己从零开始写的物理引擎,它是使用的NVIDIA的PhysX引擎(开源)，所以PhysX能在NVIDA的显卡的帮助下加速

但是Unity引擎做出来的游戏拿到NVIDA的显卡不会加速，所以上面的表格与PhysX引擎有关

<img src="/UnityStudy/images/Unity/ca3528c9-de23-4ba7-923c-3cd5dcb7abd3.png" title="" alt="ca3528c9-de23-4ba7-923c-3cd5dcb7abd3" style="zoom:25%;">这本书有讲



1.<mark>Unity所有的游戏逻辑都是以每秒60次/s来运算的</mark>

<img title="" src="/UnityStudy/images/Unity/712d1bae-f96b-4972-9bab-06835205dfac.png" alt="712d1bae-f96b-4972-9bab-06835205dfac" style="zoom:25%;">

因为每算一次就会得到一个事件的画面，那么就需要有人将画面显示到显示屏上

一种：由RenderLoop(渲染循环)自己去做，我们在里面添加渲染代码，让渲染逻辑与主循环耦合

另一种：我们把渲染代码塞到Render thread(渲染线程)，利用多线程并行执行

![7a62f9b5-cdc7-4256-91e0-5f02b633ab9d](/UnityStudy/images/Unity/7a62f9b5-cdc7-4256-91e0-5f02b633ab9d.png)

2.除了渲染执行绪，<mark>Unity还支持物理执行绪（Physies Thread）</mark>，但物理执行绪他的循环逻辑是50次/s，理想下物理执行绪通常设为渲染执行绪的两倍

<img src="/UnityStudy/images/Unity/3d65286d-6f49-4892-93b6-66ec75b41cc7.png" title="" alt="3d65286d-6f49-4892-93b6-66ec75b41cc7" style="zoom:33%;">

那主执行绪多的10次被没收了（同步问题）

60次/s→Update

50次/s→Fixed Update,如果有些事情要告诉物理引擎，那么就要放到Fixed Update方法里



<mark>3.在Unity里面一个要运算的物体他的角色有几种</mark>

第一个是：static(静态)

第二个是：dynamic(动态)，移动时连续的，不然会破坏碰撞

第三个是：kinamatic(自动能)：物理引擎无法帮他做任何事情了（有需求设该物体的坐标时）

Unity关卡的Collider兄弟层级上中携带RigidBody会被认为是动态的，没携带的会被认为是静态的

一个房间（static）里有一个走动的人（dynamic），还有一个想到哪里就到哪里的鬼（kinamatic）

<img src="/UnityStudy/images/Unity/2779d650-b49e-4fe9-bf61-ba253ce9cd87.png" title="" alt="2779d650-b49e-4fe9-bf61-ba253ce9cd87" style="zoom:33%;">

<mark>4.理解记忆</mark>

![b988e579-cee1-4a1c-b176-e1ad650377ce](/UnityStudy/images/Unity/b988e579-cee1-4a1c-b176-e1ad650377ce.png)

![b65b95ac-8f73-4465-99fc-01c1028b640d](/UnityStudy/images/Unity/b65b95ac-8f73-4465-99fc-01c1028b640d.png)

先看左上角的部分

![429d4faf-e704-4944-ab0f-1813e941dde9](/UnityStudy/images/Unity/429d4faf-e704-4944-ab0f-1813e941dde9.png)

这部分是硬碰硬（Collision）,这九格以外的地方是其中一个软掉的部份（Trigger）

***静态和静态不碰撞，自动能和自动能不碰撞，自动能和静态不碰撞***

碰撞，硬碰硬一定要有接触点（contact point）

什么是算不出碰撞点

<img src="/UnityStudy/images/Unity/8ac96250-5562-4ab6-9c8a-4929b9b358fe.png" title="" alt="8ac96250-5562-4ab6-9c8a-4929b9b358fe" style="zoom:50%;">

再看九格以外的：

首先一个是，静态撞静态还是没有反应，但由于有一方软掉了所以，这个自动能能和自动能、静态碰撞


