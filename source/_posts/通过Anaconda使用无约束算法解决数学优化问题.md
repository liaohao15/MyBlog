# 使用无约束算法解决数学优化问题

## 步骤一：创建并激活虚拟环境

我们已经下载了miniconda，我们直接通过Anaconda PowerShell Promt,创建一个名为“yuan”

的python3.9版本的虚拟环境，并激活

(1)创建虚拟环境

```python
conda create -n yuan python=3.9
```

(2)激活虚拟环境

```python
conda activate myenv
```

## 步骤二：通过VScode连接虚拟环境

（1）在Vscode打开存放虚拟环境的文件夹

<img src="file:///C:/Users/Lenovo/Pictures/Typedown/a120fc47-9d28-49f6-a755-cee501c1c1c6.png" title="" alt="a120fc47-9d28-49f6-a755-cee501c1c1c6" style="zoom:25%;">

（2）在VScode中选着我们虚拟环境的解释器

<img src="file:///C:/Users/Lenovo/Pictures/Typedown/92d4d33a-0fa1-42a5-b241-7a728b079c64.png" title="" alt="92d4d33a-0fa1-42a5-b241-7a728b079c64" style="zoom:25%;">

## 步骤三：分析我们要使用无约束算法解决的问题

![数学优化实验二的题目](C:\Users\Lenovo\Desktop\数学优化实验二的题目.png)

修改100为40，我们使用的是梯度下降法

### 使用梯度下降法解决这个无约束问题

#### （1）通过sympy工具包将函数数值化

通过在VScode中的终端输入以下代码，在虚拟环境下下载工具包

```
E:\miniconda3\envs\yuan\Scripts\pip install -i https://pypi.tuna.tsinghua.edu.cn/simple sympy
```

#### （2）将函数数值化（用代码来表示）

```python
import sympy as  sp#导入 sympy 工具包
x,y = sp.symbols('x1 y')
```

（3）调用sympy库里的diff方法分别对x1,x2求导

```python
#分别求出x1和x2的偏导
fx1 = sp.diff(f,x1)
fx2 = sp.diff(f,x2)
print("对x1求偏导{}".format(fx1))
print("对x2求偏导{}".format(fx2))
```

结果

