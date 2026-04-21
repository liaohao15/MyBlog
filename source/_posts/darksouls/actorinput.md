```
---
title: "Unity 人物移动系统：模块化输入框架（键盘+手柄）"
date: 2026-04-21
categories:
  - Unity开发
  - C#学习
tags:
  - 人物移动
  - 输入系统
  - 面向对象
---

# Unity 模块化人物输入系统
基于 **抽象基类 + 子类继承** 实现键盘/手柄双端控制，是动作游戏标准输入架构。

## 1. 抽象基类 BaseUserInput（核心通用逻辑）
```csharp
using UnityEngine;

// 抽象基类：封装所有输入方式的通用功能
public abstract class BaseUserInput : MonoBehaviour
{
    [Header("=== 移动信号 ===")]
    public float Dup;
    public float Dturn;
    public float TargetDup;
    public float TargetDturn;
    public float VelocityDup;
    public float VelocityDturn;

    [Header("=== 动作信号 ===")]
    public bool run;
    public bool defense;
    public bool jump;
    public bool roll;
    public bool attack;
    public bool lockon;

    [Header("=== 相机控制 ===")]
    public KeyCode KeyJup;
    public KeyCode KeyJdown;
    public KeyCode KeyJleft;
    public KeyCode KeyJright;
    public bool mouseEnable = true;
    public float mouseSensitivityX = 2f;
    public float mouseSensitivityY = 2f;

    [Header("=== 通用设置 ===")]
    public bool InputEnable = true;
    public float Jup;
    public float Jright;
    public float dL;
    public Vector3 dV;

    // 受保护变量：子类可访问
    protected bool Lastjump;
    protected bool Lastattack;

    // 方形转圆形移动
    public Vector2 SquareToCircle(Vector2 input)
    {
        Vector2 output = Vector2.zero;
        output.x = input.x * Mathf.Sqrt(1 - input.y * input.y / 2);
        output.y = input.y * Mathf.Sqrt(1 - input.x * input.x / 2);
        return output;
    }

    // 虚拟Update：子类可重写
    protected virtual void Update()
    {
        // 相机视角控制
        if (mouseEnable)
        {
            Jup = Input.GetAxis("Mouse Y") * mouseSensitivityY;
            Jright = Input.GetAxis("Mouse X") * mouseSensitivityX;
        }
        else
        {
            Jup = (Input.GetKey(KeyJup) ? 1 : 0) - (Input.GetKey(KeyJdown) ? 1 : 0);
            Jright = (Input.GetKey(KeyJright) ? 1 : 0) - (Input.GetKey(KeyJleft) ? 1 : 0);
        }
    }
}
```

## 基类 BaseUserInput

### (1) 创建原由：

        因为我们的这个输入方式做了两套，如果使用这个基类，能够重复使用相同的代码，所以我们把通用代码全部抽出来，做成一个模板父类。

### (2)解决方形移动中对角移动是上下左右移动方向的1.4倍

        这里我们是把正方形输入范围映射成圆形：用另一个轴的值，来削弱让斜着走的时候自动减速。得到的x,y值约等于0.707,他们的平方和等于1。

### (3)update父子类冲突

        造成原因：父类和子类都有一个update()，如果都直接这样写的话，我们的unity就会蒙圈，他不知到先跑哪一个，结局大概是，两边的代码都不生效

        解决办法：

父类:protected virtual void update()

子类:protect override void update(){

base.Update(); ....}

protected :只有子类能调用，外部脚本碰不到

virtual:只允许子类重写我

ovrride:子类告诉unity，我要重写父类的update了

base.update():先跑父类再跑子类



## 键盘输入类 KeyboardInput（WASD 控制）

```csharp
using UnityEngine;

public class KeyboardInput : BaseUserInput
{
    [Header("=== 键盘按键 ===")]
    public KeyCode KeyUp = KeyCode.W;
    public KeyCode KeyDown = KeyCode.S;
    public KeyCode KeyLeft = KeyCode.A;
    public KeyCode KeyRight = KeyCode.D;
    public KeyCode KeyA;
    public KeyCode KeyB;
    public KeyCode KeyC;

