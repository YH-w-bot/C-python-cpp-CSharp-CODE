# C 语言基础练习

大一大二阶段学 C 语言时的练习代码，从 Hello World 开始逐节课往后推。每个文件对应一个知识点，代码里保留了当时的注释笔记。

## 文件说明

### 入门与输出

| 文件 | 知识点 | 说明 |
| --- | --- | --- |
| `Hello world.c` | 第一个程序 | 最简 `printf` 输出 |
| `test3.c` | 输出 | 同上最简版，无 `system("pause")` |
| `test.c` | 输出 + 防止闪退 | 中英文输出，`system("pause")` 用法 |
| `project.c` | 输出 + 防止闪退 | 与 `test.c` 内容一致，含 VS 注释快捷键笔记 |
| `ceshi.c` | 输出 | 随手测试用 |

### 变量与宏

| 文件 | 知识点 | 说明 |
| --- | --- | --- |
| `bianliang.c` | 变量作用域、`static` | 普通局部变量每次重新创建；加 `static` 后值保留，输出 2~11 |
| `define.c` | 宏定义 | `#define MAX 1000` 文本替换 |
| `define2.c` | 带参宏 | `#define ADD(X,Y) ((X)+(Y))`，演示 `4*ADD(2,3)` 的优先级陷阱 |

### 分支与循环

| 文件 | 知识点 | 说明 |
| --- | --- | --- |
| `xuanzeyuju.c` | `if / else` | 输入 1 或 0 走不同分支 |
| `xunhuan.c` | `while` 循环 | 循环 30000 次并计数 |
| `xunhuan-while.c` | `while` + 数组 | 用循环遍历并打印数组元素 |

### 数组、字符串与函数

| 文件 | 知识点 | 说明 |
| --- | --- | --- |
| `shuzu.c` | 数组定义与访问 | `int arr[10]` 、`char ch[5]` 下标取值 |
| `qiuzifuchangdu.c` | `strlen`、`\0` | 字符数组末尾不加 `\0` 时长度是随机值 |
| `he.c` | 函数定义与调用 + `scanf` | 自定义 `add(x, y)` 实现两数相加 |
| `test2.c` | 函数调用 | 同上，参数写成常量 5 和 3 |
| `hanshushuzu.c` | `scanf` 输入求和 | 名字叫函数数组，实际内容是输入两个数直接相加 |
| `liangshuqiuhe-test5.c` | 输入输出求和 | 含 `_CRT_SECURE_NO_WARNINGS`，解决 VS 的 scanf 报错 |
| `maopao.c` | 冒泡排序 | 双重 `for` 循环 + `temp` 交换，从小到大排序 |
| `jishu.c` | 整数运算 | 输入起止时间，算出间隔多少小时多少分钟（名字叫 jishu，实际是时间差） |

## 怎么跑

Windows + GCC（MinGW）环境下：

```bash
# 编译
gcc maopao.c -o maopao

# 运行
./maopao
```

用 Visual Studio 的话直接新建空项目把 `.c` 文件加进去就能编译。

> 源文件当初是逐个建的，命名比较随意（`test.c`、`test2.c`…），文件名和实际知识点不一定对得上，具体看上面表格。
