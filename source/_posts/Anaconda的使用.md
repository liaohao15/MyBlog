# Anaconde的使用

## 下载miniAnaconda

https://docs.conda.io/en/latest/miniconda.html

### (1)勾选自己配置路径

### (2)打开Anaconda PowerShell Promt

### (3)创建新环境

```python
conda create -n myenv python=3.9
```

### （4）激活环境（也可在VScode里激活）

```python
conda activate myenv
```

### (5)安装需要的工具包(也可在VScode里激活)

```python
conda install numpy pandas
```

这里通常要用到国内镜像源来加速下载





## 下载visual studio code

[Visual Studio Code - The open source AI code editor](https://code.visualstudio.com/)

### （1）与我们搭建的环境进行连接

首先要先打开我们的虚拟环境的文件交通常在我们下载的Anaconda里面

然后

![b601821c-d0c4-4536-bf6f-5353d4ff7a40](file:///C:/Users/Lenovo/Pictures/Typedown/b601821c-d0c4-4536-bf6f-5353d4ff7a40.png)

点击右下交的这个位置，对我们的虚拟环境进行选择



### （2）选着完解释器（虚拟环境搭建的python）之后就要将需要的功能包导入到我们的虚拟环境中

![05bfac2e-b975-49de-adaf-918a439a7175](file:///C:/Users/Lenovo/Pictures/Typedown/05bfac2e-b975-49de-adaf-918a439a7175.png)

```python
pip install -i https://pypi.tuna.tsinghua.edu.cn/simple sympy
```

通过在vscode中的终端输入以上指令，等待安装就可以了

#### 注：如果这样安装他会安装到系统的全局变量`（C:\Users\Lenovo\AppData\Roaming\Python\Python311\`）

所一我们得改一下

```python
E:\miniconda3\envs\myenv\Scripts\pip install -i https://pypi.tuna.tsinghua.edu.cn/simple sympy
```

### (3)接下来就是解决简单的二元函数求偏导问题

![55274a86-922d-4656-a593-89c41c7928c8](file:///C:/Users/Lenovo/Pictures/Typedown/55274a86-922d-4656-a593-89c41c7928c8.png)

我们可以先利用symbols()定义变量

```python
x,y = symbols('x y')
```



然后我们在构造出函数f

```python
f = f = x**2*y+3*y**3
```

最后利用diff()求偏导并打应

```python
fx = diff(f,x)
fy = diff(f,y)
print("对x求偏导{}".format(fx))
print("对y求偏导{}".format(fy))
```



### （4）安装cvxpy工具包，解决凸优化问题

首先，先激活虚拟环境，然后在vscode的终端下载cvxpy功能包

```python
E:\miniconda3\envs\myenv\Scripts\pip install -i https://pypi.tuna.tsinghua.edu.cn/simple cvxpy
```

然后分析问题

![3c36e269-d5f6-4cbc-8516-07d4a2d17de9](file:///C:/Users/Lenovo/Pictures/Typedown/3c36e269-d5f6-4cbc-8516-07d4a2d17de9.png)

![74d3704077e4c57034e9ef81824a54a8](file:///C:/Users/Lenovo/Documents/Tencent%20Files/3526250586/nt_qq/nt_data/Pic/2025-11/Ori/74d3704077e4c57034e9ef81824a54a8.jpeg)

在然后是用cvxpy转化为代码

（1）导入cvxpy库

```python
import cvxpy as cp
```

(2)通过Variable()  (变化的)定义变量

```python
x = cp.Variable()
y = cp.Variable()
```

（3）通过objective定义目标函数

```python
objective = cp.Maximize(3*x + 5*y)
```

(4)通过constraints定义约束条件

```python
   constraints =[
     2 * x + y <= 10,   
    x + 3 * y <= 15,   
    x + 3y ≤ 15,
    x >= 0,           
    y >= 0     
   ]
```

(5)构建优化问题,并用





![7686ba16-e8dc-4d79-9b63-6bedd0ded70d](file:///C:/Users/Lenovo/Pictures/Typedown/7686ba16-e8dc-4d79-9b63-6bedd0ded70d.png)
