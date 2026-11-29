# 132 字符串与string.h

> **解决**：C 没有 string 类型——字符串就是末尾带 `\0` 的 char 数组；这一册立住 `\0` 哨兵机制、四种写法一个陷阱，以及 `string.h` 四函数（strlen/strcmp/strcat/strcpy）的判据与风险。  
> **范围**：`\0` 哨兵与四种字符串写法 · `sizeof` 与 `strlen` 的口径差 · string.h 四函数 · 更安全的替代。  
> **口径**：C17；输出为本机实录（Windows x64 + GCC 16.2.0）；`str*` 函数行为以标准定义为准。  
> **更新**：2026-11-29  
> **本册导读** ── 必会三点：① 字符串就是末尾带 `\0` 的 char 数组，没 `\0` 会一路读下去 ② `sizeof` 量总格子（含 `\0`）、`strlen` 数有效字符——遍历用后者、分配用前者 ③ `strcpy`/`strcat` 不检查目标容量——越界写的头号来源 ｜ 跟做时长：约 1.5 小时 ｜ 前置：131（数组与越界）。  
> **标记**：★ = 必会节（啃透必会三点就能过）；○ = 拓展节（时间多再扫）。

## 目录

| 节 | 内容 |
|---|---|
| 132.1 | 字符串：以 `\0` 结尾的字符数组 ★ |
| 132.2 | string.h 四函数 ★ |
| 132.3 | 坑表 |
| 132.4 | 检查清单（自测 3 题 + 动手任务 1 件） |

---

## 132.1 字符串：以 `\0` 结尾的字符数组 ★

**定义**：C 没有 string 类型。`char s[] = "lily"` 就是 `{'l','i','l','y','\0'}` 的缩写——`\0` 是**哨兵**，告诉 `%s` 与所有 `str*` 函数"读到哪停"。

**四种写法与一个陷阱**（[code/132/str_demo.c](../code/132/str_demo.c)）：

```c
#include <stdio.h>
#include <string.h>

int main(void)
{
    char a[] = {'a', 'b', 'c', 'd', '\0'}; // 手写哨兵：没问题但麻烦
    char b[4] = {'t', 'o', 'm'};           // 指定长度须 > 字符个数：自动补 \0
    char c[] = {'j', 'a', 'c', 'k'};       // 没有 \0：危险
    char d[] = {"lucy"};                   // 没问题不推荐
    char e[] = "lily";                     // 最推荐

    printf("a=%s b=%s d=%s e=%s\n", a, b, d, e);
    printf("c=%s  <- 无 \\0, 输出连到内存中下一个 \\0 才停\n", c);

    char s[] = "How are you!";
    printf("sizeof s = %zu (含 \\0)\n", sizeof s);
    printf("strlen(s) = %zu (有效字符)\n", strlen(s));
    return 0;
}
```

**跟做**：`cd code/132` → `gcc -Wall str_demo.c -o str_demo.exe` → `.\str_demo.exe`。**预期输出（本机实录）**：

```text
a=abcd b=tom d=lucy e=lily
c=jacktom  <- 无 \0, 输出连到内存中下一个 \0 才停
sizeof s = 13 (含 \0)
strlen(s) = 12 (有效字符)
```

**三处必看的机制**：① `c` 打印出 **`jacktom`**——`%s` 只拿到起始地址、不知道终点，一路读到撞上 `b` 末尾的 `\0` 才停。**换编译器或换声明顺序，这里就是别的垃圾值**（141 §141.2 把这类错误归成六种成因）；② **`sizeof` 与 `strlen` 量的不是同一个东西**：`"How are you!"` 的 `sizeof` 是 **13**（含哨兵的总格子）、`strlen` 是 **12**（有效字符）——遍历的边界用 `strlen`，分配空间用 `sizeof`；③ `char b[4] = {'t','o','m'}` 长度大于字符数，编译器自动补 `\0`——但**长度等于字符数时就不补了**，这正是 `c` 出事的写法。

字符串的安全边界怎么丢的——`%s` 从首地址往后走，直到撞见 `\0`，撞不上就一路读过界：

![字符串哨兵与越界读](../images/132-01-字符串哨兵与越界读.svg)

**字符串三种形态其实是同一个结构的三种派生**：**一段连续字节 + 一个起始地址 + 元素宽度**，差别只在「元素是什么、叠了几层」——一维数组是「元素 = int」，二维数组是「元素 = 一行 int」，字符串是「元素 = char，末尾多一个 `\0`」：

![一种结构派生的三种形态：一维、二维与字符数组](../images/132-02-三种形态派生关系.svg)

**试一试**：① 把 `char c[] = {'j','a','c','k'};` 改成 `char c[] = "jack";` 再跑，`c=jack` 干净收尾——一个字符的差别；② 用 `printf("%zu\n", sizeof c);` 分别量两种写法的 `c`，看 4 与 5 的差别。

## 132.2 string.h 四函数 ★

