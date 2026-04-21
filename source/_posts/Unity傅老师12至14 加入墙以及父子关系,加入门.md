---
title: Unity傅老师12至14 加入墙以及父子关系,加入门
date: 2025-10-10
permalink: /Unity/Unity傅老师12至14 加入墙以及父子关系,加入门/
---


add wall



首先讲的是

在树状列里可以（通过拖拽的方式）设置父子关系

然后我们如果要用木箱把我们的Unitychan包围起来，我们就要用到这个父子关系：

创建一个空白文件，把三个木箱物体，放到这里面充当儿子，我们就只要复制它的父亲就行了

但是这样就会出现一个问题，就是会有很多物体复制，会造成内存占用过多

如何来解决这个问题，我们可以仿照Prefabs，做成预制物体：直接将他拖进我们的Assert



但是当我们搭建楼梯时，因为我们这两个物体的X轴相同，系统不知道谁在前面于是就会出现fight的情况，这种情况需要移动一点点其中之一的物体就行，可以同过右边的参数栏进行细微调节（.0001）

![62a113e8-fd27-45c1-86c7-1284fa4341ee](/UnityStudy/images/Unity/62a113e8-fd27-45c1-86c7-1284fa4341ee.png)



如果就得楼梯比较抖![9cc2f65d-2121-4d58-92cd-acb491b885c3](/UnityStudy/images/Unity/9cc2f65d-2121-4d58-92cd-acb491b885c3.png)

可以进入Center模式进行拉伸

但是这不是个好的做法，因为存在非均匀的旋转，两个物体，一个是父类，一个是子类，如果只是拉伸子类那没什么问题，但如果拉伸父类，子类也会跟着变；如果子类旋转那么，他就会歪掉（好像2021年的修复了）

由于要给大门上色，我又去搜了几个网站

1.Poly Haven：网址为https://polyhaven.com/。该网站资源全部免费，采用 CC0 许可，无版权限制。提供超高清的 PBR 贴图、HDRI 贴图以及 3D 模型等资源，分辨率可达 8K 以上，适合高端渲染和游戏开发等场景。

2.AmbientCG：网址为https://ambientcg.com/。100% 免费，同样基于 CC0 许可。主要提供 PBR 贴图、HDRI 贴图和 3D 资源，包含法线贴图、AO 贴图、粗糙度贴图等，分辨率可达 8K，适用于 Three.js、Blender、Unreal Engine 等软件。

3.3DTextures：网址为[https://3dtextures.me/](https://3dtextures.me/)。提供免费的无缝 PBR 贴图，如地面、木材、石头、金属、玻璃、皮革等材质的贴图，支持 1K-4K 分辨率，采用 CC0 许可，可商用。

4.ShareTextures：网址为https://www.sharetextures.com/。该网站的资源 100% 免费，基于 CC0 许可，主要提供建筑材质的 PBR 贴图，如地砖、木材、混凝土等，适用于建筑可视化和游戏开发。

5.Texture Ninja：网址为https://www.textureninja.com/。提供真实照片贴图，如木材、布料、地面等，也有无缝贴图，适合 Blender、Unity、Three.js 等软件，免费但需要注册。

弄完大门后

<img src="/UnityStudy/images/Unity/f7bab839-250b-4991-b8c6-a5061368acb8.png" title="" alt="f7bab839-250b-4991-b8c6-a5061368acb8" style="zoom:50%;">

我们就要写程序码编辑这个大门让他自己升上去
