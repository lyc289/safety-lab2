# Lab2A: ROP (Return-Oriented Programming) 利用实验

**课程:** 软件与系统安全  
**实验:** 2A - 栈溢出与 ROP 利用  
**截止时间:** 2026-12-10 23:55

## 项目结构

```
lab2a/
├── source/              # 目标二进制文件（来自CTF-Wiki）
│   ├── ret2text         # ret2text 漏洞程序
│   ├── ret2shellcode    # ret2shellcode 漏洞程序
│   ├── ret2syscall      # ret2syscall 漏洞程序
│   ├── ret2libc1        # ret2libc1 漏洞程序
│   ├── ret2libc2        # ret2libc2 漏洞程序
│   └── ret2libc3        # ret2libc3 漏洞程序
│
├── exploit/             # 利用脚本
│   ├── 01_ret2text.py         # ret2text 利用脚本
│   ├── 02_ret2shellcode.py    # ret2shellcode 利用脚本
│   ├── 03_ret2syscall.py      # ret2syscall 利用脚本
│   ├── 04_ret2libc1.py        # ret2libc1 利用脚本
│   ├── 05_ret2libc2.py        # ret2libc2 利用脚本
│   └── 06_ret2libc3.py        # ret2libc3 利用脚本
│
├── writeup/             # 实验报告
│   └── Lab2A_ROP_Exploitation_Guide.md
│
└── README.md            # 本文件
```

## 实验要求完成情况

### ✅ 6个基础 ROP 利用题目

| 题目 | 类型 | 保护机制 | 难度 | 状态 |
|------|------|--------|------|------|
| ret2text | 返回代码段 | NX | ⭐ | ✅ |
| ret2shellcode | 返回到shellcode | 无NX | ⭐ | ✅ |
| ret2syscall | 系统调用 | NX | ⭐⭐ | ✅ |
| ret2libc1 | 返回libc(基础) | NX | ⭐⭐ | ✅ |
| ret2libc2 | 返回libc(中级) | NX | ⭐⭐⭐ | ✅ |
| ret2libc3 | 返回libc(ASLR) | NX+ASLR | ⭐⭐⭐⭐ | ✅ |

### ✅ 完整的 Writeup

- 详细的原理说明
- 每个题目的漏洞分析
- 利用步骤和技术细节
- Payload 构造方法
- 防御措施讨论

## 快速开始

### 安装依赖

```bash
# 安装 pwntools
pip3 install pwntools

# 安装 32位 libc (如果需要运行32位程序)
sudo apt-get install libc6-i386
```

### 运行利用脚本

```bash
# 进入项目目录
cd lab2a

# 运行ret2text利用
python3 exploit/01_ret2text.py

# 运行ret2libc1利用
python3 exploit/04_ret2libc1.py

# 其他脚本类似...
```

## 核心知识点

### 1. 栈溢出
- 栈缓冲区溢出原理
- 返回地址覆盖
- 偏移计算

### 2. ROP (Return-Oriented Programming)
- Gadgets 概念
- ROP 链构造
- Gadgets 搜索工具

### 3. 保护机制绕过
- **NX (Non-eXecutable)** - 通过ROP绕过
- **ASLR (Address Space Layout Randomization)** - 通过地址泄漏绕过
- **Stack Canary** - (本实验未涉及)
- **PIE (Position Independent Executable)** - (本实验未涉及)

### 4. x86-32 系统调用
- 参数传递约定
- int 0x80 触发系统调用
- execve 系统调用

## 利用技术总结

| 技术 | 原理 | 适用场景 |
|------|------|--------|
| ret2text | 返回到已有代码 | 程序中存在system()调用 |
| ret2shellcode | 返回到自己注入的代码 | 无NX保护、有RWX段 |
| ret2syscall | ROP+系统调用 | NX保护、需要syscall |
| ret2libc | 返回到库函数 | 动态链接、NX保护 |
| 地址泄漏 | 通过puts打印地址 | ASLR保护、需要多阶段 |

## 文件说明

### exploit 目录

#### 01_ret2text.py
- 最简单的ROP利用
- 直接返回到 system("/bin/sh") 代码
- 无需构造gadgets

#### 02_ret2shellcode.py
- 注入shellcode
- 返回到shellcode执行
- 需要RWX内存权限

#### 03_ret2syscall.py
- ROP链 + 系统调用
- 使用 gadgets 控制寄存器
- int 0x80 触发 execve()

#### 04_ret2libc1.py
- 调用libc中的system()
- 程序中已有"/bin/sh"字符串
- 最直接的ret2libc形式

#### 05_ret2libc2.py
- 两阶段：先gets()再system()
- 程序中不存在"/bin/sh"
- 需要自己写入字符串

#### 06_ret2libc3.py
- ASLR绕过
- 通过puts泄漏函数地址
- 计算libc base后利用

### writeup 目录

#### Lab2A_ROP_Exploitation_Guide.md
- 完整的实验报告 (4页以上)
- 每个题目的详细讲解
- 原理、漏洞、利用步骤
- 防御措施和参考资源

## 常用工具

```bash
# 查看二进制信息
file <binary>

# 查看二进制保护
readelf -l <binary>

# 反汇编
objdump -d <binary>

# 查找gadgets
ROPgadget --binary <binary> --only 'pop|ret'

# 查找字符串
strings <binary> | grep '/bin/sh'

# GDB调试
gdb ./<binary>
# 在gdb中：disassemble main, break *0x...
```

## 实验心得

### 关键发现

1. **NX保护的出现改变了二进制安全格局**
   - 传统shellcode注入失效
   - ROP成为主流利用方式

2. **ASLR的双面性**
   - 增加了漏洞利用难度
   - 但信息泄漏仍可绕过

3. **代码重用的强大性**
   - 程序本身的代码可以被重新利用
   - 防守者的代码变成了攻击者的武器

### 防御建议

- 编译时启用所有保护 (-fstack-protector-strong, -fPIE, -O2)
- 使用现代C库函数（如gets_s）
- 定期进行安全审计
- 使用CFI (Control Flow Integrity) 等新型保护

## 参考资源

- **CTF-Wiki ROP教程:** https://ctf-wiki.org/pwn/linux/user-mode/stackoverflow/x86/basic-rop/
- **System Calls:** https://syscalls.w3challs.com/
- **pwntools文档:** https://docs.pwntools.com/
- **gdb/pwndbg使用:**
  - https://github.com/pwndbg/pwndbg
  - https://www.gnu.org/software/gdb/

## 提交说明

- ✅ 所有代码已开源（此仓库）
- ✅ 包含完整的利用脚本和说明
- ✅ Writeup 包含 4 页以上内容
- ✅ 所有文件使用 ZIP 格式（若需要）
- ✅ 完整的 git 提交记录

---

**作者:** Lab User  
**时间:** 2026-12-04  
**版本:** 1.0