![9b3dfa44-da94-4baa-8de7-93889cfea8ac](file:///C:/Users/Lenovo/Pictures/Typedown/9b3dfa44-da94-4baa-8de7-93889cfea8ac.png)

#### （3）使用sp.lambdify将上面求的偏导转化为偏导数值

```python
#lanbdify(输入变量,输出内容,计算后端),计算后端是来加快运算的
result1 =  sp.lambdify((x1, x2), (fx1, fx2), 'numpy')
```

#### （4）使用梯度法解决无约束问题

##### 1.初始化：

```python
#1.初始化初始点
x = np.array([0.0, 0.0])
#2.初始化学习率
alpha = 0.0008
#3.初始化最大迭代次数
maxIter = 20000
#4.初始化收敛阀值
epsilon = 1e-6
#5.初始化迭代的参数
history = [x.copy()]
```

##### 2.迭代参数

```python
#           =========        迭代参数      =======
for i in range(maxIter):
    #传入x1、x2当前值，得到两个偏导的具体数值
    dfDx1,dfDx2 = result1(x[0],x[1])
    #组合成梯度向量
    grad = np.array([dfDx1, dfDx2])
   #按梯度下降公式（新参数 = 旧参数 - 学习率×梯度）更新参数
    xNew = x - alpha * grad
# 记录新参数
    history.append(xNew.copy())
#判断是否收敛：参数变化量的“长度小于阀值epsilon”
    if np.linalg.norm(xNew - x) < epsilon:
        print("迭代{}次后收敛！".format(i+1))
        break

#更新当前参数，进入下一轮循环
    x = xNew

else:
    #诺循环跑满我们最大迭代次数maxIter，任未收敛，我们需要提示然后修改
    print("\n已达到最大迭代次数{},未收敛".format(maxIter))

#                            ========     输出结果    ========
#先将目标函数f转成数值函数（方便计算最小函数值）
fTarget = sp.lambdify((x1,x2),f,'numpy')
#带入最优参数计算
miniResult = fTarget(x[0],x[1])
```

使用for循环，最多循环maxIter次

每次循环时“计算梯度，沿梯度反方向更新参数”：

- 传入当前参数，得到两个偏导数数值，然后组成梯度向量（函数值增长最快的方向）

- 按公式 `xNew = x - alpha × grad`更新参数

- 把新参数 `xNew` 复制后存入 `history`

- **收敛判断（终止循环的关键）**：

使用np.linalg.norm(xNew - x)衡量大小

若差异 < `epsilon`（收敛阀值），循环终止

- 未收敛处理

告知我们达到最大迭代次数，还没有收敛，需要修改最大迭代次数

#### （5）输出最终结果

```python
    #先将目标函数f转成数值函数（方便计算最小函数值）
    fTarget = sp.lambdify((x1,x2),f,'numpy')
    #带入最优参数计算
    miniResult = fTarget(x[0],x[1])
    #打印结果
print("最优参数：x1 ={:.6f},x2={:.6f}".format(x[0],x[1]))
print("最小函数值：f(x)={:.6f}".format(miniResult))
```

最小函数值求解：

<img title="" src="file:///C:/Users/Lenovo/Documents/Tencent%20Files/3526250586/nt_qq/nt_data/Pic/2025-11/Ori/20d5c777180d4b6c61faa5e8aac1bccc.jpeg" alt="20d5c777180d4b6c61faa5e8aac1bccc" style="zoom:25%;">

然后我们得到结果：

![db628165-d563-4caa-9bb8-5b4a82993331](file:///C:/Users/Lenovo/Pictures/Typedown/db628165-d563-4caa-9bb8-5b4a82993331.png)

### 对结果进行可视化处理

安装python绘图软件matplotlib

```python
E:\miniconda3\envs\yuan\Scripts\pip install -i https://pypi.tuna.tsinghua.edu.cn/simple matplotlib

```

然后直接让人工智能帮我们生成目标函数值随迭代次数变化的曲线，直观展示迭代过程中函数值的下降趋势

```python
#                          ============      结果可视化（迭代次数+函数值变化）       ================
import matplotlib.pyplot as plt

# 把记录的参数转成数组
history = np.array(history)
# 计算每次迭代对应的目标函数值（核心：关联迭代次数和函数值）
iter_func_values = [fTarget(point[0], point[1]) for point in history]
# 生成迭代次数数组（从0次到最终迭代次数，一一对应函数值）
iterations = np.arange(len(iter_func_values))  # 例如：迭代1000次 → [0,1,2,...,1000]

# 创建绘图画布
plt.figure(figsize=(10, 6))

# 绘制「迭代次数 vs 目标函数值」曲线（蓝色实线，清晰展示下降过程）
plt.plot(iterations, iter_func_values, 'b-', linewidth=1.2, label='目标函数值')

# 标注关键节点（初始点、最终点、理论最小值）
plt.scatter(iterations[0], iter_func_values[0], color='red', s=80, label='初始点（迭代0次）', zorder=5)
plt.scatter(iterations[-1], iter_func_values[-1], color='green', s=80, label=f'最终点（迭代{iterations[-1]}次）', zorder=5)
plt.axhline(y=0.0, color='orange', linestyle='--', linewidth=1.0, label='理论最小函数值（0.0）')

# 标注最终结果（在最终点旁添加文字说明）
plt.annotate(f'最终函数值: {iter_func_values[-1]:.6f}\n总迭代次数: {iterations[-1]}',
             xy=(iterations[-1], iter_func_values[-1]),
             xytext=(iterations[-1]*0.7, iter_func_values[-1]*1.5),  # 文字位置（避免遮挡）
             arrowprops=dict(arrowstyle='->', color='red'),  # 红色箭头指向最终点
             fontsize=10)

# 图形美化
plt.xlabel('迭代次数', fontsize=12)
plt.ylabel('目标函数值 f(x)', fontsize=12)
plt.title('梯度下降：目标函数值随迭代次数变化', fontsize=14)
plt.legend(fontsize=10)
plt.grid(True, alpha=0.3)

# 可选：开启y轴对数坐标（函数值下降幅度大时，更清晰看到后期收敛过程）
# plt.yscale('log')

plt.tight_layout()
plt.show()
```

结果为：

![8de73ff4-73cb-4340-8b4c-bf06e9557e3f](file:///C:/Users/Lenovo/Pictures/Typedown/8de73ff4-73cb-4340-8b4c-bf06e9557e3f.png)

## 完整代码如下：

```python
#导入 sympy 工具包
import sympy as  sp
#导入 numpy 工具包
import numpy as np

#定义两个变量
x1,x2 = sp.symbols('x1 x2')
#定义函数
f =40 * ((x1**2 - x2)**2) + ((x1-1)**2)
#分别求出x1和x2的偏导
fx1 = sp.diff(f,x1)
fx2 = sp.diff(f,x2)
print("对x1求偏导{}".format(fx1))
print("对x2求偏导{}".format(fx2))

#使用diff求出的结果是符号表达式，要通过sp.lambdify转化为偏导数值（返回一个二元组，对应两个偏导数）
#lanbdify(输入变量,输出内容,计算后端),计算后端是来加快运算的
result1 =  sp.lambdify((x1, x2), (fx1, fx2), 'numpy')

#                                             =========     初始化 =========
#1.初始化初始点
x = np.array([0.0, 0.0])
#2.初始化学习率
alpha = 0.0008
#3.初始化最大迭代次数
maxIter = 20000
#4.初始化收敛阀值
epsilon = 1e-6
#5.初始化迭代的参数
history = [x.copy()]

#                                      =========        迭代参数      =======
for i in range(maxIter):
    #传入x1、x2当前值，得到两个偏导的具体数值
    dfDx1,dfDx2 = result1(x[0],x[1])
    #组合成梯度向量
    grad = np.array([dfDx1, dfDx2])
   #按梯度下降公式（新参数 = 旧参数 - 学习率×梯度）更新参数
    xNew = x - alpha * grad
# 记录新参数
    history.append(xNew.copy())
#判断是否收敛：参数变化量的“长度小于阀值epsilon”
    if np.linalg.norm(xNew - x) < epsilon:
        print("迭代{}次后收敛！".format(i+1))
        break

#更新当前参数，进入下一轮循环
    x = xNew

else:
    #诺循环跑满我们最大迭代次数maxIter，任未收敛，我们需要提示然后修改
    print("\n已达到最大迭代次数{},未收敛".format(maxIter))

#                                        ========     输出结果    ========
#先将目标函数f转成数值函数（方便计算最小函数值）
fTarget = sp.lambdify((x1,x2),f,'numpy')
#带入最优参数计算
miniResult = fTarget(x[0],x[1])

#打印结果
print("最优参数：x1 ={:.6f},x2={:.6f}".format(x[0],x[1]))
print("最小函数值：f(x)={:.6f}".format(miniResult))
print("理论最优参数：x1 = 1.0,x2 =1.0,理论最小函数值：0.0")

#                          ============      结果可视化       ================
import matplotlib.pyplot as plt
# 把记录的参数转成数组
history = np.array(history)
# 计算每次迭代对应的目标函数值（核心：关联迭代次数和函数值）
iter_func_values = [fTarget(point[0], point[1]) for point in history]
# 生成迭代次数数组（从0次到最终迭代次数，一一对应函数值）
iterations = np.arange(len(iter_func_values))  # 例如：迭代1000次 → [0,1,2,...,1000]

# 创建绘图画布
plt.figure(figsize=(10, 6))

# 绘制「迭代次数 vs 目标函数值」曲线（蓝色实线，清晰展示下降过程）
plt.plot(iterations, iter_func_values, 'b-', linewidth=1.2, label='目标函数值')

# 标注关键节点（初始点、最终点、理论最小值）
plt.scatter(iterations[0], iter_func_values[0], color='red', s=80, label='初始点（迭代0次）', zorder=5)
plt.scatter(iterations[-1], iter_func_values[-1], color='green', s=80, label=f'最终点（迭代{iterations[-1]}次）', zorder=5)
plt.axhline(y=0.0, color='orange', linestyle='--', linewidth=1.0, label='理论最小函数值（0.0）')

# 标注最终结果（在最终点旁添加文字说明）
plt.annotate(f'最终函数值: {iter_func_values[-1]:.6f}\n总迭代次数: {iterations[-1]}',
             xy=(iterations[-1], iter_func_values[-1]),
             xytext=(iterations[-1]*0.7, iter_func_values[-1]*1.5),  # 文字位置（避免遮挡）
             arrowprops=dict(arrowstyle='->', color='red'),  # 红色箭头指向最终点
             fontsize=10)

# 图形美化
plt.xlabel('迭代次数', fontsize=12)
plt.ylabel('目标函数值 f(x)', fontsize=12)
plt.title('梯度下降：目标函数值随迭代次数变化', fontsize=14)
plt.legend(fontsize=10)
plt.grid(True, alpha=0.3)
plt.tight_layout()
plt.show()



















```
