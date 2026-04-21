---
title: Unity傅老师10至11 加入地板
date: 2025-10-10
permalink: /Unity/Unity傅老师10至11 加入地板/
---

添加地板

选中本关，点击创建，点击Plan，然后我们去网站：textures.com



注意将normal map 加入的时候要把他的Texture Type更改为Normal map,不然他会报错，因为Unity它自己预设为Dfault，它用dfault读取彩色，他会把0~255转码成0~+1之间的浮点数

Albedo: 原帖图

Normal Map：现实化（崎岖感）

occlusion：添加阴影

height：视觉上的升降

![093ed5a4-ba44-4099-93c3-c3865c06c112](/UnityStudy/images/Unity/093ed5a4-ba44-4099-93c3-c3865c06c112.png)

我们发现这里的Metallic和Smoothness在一个项目里我们从网上下载的Roughness（粗糙度），是放这个位置，但是还不能直接用，

我们把Roughness贴图拖进软件GIMP，点击颜色（color）然后选择（Invert）反相；

然后记住圈住的数字

![a9ac52b8-623a-4151-bcb6-703cf1925fad](/UnityStudy/images/Unity/a9ac52b8-623a-4151-bcb6-703cf1925fad.png)

然后我们点击File，新建一个

![85dcd4ad-1ea8-4f83-a416-48fbc605993d](/UnityStudy/images/Unity/85dcd4ad-1ea8-4f83-a416-48fbc605993d.png)

我们要把我们目标的Roughness做成一个Alpa通道

ctrl+c 复制

然后我们回到

![e81193cc-7cac-4fb3-a115-a4ba9cb0a92e](/UnityStudy/images/Unity/e81193cc-7cac-4fb3-a115-a4ba9cb0a92e.png)

右击我们背景，添加图层蒙版

![a84cca96-ebe8-47a5-9e6e-d47c714762cb](/UnityStudy/images/Unity/a84cca96-ebe8-47a5-9e6e-d47c714762cb.png)

然后在把我们修改好的图片复制过来

![fb211fdb-5974-414f-a962-0bfb288eca0b](/UnityStudy/images/Unity/fb211fdb-5974-414f-a962-0bfb288eca0b.png)

然后再右键背景

![fb3c392d-53e5-4128-b2b1-3a681da053fb](/UnityStudy/images/Unity/fb3c392d-53e5-4128-b2b1-3a681da053fb.png)

选择固定图层或蒙版，这个就是我们需要的Alpha图片，然后我们要导出来（以png）的形式，但是我的导出键有问题，于是我是以以下的形式保存的，但是报错了



![20d850f6-209c-4561-aa95-6463d48568f0](/UnityStudy/images/Unity/20d850f6-209c-4561-aa95-6463d48568f0.png)

我们跟着他的引导，就进入导出界面了。但是要等一下，等他加载一下就可以拖进Unity了

<img src="/UnityStudy/images/Unity/0a87515e-cdd0-4b7f-9878-d5ce9ab9b417.png" title="" alt="0a87515e-cdd0-4b7f-9878-d5ce9ab9b417" style="zoom:25%;">

切换到右边就会去编辑它的Metallic,左边就会去编辑它的色泽(原来图层)

如果Smoothness还不够，我们可以点击他的color,找到亮度对比，进行调节

然后在调节scale和Tiling扩充地板





加入人物

进入AssetStore

<img title="" src="file:///UnityStudy/images/Unity/aff54bc7-8cd0-4f03-b521-febf6aa46ded.png" alt="aff54bc7-8cd0-4f03-b521-febf6aa46ded" style="zoom:33%;">

选择相应的人物，然后下载并应用