**四个函数一句话**：`strlen` 数有效字符、`strcmp` 比内容、`strcat` 拼尾巴、`strcpy` 全覆盖——**后两个都改第一个参数指向的那块内存**。

**完整示例**（[code/132/strfunc_demo.c](../code/132/strfunc_demo.c)）：

```c
#include <stdio.h>
#include <string.h>

int main(void)
{
    char buf[20] = "hello";
    char src[] = "world";

    // strlen：有效字符个数，忽略 \0
    printf("strlen(\"%s\") = %zu\n", buf, strlen(buf));

    // strcmp：返回 0 说明内容一致
    printf("strcmp(buf, \"hello\") = %d\n", strcmp(buf, "hello"));
    printf("strcmp(buf, \"world\") = %d\n", strcmp(buf, "world"));

    // strcat：把 src 拼接到 buf 尾部（受影响的是 buf）
    strcat(buf, " ");
    strcat(buf, src);
    printf("strcat 后: %s\n", buf);

    // strcpy：用 src 覆盖 buf（受影响的还是 buf）
    strcpy(buf, src);
    printf("strcpy 后: %s\n", buf);
    return 0;
}
```

**跟做**：`gcc -Wall strfunc_demo.c -o strfunc_demo.exe` → `.\strfunc_demo.exe`。**预期输出（本机实录）**：

```text
strlen("hello") = 5
strcmp(buf, "hello") = 0
strcmp(buf, "world") = -1
strcat 后: hello world
strcpy 后: world
```

**四函数的判据与风险**：

| 函数 | 返回什么 | 判成功的写法 | 风险 |
|---|---|---|---|
| `strlen(s)` | 有效字符数（不含 `\0`） | 直接当长度用 | `s` 没有 `\0` 时读过界 |
| `strcmp(a, b)` | 0 = 相等；非 0 = 不等（正负表示大小方向） | `strcmp(a,b) == 0` | 比较**区分大小写**；别写成 `if (strcmp(...))` |
| `strcat(dst, src)` | dst 的首地址 | 看 dst 内容 | **不检查 dst 容量**，装不下就越界写 |
| `strcpy(dst, src)` | dst 的首地址 | 看 dst 内容 | 同上，且会覆盖 dst 原有内容 |

**三处必看的机制**：① `strcmp` 返回 **0 才相等**，判断写 `strcmp(a,b) == 0`——非 0 只表示不等及方向，具体数值因实现而异（本机给 −1，别依赖）；② `strcat`/`strcpy` **都不检查目标容量**：`char buf[6] = "hello"` 再 `strcpy(buf, "world!")` 就是越界写（141 §141.2 的重灾区）；③ **拼接前先算账**：目标容量 ≥ `strlen(dst) + strlen(src) + 1`（末尾那个 `\0` 也要一格）。

**更安全的替代**（知识陈述，本节不做实测）：`strncpy`/`strncat`/`snprintf` 能限制长度，但 `strncpy` 不保证补 `\0`、`strncat` 的 n 是"最多再追加多少"——用 `snprintf(buf, sizeof buf, "%s%s", a, b)` 一次算清容量更少踩坑（153 §153.2 会用它做格式化输出）。

**试一试**：① 把 `strcmp(buf, "world")` 改成 `strcmp(buf, "World")` 再跑，看返回值变成负数（大小写不同就不等）；② 把 `buf` 改成 `char buf[8] = "hello"` 再拼 `" world"`（共 11 字符 + `\0`）——会发生越界写，程序可能照常退出（这就是 C 的"不报错"）；给 `buf` 后面多建一个数组打印，看看它有没有被污染。

## 132.3 坑表

| # | 现象 | 原因 | 解法 |
|---|---|---|---|
| 1 | 无 `\0` 数组打印出 `jacktom` | 缺哨兵，`%s` 越界读 | 用字面量写法或手写 `\0`（§132.1 实录） |
| 2 | `scanf("%s")` 空格后内容丢失 | `%s` 遇空格即停 | 整行用 `fgets(str, sizeof str, stdin)`（151 §151.1） |
| 3 | strcat/strcpy 后程序诡异崩溃 | 目标容量不足，越界写 | 先算 `strlen(dst)+strlen(src)+1`（§132.2） |

## 132.4 检查清单（自测 3 题 + 动手任务 1 件）

**自测**：

| # | 问题 | 自测标准 |
|---|---|---|
| 1 | `"hello"` 的 `sizeof` 与 `strlen` 各是多少 | 6 与 5——差的那个是 `\0` |
| 2 | 字符串缺 `\0` 会出现什么现象 | `%s` 一路读过界直到撞见任意 `\0`（`jacktom` 实录） |
| 3 | `strcmp` 怎么判断相等 | `strcmp(a,b) == 0`；非 0 只是不等 |

**动手任务**：① 复现 `jacktom` 越界读，再把它修好（改成字面量写法），把两份输出一起留档——产出物：两份输出对照。

> 下一篇：《133 结构体与联合》——把不同类型的字段捆成一个整体，顺带看清"对齐"是怎么偷偷占你内存的。
