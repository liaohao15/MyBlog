---
title: Unity傅老师08至09 天空球和材质的关系
date: 2025-10-10
permalink: /Unity/Unity傅老师08至09 天空球和材质的关系/
---

天空球skybox

<img src="/UnityStudy/images/Unity/"" alt="天空和" style="zoom:50%;">

这种十字型的天空图片叫做天空和

            up

back    left    front    right

            down



可以在网站：skybox搜索资源（天空和）

拖进Unity后，点击它，在右边将Texture shape改为Cube,并应用就生成了一个天空球



也可以搜索hdri

第一种用法：同样拖进Unity后，点击它，在右边将Texture shape改为Cube,并应用就生成了一个天空球

第二种用法：先将它还原成2D,在资源管理的空白处右键生成一个新的 Material

然后选中它，将他的Shader换成Skybox系列的Panoramic

<img src="/UnityStudy/images/Unity/fa575922-80a6-4da7-a03b-8d2bf9513902.png" title="" alt="fa575922-80a6-4da7-a03b-8d2bf9513902" style="zoom:50%;">

然后将我们找好的hdri放到select，这样就形成了一个天空球

然后变成了这样

<img src="/UnityStudy/images/Unity/ffa2928d-75b9-4a7e-992e-9b74d9e61a90.png" title="" alt="ffa2928d-75b9-4a7e-992e-9b74d9e61a90" style="zoom:50%;">





天空球和和材质的Metallic,Smoothness的关系

1.首先：我们选定一个材质球，用一个空白的materal给它换成白色，把它的metalli和Smoothness都调成0

2，然后：我们打开一个视窗并把它架到左边

在工作列中点击Window,找到Lighting→settings,然后拖到Inspector那边

<img src="/UnityStudy/images/Unity/e46804d6-50a6-40c1-b4bc-68b1c85bd183.png" title="" alt="e46804d6-50a6-40c1-b4bc-68b1c85bd183" style="zoom:33%;">

重点关注Environment的三个数据



#### Envirement Reflections

我们回到Inspector，将Smooth拉到最大，我们可以看到，它反射了周围的图片，但这实际上是个<mark>假反射</mark>，我们新建一个Cube就放它旁边，但是我们看不到它反射的图案

<img src="/UnityStudy/images/Unity/084733e2-ce6f-4f13-95f4-ae0b82199c6b.png" title="" alt="084733e2-ce6f-4f13-95f4-ae0b82199c6b" style="zoom:50%;">



<img src="/UnityStudy/images/Unity/74234544-87cc-42ff-bf94-ad1d8c9fc9ca.png" title="" alt="74234544-87cc-42ff-bf94-ad1d8c9fc9ca" style="zoom:33%;">

我们把source调成Custom后它就完全不反射了，但是它下面就会出现一个

栏目，它允许我们塞一个假的Cubemap,作为反射

<img src="/UnityStudy/images/Unity/afd11a27-7f8c-4578-b5e3-e2e3efd27425.png" title="" alt="afd11a27-7f8c-4578-b5e3-e2e3efd27425" style="zoom:50%;">

，然后把它的Metallic,Smoothness都拉到满档，可以很明显的看出来它反射的是我们加进去的天空球的图案

所以我们可以得出一个结论，它反射都是假的，反射什么都取决于它的Envirement Reflections里的Source

而这个Resolution ，因为反射不需要太精细（分辨率不用那么高）。所以这个就会帮我们把它裁剪成128*128的图像贴上去

如果图片出现花花绿绿的样子时，我们可以在Compression那里改为Uncompression

Bounces就是模拟放射的次数



#### Envirement

这里的Skybox就是可以调节天空球

Sun Source就是太阳



#### Envirement Lighting（环境光）

将Source选为Color（纯色）

然后我们在通过调节Ambient Color，这时我们会发现我们环境里的物体发生了变换

<img title="" src="/UnityStudy/images/Unity/694cd8b4-8456-423a-b5bc-c933657e38b8.png" alt="694cd8b4-8456-423a-b5bc-c933657e38b8" style="zoom:25%;">

因为Ambient Color是场景的基底色，其它颜色都是在这个场景中叠加上去的，如果我的环境光设置了颜色，那么我们环境最暗的颜色就是这个颜色

如果我们的Source设置成了Gradient,他就会出现三层：天空，赤道，地面，可以分别对其进行设计

如果我们的Source设置成了Skybox,他就相当于是 环境对它照射

Ambient Mode是指以上所设置的色则，是及时弄到物体上，还是用Baked（烘培）的方式弄到物体上





<mark>Smoothness和Metallic的关系</mark>

把Sphere还原成正常反射，然后给他调成一个很纯很纯的颜色，再把Smoothness调到最大，然后滑动Metallic,观察。

所以我们可以得出一个结论，Metallic他是一个权重的调节器，拉到满档他就是反射球(skybox)，拉到零，他就是一个纯色球（envirement Linghting）

随着Smoothness的调小，图像会慢慢胡掉