    protected override void Update()
    {
        base.Update();

        // 移动输入
        TargetDup = (Input.GetKey(KeyUp) ? 1 : 0) - (Input.GetKey(KeyDown) ? 1 : 0);
        TargetDturn = (Input.GetKey(KeyRight) ? 1 : 0) - (Input.GetKey(KeyLeft) ? 1 : 0);

        // 输入禁用
        if (!InputEnable) { TargetDup = 0; TargetDturn = 0; }

        // 平滑阻尼
        Dup = Mathf.SmoothDamp(Dup, TargetDup, ref VelocityDup, 0.1f);
        Dturn = Mathf.SmoothDamp(Dturn, TargetDturn, ref VelocityDturn, 0.1f);

        // 圆形移动
        Vector2 temp = SquareToCircle(new Vector2(Dturn, Dup));
        dL = Mathf.Sqrt(temp.y * temp.y + temp.x * temp.x);
        dV = temp.y * Vector3.forward + temp.x * Vector3.right;

        // 动作
        run = Input.GetKey(KeyA);

        // 跳跃单次触发
        bool newJump = Input.GetKey(KeyB);
        jump = newJump && newJump != Lastjump;
        Lastjump = newJump;

        // 攻击单次触发
        bool newAttack = Input.GetKey(KeyC);
        attack = newAttack && newAttack != Lastattack;
        Lastattack = newAttack;
    }
} && newAttack != lastAttack;
        lastAttack = newAttack;
    }
}
```

### (1) 按键定义

#### (1.1) imput.getkey()

        unity的这个方法，不认识字符串，它只认识keycode类型

#### (1.2)keycode

        是unity专门给键盘按键做的“官方枚举/编号”，它不是字符串，是unity内部定义好的的按键类型

        形式是：public keycode keyup = 'w';

keycode.w = 代表w键

#### (1.3)getbutton

        GetButton → 认的是我们在 Unity 设置里配置的轴名称

### (2)三元运算符

        格式：条件 ? 条件成立时的值 : 条件不成立时的值

        我们两用两个三元运算符的方法，来判断角色是往前还是往后，是往左还是往右

### (3)平滑移动

#### 使用原因：

         我们直接用三元运算符得到的targetdup/targetdtrun是瞬间跳变的，在实际运行中会突然开始突然停止，一卡一卡的，甚至角色抽搐

        因此我们使用：Mathf.smoothdamp(当前值，目标值，系统自动计算的过渡数度，必须加ref,平滑时间)

(4)单次触发跳跃

        常见的：我们设置一个按键为跳跃键后，如果一直按着，角色就会一直跳跃

        实现方式：通过引入两个bool变量 newjump 和lastjump。用newjump来记录是否按压跳跃键；用lastjump来记录当前的状态，用来和下一帧做对比。

        实现原理：只有当跳跃键按下，当前跳跃状态和上一帧的不同，才触发跳跃



## 手柄输入类 JoystickInput

```csharp
using UnityEngine;

public class JoystickInput : BaseUserInput
{
    [Header("=== 手柄设置 ===")]
    public string axisX = "axisX";
    public string axisY = "axisY";
    public string btnA = "btn0";
    public string btnB = "btn1";
    public string btnC = "btn2";

    public MyButton buttonA = new MyButton();
    public MyButton buttonB = new MyButton();
    public MyButton buttonC = new MyButton();

    protected override void Update()
    {
        base.Update();

        // 更新按键
        buttonA.Tick(Input.GetButton(btnA));
        buttonB.Tick(Input.GetButton(btnB));
        buttonC.Tick(Input.GetButton(btnC));

        // 移动
        TargetDup = Input.GetAxis(axisY);
        TargetDturn = Input.GetAxis(axisX);
        if (!InputEnable) { TargetDup = 0; TargetDturn = 0; }

        Dup = Mathf.SmoothDamp(Dup, TargetDup, ref VelocityDup, 0.1f);
        Dturn = Mathf.SmoothDamp(Dturn, TargetDturn, ref VelocityDturn, 0.1f);

        Vector2 temp = SquareToCircle(new Vector2(Dturn, Dup));
        dL = Mathf.Sqrt(temp.y * temp.y + temp.x * temp.x);
        dV = temp.y * Vector3.forward + temp.x * Vector3.right;

        // 动作
        run = buttonA.IsPressing;
        jump = buttonB.OnPressed;
        attack = buttonC.OnPressed;
    }
}

// 自定义按键类
public class MyButton
{
    public bool IsPressing;
    public bool OnPressed;
    public bool OnReleased;
    public bool IsExtending;
    public bool IsDelaying;

    public void Tick(bool value)
    {
        OnPressed = !IsPressing && value;
        IsPressing = value;
        OnReleased = IsPressing && !value;
    }
}IsPressing = value;
        OnReleased = IsPressing && !value;
    }
}
```

(1)原因

        手柄不是按键getkey，而是轴输入getaxis，需要单独处理

(2)轴输入使用 Input.getaxis()

        手柄摇杆是滑动条，使用这个方法能够读取这个连续的滑动值

(3)自定义按键类

        手柄需要区分 短按/长按/释放,这些需要自己封装按键状态
