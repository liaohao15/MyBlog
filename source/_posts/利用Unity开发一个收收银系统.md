# 利用Unity开发一个收收银系统(策略模式)



## 想法：

我们想一想有那些东西：

收银机、货币、收银员、扫描器，基本有这些东西

那这些东西的作用有哪些

（1）扫描机：

功能一：识别货物，并把货物的信息传给收银机（信息：物品名，价格）

//功能二：识别二维码时，

（2）收银机：

功能一：接受到扫描机传来的信息，绘制成一个账单（1）（包含各个物品的名称和价格以及总价格）

功能二：接收输入金额，和应支付金额进行减法，输出应退还金额，绘制成账单（2）（在账单（1）的基础上加上收取金额、应退还金额、日期），传给打印机

功能三：将账单（2）保存在账单记录里

（2）收银员要全程监管，输入收取金额到收银台上

/**并在次使用扫描机，扫描收付款*/*

## 实现：

### 功能实现：

#### （1）扫描物体→实时更新账单

        用ProductDate类封装商品信息，扫描时通过GetComponent<ProductDate()>,直接获取完整的数据。（数据对象模式）

        扫描后，ScnnerController(被观察者)，触发商品添加事件，（观察者）账单UI自动更新列表和总价（观察者模式）

        ScannerController只负责“射线检测+触发商品添加事件”（单一职责模式）



#### （2）收取金钱→找零

#### （3）贮存账单并积累积分（10元计为1积分）







### 不显示中文

通过Window→TextMeshPro→Font Assets Creator,进入界面然后将我们从电脑自带的字体（C:\Windows\Fonts）复制下来

![中文设置](E:\Myblog\source\UnityStudy\images\Unity银行系统\中文设置.png)

就可以了，如果不显示，可能需要重新进



### 文件夹Scripts（存代码）

#### Core(核心脚本)

##### 逻辑脚本

###### （1） GameManager.cs

创建：Assets→Create→C# Script手动创建

用法：然后将它挂在GameManager物体上，然后分别在左边的Hierarchy(树状表)，将ProductListTex、TotalPriceText、StatusText分别拖进GameManager相应的地方

![GameManagr捆绑ProductListTex、TotalPriceText、StatusText](E:\Myblog\source\UnityStudy\images\Unity银行系统\GameManagr捆绑ProductListTex、TotalPriceText、StatusText.png)

作用：全局状态管理：启动时加载Data/Config.json，初始化积分规则、提供全局访问接口





###### （2）ScannerController.cs

创建：Assets→Create→C# Script手动创建

用法：然后将它挂在Scanner物体上

作用：扫描逻辑：控制射线检测商品 / 二维码，计算商品总价

![Scanner捆绑ProductListTex、TotalPriceText、StatusText](E:\Myblog\source\UnityStudy\images\Unity银行系统\Scanner捆绑ProductListTex、TotalPriceText、StatusText.png)

这里设置射线的颜色，并将扫描的信息传给将ProductListTex、TotalPriceText、StatusText



注意点：<mark>扫描不到商品</mark>：需给商品加Collider、设Product层



###### （3）ProductData.cs

创建：Assets→Create→C# Script手动创建

用法：然后将它挂在品预制体（如Cola.prefab）上

作用：存储商品数据：商品名、价格

![34969672-3d9f-42f7-8d53-a471a50e388b](file:///C:/Users/Lenovo/Pictures/Typedown/34969672-3d9f-42f7-8d53-a471a50e388b.png)

将脚本挂号后，我们就可以输入预制物体的信息了



##### UI交互脚本（解决界面显示与用户操作）



##### 数据管理脚本（解决 “账单 / 积分持久化”）



##### 工具脚本（解决 “代码解耦与复用”)

###### (1)ICommand.cs

创建：自己手动创建

作用：定义命令模式接口：统一Execute()方法，规范支付、退款等命令

（2）PayCommad.cs

创建：自己手动创建

作用：实现支付命令：调用ScannerController计算找零、BillStorage保存账单



### 文件夹Prefabs（存复制物）

#### ProductPrefabs（商品预制体）

各种商品

创建：直接在场景中创建Cube，添加ProductData（需要有：ProductData（含基本信息）、BoxCollider（勾选Is Trigger））

#### UIPrefabs（UI 预制体）

##### PaymentInput

第一个是自己创建的

包含子物体：

- PaymentInput（输入框）

- PayButton(按钮)

- ChangeText(找零)

用来实现收取收取金额，退还多余金额 

<mark>注意：</mark>它的父类（Canvas）的Render Mode要用Screen Space-overlay



#### ScannerPrefab（扫描器预制体）

##### (1)Scanner

需要挂载ScannerController.cs、LineRender(扫描线)

![扫描器的设置](E:\Myblog\source\UnityStudy\images\Unity银行系统\扫描器的设置.png)

扫描线方向错了，不要去改代码，直接转动物体就行



### 文件夹Scenes（存场景）



### 文件夹Resources（存资源）

#### Fonts（字体资源）

##### (1)my_SDF

用来添加本系统需要使用到的字符



#### Sprites（图片资源）

#### Audio（音频资源）



### 文件夹Models(模型)



### 文件夹Data(数据)



#### BillData（账单数据文件）

#### Config（配置文件）

### 物体GameManager（管理全局逻辑）

创建：Hierarchy→Create Empty，命名为GameManager

作用：主要的是管理场景状态



### 物体Cashier（存放所有界面）

##### Canvas（账单面板）

创建：Hierarchy→Create Empty，命名为Canvas

子物体：

###### ProductLisText（显示商品列表）

创建:选中Canvas,UI→TextMeshPro - Text创建，命名为ProductLisText

###### TotalPriceText(显示总价)

创建:同上

###### StatusTest（显示是否扫描到）

创建：同上



这样能避免 UI 层级混乱。



##### UIPaymentPanel（支付面板）

###### PaymentInput(输入框)

它搭载了PayButton(确认输入按钮)

ChangeText(找零)





##### UIPointsPanel（积分面板）

### 物体Objects（存放收银机、商品等实体）

##### CashierMachine（收银机主体）



##### Scanner（扫描器）


