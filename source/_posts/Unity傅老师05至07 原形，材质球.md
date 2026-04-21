---
title: Unity傅老师05至07 原形，材质球
date: 2025-10-10
permalink: /Unity/Unity傅老师05至07 原形，材质球/
---


### 原形（primatives）：

1.Cube 立方体

2.Sphere 球体

3.Quad 四边形（4）

    plane 平面（>4）

4.CyLinder 圆柱体

5.Capsule 胶囊

<img src="/UnityStudy/images/Unity/1d37dc60-5ebe-4bdc-94a1-cb1fc7728db3.png" title="" alt="1d37dc60-5ebe-4bdc-94a1-cb1fc7728db3" style="zoom:33%;">

#### 材质球 （material）油漆

在Project(资源管理)

右键→Create→Material

改完名后，他的属性会显示在右边，我们只需修改Albedo,展开选择完颜色后，我们只需要在我们的资源中把油漆用左键拖到想要涂色的物体就行了

<img src="/UnityStudy/images/Unity/9bc925af-2ff8-4897-905c-360e95118466.png" title="" alt="9bc925af-2ff8-4897-905c-360e95118466" style="zoom:50%;">

完成

<img src="/UnityStudy/images/Unity/06e1b034-9a2f-45ea-8e7e-6eedcd489904.png" title="" alt="06e1b034-9a2f-45ea-8e7e-6eedcd489904" style="zoom:50%;">

#### 材质球 （material）油漆 进阶

1.Albedo(颜色)：反光色

<img src="/UnityStudy/images/Unity/d548c075-8fda-4d86-b6b7-064694c5f0d5.png" title="" alt="d548c075-8fda-4d86-b6b7-064694c5f0d5" style="zoom:50%;">

Albedo可以塞Texture（贴图）,Unity还支持第二张贴图，千万不要弄错了



2.Tiling（重复次数）：

<img src="/UnityStudy/images/Unity/f7125cbc-db58-4516-887e-e4bd6e011ff6.png" title="" alt="f7125cbc-db58-4516-887e-e4bd6e011ff6" style="zoom:33%;">

x相当于在x轴上的重复次数;y相当于在y轴上的重复次数



3.Offset（偏移量）

<img src="/UnityStudy/images/Unity/8838965c-3eed-46c4-a70a-4a922b395973.png" title="" alt="8838965c-3eed-46c4-a70a-4a922b395973" style="zoom:33%;">

移动x轴，视觉上物体在x轴上移动；移动y轴，视觉上物体在y轴上移动



4.Metalic（金属度）

他的值可以通过查询来看，应为他的值有讲究



5.Smoothness（平滑度的意思）

<img src="/UnityStudy/images/Unity/959036fc-7e8e-4fdf-a0dc-d7de0344f001.png" title="" alt="959036fc-7e8e-4fdf-a0dc-d7de0344f001" style="zoom:33%;">

调节光滑度





6.Normal（真实化）法向量贴图

<img src="/UnityStudy/images/Unity/3f487787-294e-4332-bf6b-c57778e20fba.png" title="" alt="3f487787-294e-4332-bf6b-c57778e20fba" style="zoom:33%;">

可以在网站：https://freepbr找到优质资源
