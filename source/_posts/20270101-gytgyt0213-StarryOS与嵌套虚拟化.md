---
title: StarryOS 递归自我改进实践——Codex CLI 适配与嵌套虚拟化
date: 2027-01-01
toc:
  number: false
categories:
  - OSTraining
tags:
  - author:gytgyt0213
  - repo:tgoskits
  - 2026A
  - StarryOS
  - 虚拟化
  - 系统调用
---

*2026 秋冬季开源操作系统训练营总结报告 · [gytgyt0213](https://github.com/gytgyt0213)*

在清华操作系统训练营，我选择了 StarryOS 递归自我改进（RSI）项目。它的目标是让编程助手在 StarryOS 中修改源码，用系统自己的工具链编译、试跑新内核，验证通过后，再从新版本开始下一轮开发。

项目开始时，仓库已有内核自编译的示例，Codex CLI 的例行测试却只检查 `--help`。我把精力放在开发和验证两个环节。**在 StarryOS 里，Codex 能否定位内核错误，写出测例并提交修复？有了新内核，原系统又该怎样验证这次修改？**

完成 Codex CLI 适配后，我让运行在 StarryOS 里的 Codex 修复了文件时间戳系统调用 `utimensat` 的兼容性问题，补丁经审查合入了开发分支。为了试跑新内核，我在 x86_64 版 StarryOS 中用 QEMU 启动了 RISC-V 版 StarryOS。随后，我和 [@samyunwei](https://github.com/samyunwei) 一起实现了 StarryOS 的 `/dev/kvm`，让内层 QEMU 能用硬件加速启动 FreeRTOS。

<!-- more -->

我和 AI 一起编写代码、排查故障、补充测例，也一起整理了[学习周报](https://github.com/rcore-os/tgoskits/issues/3260)和 PR 说明。回看这些记录，我印象最深的是几次判断的改变。第一次跑通 FreeRTOS 时，我以为最难的部分已经过去了。后来和队友、维护者一起检查，才发现一段只读写一个字节的程序，就能让这版内核暴露出内存一致性问题。

## 1. 开发环境与系统调用修复

阶段一的任务是搭建与 CI 一致的环境，跑通 `node-lang`，再完成一个带回归测例的内核修复。

**12 月 7 日**，我使用官方开发镜像，在 x86_64 StarryOS 上跑通了 Node.js 24 的 367 项测试。随后我从 Unix 套接字的协议校验入手，用下面这行代码给本地套接字指定了 TCP 协议号。

```c
socket(AF_UNIX, SOCK_STREAM, IPPROTO_TCP);
```

[Linux](https://github.com/torvalds/linux/blob/v6.12/net/unix/af_unix.c#L1063) 会返回 `-1`，并把 `errno` 设为 `EPROTONOSUPPORT`。旧版 StarryOS 却会创建套接字，返回有效的文件描述符。

同样的问题也存在于 `socketpair`，但这个入口还要把两个文件描述符写回用户提供的地址。我最初想把协议检查放在函数开头。对照 [Linux 的处理顺序](https://github.com/torvalds/linux/blob/v6.12/net/socket.c#L1737) 后发现，如果输出地址不可写，协议号又不合法，这组输入会先触发地址错误。提前检查协议号会改变程序收到的错误码。

修改时，我让两个入口共用协议和类型检查，保留原有的地址检查及文件描述符回收顺序。把新测例单独放回旧内核，能稳定复现错误。换上修复版，x86_64 下两个测试程序分别通过了 99 项和 41 项检查。**12 月 9 日**，[#3259](https://github.com/rcore-os/tgoskits/pull/3259) 合入 `dev`。

## 2. LTP 应用与网络回归测试

第一份修复还在审查时，我开始复测阶段二认领的 `ltp-hackbench` 和 `ltp-netstress`。前者用进程或线程互发消息，后者对网络收发施加负载。任务表里只记录了一轮快速检查（smoke）的结果。两个应用都已有完整模式，需要确认它们在当前内核上能否跑完默认负载。

**12 月 7 日至 11 日**，我在 x86_64 客机里跑完了两种模式。之前出错的 UDP 并发请求应答场景 `udp-rr-parallel` 这次也通过了。我把构建方法、运行命令和结果补进应用文档，并复跑了 Linux Test Project（LTP）系统测试。

| 测试 | 覆盖范围 | 验证结果 |
| --- | --- | --- |
| hackbench | 进程、线程各用 1 核和 4 核 | 4 次预热，20 个正式样本 |
| netstress | TCP、UDP 共 6 个场景 | 6 次预热，18 个正式样本 |
| LTP 系统测试 | x86_64 系统调用等用例 | 270 项全部通过 |

补充网络用例时，我发现 `getsockname` 和 `getpeername` 会把负长度当成很大的正数。验证期间，上游 [#3312](https://github.com/rcore-os/tgoskits/pull/3312) 已经修复了通用路径。Netlink 和 Packet 套接字在获取本地地址时有各自的处理分支，我把回归检查补到了这两条路径。

审查中有一条建议改变了我写测例的方式。传入负长度后，内核应返回 `EINVAL`，同时保持长度和地址缓冲区不变。原测例先把缓冲区填成全零，内核即使错误地清零，前后比较也看不出差别。

我把初值改成 `0xA5`，又在本地故意让内核只清零第一个字节，保持错误码和长度正确。两份测例都发现了这一个字节的变化。**12 月 13 日**，恢复正常实现后，我在四种架构上复测，8 项 QEMU 检查全部通过。[#3265](https://github.com/rcore-os/tgoskits/pull/3265) 随后合入，保留了这两份回归检查和应用验证记录。

## 3. Codex CLI 适配

阶段三的任务是让编程助手在 StarryOS 上完成单次任务、多轮对话和工具调用。前面两阶段都有 Linux 可以对照，这次却多了一个变量。即便给模型完全相同的提示，它也可能选择不同的工具。

### 3.1 固定模型回复，验证工具执行

比如修改一个文件，模型一次用补丁，另一次可能直接调用 Shell。要是其中一次出了错，很难判断差异来自系统还是模型的选择。我在已有的 `apps/starry/codex-cli` 上保留了离线启动检查，另加一套固定操作的回归测试，再用真实模型验证日常使用。

**12 月 11 日**，我提交了[工具回归测试 #3332](https://github.com/rcore-os/tgoskits/pull/3332)。两边运行同一版本的 Codex，由本地模拟服务按约定返回工具调用请求。文件读写、编辑、搜索、Shell、Git 和 HTTP 请求都由实际工具执行。检查程序独立读取文件、核对命令退出状态，并检查终端里的两轮对话。

我用两个故意出错的命令检查这套测试。一个写错文件却返回成功，另一个把文件写对，却以状态码 23 退出。只看文件或只看退出码，都会漏掉其中一个。检查程序分别识别出了两种错误。

自动测试还要判断什么时候可以发送下一轮输入。终端显示的回复正文和本轮完成通知，谁先到都有可能。如果通知先到，程序立刻发送下一条消息，就可能把上一轮迟到的正文算到下一轮。改进后的驱动在同一个超时时限内等齐正文和通知，哪怕一条通知分两次读到，也要拼完整再继续。这套测试随后在 Linux 和 StarryOS 上都通过了。

### 3.2 接入 MiMo，运行单次任务和多轮对话

**12 月 13 日**，我提交了 [#3367](https://github.com/rcore-os/tgoskits/pull/3367)。用户可以通过 `exec` 交给 Codex 一个任务，也可以用 `chat` 打开终端继续对话。模型请求由宿主转发，密钥留在宿主。第一次调用补丁工具时，MiMo 返回了 HTTP 400。补齐模型配置、把补丁工具改成服务支持的函数调用格式后，Codex 才能在客机里完成修改和编译。

第一次手动打开 `chat` 时，界面已经显示出来了，键盘却输不进去。这个现象让我很意外，自动测试明明已经能连续完成两轮对话。

顺着按键传递的路径往回查，才发现自动测试由程序在伪终端里发送按键，绕过了宿主键盘。手动模式沿用了自动测试的 QEMU 配置，启动工具接管串口输出后就停止读取键盘。我把手动会话的 QEMU 配置独立出来，保留串口输入，终于能从键盘输入任务，接着追问，最后用 `/exit` 结束会话。

{% asset_img codex.png Codex 在 StarryOS 终端中修改求和上限并重新编译 %}

*图 1　实机录屏截帧。第一轮计算 1 到 100 的和，第二轮在同一会话中把上限改成 200。终端保留了源码差异、编译命令和新的运行结果。*

接入真实模型后，我给两个系统布置了同样的任务。单次任务要求 Codex 写一个 C 程序、编译运行并保存结果，检查脚本再换一个输入，从源码独立编译复测。多轮任务让模型在第一轮记住一个随机值，第二轮只说“把刚才的值写进文件”，退出后逐字节核对。

两项任务在 Linux 和 StarryOS 上都通过了。单次编程任务在 Linux 上调用了 3 次工具，在 StarryOS 上调用了 4 次。如果把调用次数相同也当作通过条件，这个本来成功的任务反倒会被判错。

这份改动在 12 月 20 日合入。审查期间，我已经用这个分支开始了挑战一。

## 4. 在客机内修复内核

挑战一要求编程助手在 StarryOS 内克隆 tgoskits，定位问题，编写修复和测例，并完成 Git 提交。阶段一遇到过参数检查顺序的问题，这次我选了一个相似但更容易漏测的场景。

`utimensat` 可以修改文件的访问时间和修改时间。调用者如果把两项都设为 `UTIME_OMIT`，就表示两个时间都保持原样。此时再传入一个未知标志位，旧版 StarryOS 会直接报参数错误，Linux 却返回成功。

**12 月 14 日**，Codex 在 x86_64 StarryOS 内从只读 Git 镜像克隆了 tgoskits，对照 [Linux 的实现](https://github.com/torvalds/linux/blob/v6.18/fs/utimes.c#L143-L159)，把未知标志位固定下来，只改变时间数组。为了让参数原样到达内核，测例直接发起系统调用，跳过 C 库的包装函数。

| 时间数组 | Linux | 修复前 | 修复后 |
| --- | --- | --- | --- |
| 两项均为 `UTIME_OMIT` | 成功 | `EINVAL` | 成功 |
| 数组地址不可读 | `EFAULT` | `EINVAL` | `EFAULT` |
| 两项均为 `UTIME_NOW` | `EINVAL` | `EINVAL` | `EINVAL` |

三个输入在旧内核上得到同一个结果，原因是函数一开始就拒绝了未知标志位。修复后，内核先读取时间数组，两项都保持原样时直接返回。需要实际更新时间时，仍然检查标志位。

Codex 在客机里先写测例复现问题，再改内核并完成 Git 提交。回到宿主复核时，我又补上了测试程序自身调用 `open`、`stat` 失败时的处理，并把文件的两个时间戳逐项比较到纳秒。**12 月 15 日**，这份修复通过 [#3392](https://github.com/rcore-os/tgoskits/pull/3392) 合入 `dev`。

{% asset_img utimensat.png 同一份 utimensat 测例在原版和修复版 StarryOS 上的对照结果 %}

*图 2　左侧旧内核在 `both_omit` 失败，右侧修复版通过全部 12 项。两边测试程序的文件摘要相同。*

## 5. 在 StarryOS 中启动新内核

挑战二要让一份新内核在原系统中启动并执行测例。我采用嵌套 QEMU 的方案。外层运行 x86_64 版 StarryOS，内层用软件模拟启动预先编译好的 RISC-V 版 StarryOS。这样，即使内层的测试程序出错，外层也能保留串口日志，检查这一轮运行到了哪一步。

**12 月 14 日至 17 日**，我在开发启动脚本时做了一次反向验证。把启动参数和初始文件系统中的编号故意设成不同的值，内层程序在第二步就报错了，QEMU 进程仍然正常退出。

```text
NESTED_INIT_STARTED
NESTED_INIT_FAILED step=2
NESTED_QEMU_EXIT 0
```

QEMU 的退出码只能说明模拟器如何结束。要确认新内核完成了测试，还得知道运行的是哪一轮、内层进程做到了哪一步。

最终的 [#3394](https://github.com/rcore-os/tgoskits/pull/3394) 给每轮启动生成独立编号。内层 PID 1 核对编号后，创建子进程写文件并以 42 退出，再通过 `waitpid` 和文件回读检查结果。外层同时检查 QEMU 的退出状态，以及串口中是否恰好出现一条匹配本轮编号的成功记录。这样，上次启动留下的成功日志也无法让这一轮误通过。

我还给启动脚本加了 `--codex` 入口。由本地模拟服务给出固定的工具请求，客机里的 Codex 实际执行启动脚本，等命令结束后再单独读回结果。内层程序、外层脚本和模拟服务核对的是同一个启动编号。把两处编号故意错开时，尽管 QEMU 仍然返回 0，外层测试已经能正确返回失败。

**12 月 17 日**，嵌套启动与校验功能[经审查](https://github.com/rcore-os/tgoskits/pull/3394#pullrequestreview-6383526531)合入 `dev`。手动运行和 Codex 调用共用同一份脚本，两种方式都能把新内核的测试结果带回原系统。

## 6. StarryOS 嵌套虚拟化

挑战二中，外层是 x86_64，内层是 RISC-V。QEMU 用软件翻译客机指令来跨架构运行，这种方式称为 TCG。挑战三要验证硬件加速，我把内层换成同属 x86 架构的 FreeRTOS，并让 StarryOS 给原版 QEMU 提供兼容 Linux 的 `/dev/kvm` 接口。

这里有两层 QEMU。最外层 Linux 启用嵌套虚拟化，将处理器的虚拟化能力暴露给 StarryOS。中间层的 StarryOS 对外是客机，对内还要为自己的 QEMU 创建虚拟机、管理内存和运行虚拟处理器（vCPU）。

{% asset_img layers.png Linux 与 StarryOS 分别向本层 QEMU 提供虚拟化接口 %}

*图 3　Intel 平台上的嵌套运行结构。两层都能打开名为 `/dev/kvm` 的设备，但分别由 Linux 和 StarryOS 实现。*

### 6.1 Intel VMX 原型

**12 月 19 日**，我提交了第一版 [Intel VMX 原型 #3463](https://github.com/rcore-os/tgoskits/pull/3463)。按训练营的三个验收步骤，我逐步增加客机程序的复杂度。

| 验证步骤 | 运行内容 | 判断依据 |
| --- | --- | --- |
| 最小虚拟机 | 客机把输入字符加一，写入内存并从端口输出 | 输入 J、U，分别得到 K、V，内存与端口结果一致 |
| [简易虚拟机管理器](https://github.com/rcore-os/tgoskits/blob/9984b433f3d3e4e644b461fc88578cf7a9c5dcfb/apps/starry/nested-qemu/kvm/boot.c) | 启动 IA-32 版 FreeRTOS，调度两个任务收发消息 | 消息序号连续，整数运算校验通过，退出值为 42 |
| [原版 QEMU 6.2](https://github.com/rcore-os/tgoskits/blob/9984b433f3d3e4e644b461fc88578cf7a9c5dcfb/apps/starry/nested-qemu/kvm/qemu.c#L26-L38) | 分别指定 `-enable-kvm` 和 `-accel tcg`，启动同一份固件 | 两次都输出 `FQK`，QEMU 退出码均为 85 |

为什么简易虚拟机管理器读到的是 42，QEMU 的退出码却是 85？两边运行的固件都向端口 `0xf4` 写入了 42。简易管理器直接检查这个值，QEMU 的 [`isa-debug-exit` 设备](https://github.com/qemu/qemu/blob/v6.2.0/hw/misc/debugexit.c)会把它左移一位，再把最低位置为 1，于是得到 `42 × 2 + 1 = 85`。

验收固件还会从调试端口依次输出 `FQK`，表示任务和队列已创建、消息序号正确、整数运算校验通过。KVM 和 TCG 的输出完全一样，仅凭这三个字符分不清是哪一种模式。检查程序分别启动两个 QEMU 进程，给硬件加速的那次启动只传 `-enable-kvm`，初始化失败就直接报错。

### 6.2 原型暴露的内存问题

**12 月 21 日至 24 日**，根据 [ZR233 的审查意见](https://github.com/rcore-os/tgoskits/pull/3463#pullrequestreview-6435083769)，我补了一个比启动 FreeRTOS 小得多的测例。它只验证两个地址指向同一页内存时，写入能否立即被另一个地址看到。

将同一个用户页映射到客机物理地址 `0x2000` 和 `0x3000`，初值为 `0x31`。客机通过前一个地址写入 `0x5a`，随即从后一个地址读，结果仍是 `0x31`。

原型在缺页时给两个地址各复制了一份数据，等客机退出再写回。之前的测试在退出后才检查原页，刚好错过了两份副本内容不同的那段时间。

二阶段页表负责把客机看到的物理地址映射到底层内存。我去掉了按页复制，让这两个地址直接指向同一个底层页，再用同一段客机程序复测。下面是修改后的[实测记录](https://github.com/rcore-os/tgoskits/issues/3462#issuecomment-7999595428)。

```text
KVM memory: before=0x31 direct=0x5a alias=0x5a after_exit=0x5a
```

`direct` 是从写入地址读回的值，`alias` 是同一轮执行中从另一个地址读到的值，`after_exit` 才是退出后检查的原页。**这次修复成立的关键是 `alias` 已经变成新值。**

### 6.3 两个硬件后端共用一套接口

**12 月 24 日**，我把自己的 VMX 原型和 @samyunwei 的 [AMD SVM 原型 #3541](https://github.com/rcore-os/tgoskits/pull/3541) 做了[试合并](https://github.com/rcore-os/tgoskits/issues/3462#issuecomment-8022662013)。两份实现都要注册设备号 `10:232`，也都在维护参数校验、内存槽和退出处理。即使解决文件冲突，今后同一个接口也可能在两种处理器上表现不同。

队友提出先一起确定上层 API 和测例，再分别实现 VMX 和 SVM。结合 [Josen-B 对执行机制的建议](https://github.com/rcore-os/tgoskits/issues/3462#issuecomment-7942016415)，我们还重新划分了 StarryOS 和 AxVisor 的职责。AxVisor 用自己的管理任务驱动 vCPU，StarryOS 由调用 `KVM_RUN` 的用户线程驱动。两边可以共用进入客机、退出和硬件解绑的代码，各自保留调度和设备管理。

[分工确定后](https://github.com/rcore-os/tgoskits/issues/3543#issuecomment-8031188960)，@samyunwei 负责公共接口定义 [A](https://github.com/rcore-os/tgoskits/pull/3596) 和 AMD SVM 后端 [F](https://github.com/rcore-os/tgoskits/pull/3746)。我从原型中拆出 B 到 E，最后负责 G 的 Intel 侧复测以及双方结果的汇总。

### 6.4 执行权、内存和设备的拆分

拆分时首先要明确，客机停止执行后，另一颗 CPU 什么时候才能接手这颗 vCPU。此时原 CPU 可能仍持有硬件控制结构，即使已经解绑，一次设备读取也可能还在等用户态回复。单靠一个“运行中”标志，无法判断此时能否迁移、回收内存或继续执行。

| 提交日期 | 改动内容 | 解决的问题 |
| --- | --- | --- |
| 12/24 | [B · vCPU 绑定与解绑](https://github.com/rcore-os/tgoskits/pull/3583) | 原 CPU 完成解绑后，其他 CPU 才能接手同一颗 vCPU |
| 12/26 | [C · 运行会话与页表](https://github.com/rcore-os/tgoskits/pull/3627) | 等待设备时保留未完成的操作，切换页表后等旧地址翻译失效再释放旧页 |
| 12/28 | [D · 内存授权与撤销](https://github.com/rcore-os/tgoskits/pull/3668) | 收回写权限时，先阻止新的访问，等使用该页的 CPU 退出客机再撤销映射 |
| 12/29 | [E · 设备入口与 VMX](https://github.com/rcore-os/tgoskits/pull/3709) | 设备层统一管理文件描述符、内存槽和运行页，后端负责执行客机指令 |

从 **12 月 27 日到 30 日**，原型中的执行机制、内存管理和设备实现通过这四份 PR 先后合入 `dev`。

在提交 C 的 PR 前，我把接口和验证程序放到临时分支。@samyunwei 选了 SVM 初始化、vCPU 绑定与退出、二阶段页表切换三个实际调用点做[最小适配](https://github.com/rcore-os/tgoskits/issues/3543#issuecomment-8086165687)。通过编译和宿主单测，我们提前确认了公共接口可以独立于 Intel 专有类型使用。到了 AMD 实机联调时，我们就能集中检查硬件状态和退出行为。

[内存授权这部分](https://github.com/gytgyt0213/tgoskits/blob/efcf5cb358c6bd492e841c346e10ccf2cff35ce8/docs/design/starry-secondary-memory.md)又遇到了前面那两个共享地址。让它们指向同一页解决了数据可见性，随之而来的问题是，进程收回这页的写权限时，怎样保证客机不会从另一个地址继续写？

我先阻止新的运行请求，等原 CPU 退出客机、旧映射失效，再允许程序继续。这里有个取舍。逐页撤销可以保留其他映射，但拆分页表可能需要在撤权时分配内存。我选择撤销整张关联的二阶段页表，避免在这一步临时分配内存，其余有效页在恢复运行时重新授权。

### 6.5 一条端口读指令的完成顺序

一次端口读取会用到上面几层代码。用户程序打开 `/dev/kvm`，创建虚拟机，登记客机内存，再创建 vCPU。随后程序把 vCPU 的运行页映射到自己的地址空间，通过 `KVM_RUN` 让客机开始执行。运行页用来交换退出原因和设备数据。

假设客机要执行一条 `IN` 指令，从端口读入一个字节。这个字节由用户态设备提供，因此一条指令需要跨两次 `KVM_RUN` 才能完成。

第一次调用时，客机执行到 `IN`，内核在运行页写入退出原因 `KVM_EXIT_IO` 并返回。此时硬件已经解绑，vCPU 仍然记着这次未完成的读取。第二次调用前，[测试程序](https://github.com/rcore-os/tgoskits/blob/9984b433f3d3e4e644b461fc88578cf7a9c5dcfb/tests/system/starry/qemu/x86_64/kvm-vmx/c/src/main.c#L693-L706)在共享页填入 `0x5a`，同时设置 `immediate_exit`，要求立即退出。

第二次调用时，按 [Linux KVM 接口约定](https://docs.kernel.org/virt/kvm/api.html)，内核需要先完成上一次输入，再响应退出请求。测例除了检查返回的 `EINTR`，还要确认数据已经进入寄存器，指令地址也已经前进。另一个[重复回写检查](https://github.com/rcore-os/tgoskits/blob/9984b433f3d3e4e644b461fc88578cf7a9c5dcfb/tests/system/starry/qemu/x86_64/kvm-vmx/c/src/main.c#L267-L284)故意把回复字节按位取反，再请求退出。寄存器仍应保留第一次的结果。

### 6.6 中断晚了一条指令

**12 月 30 日**，[复审](https://github.com/rcore-os/tgoskits/pull/3709#pullrequestreview-6554876272)指出原来的中断测试遗漏了一种执行路径。x86 执行 `STI` 开启中断后，紧接着的一条指令仍处于临时屏蔽期。旧测例在这里放了一条 `NOP` 空指令，处理器自己就能执行完它并解除屏蔽。若换成被虚拟化后端拦截的指令，这一步就要由内核处理。

我把测例改成下面的指令序列。

```asm
sti
hlt
mov [0x1800], bl
```

客机执行到 `HLT` 时退出，测试程序排入一次中断，再恢复客机。中断处理程序负责把寄存器 `BX` 加一。恢复后的第一条普通指令 `mov` 会把 `BX` 的低八位写到内存。只要中断按时投递，内存里记录的就应该是 1。

旧实现模拟完成 `HLT` 时只推进了指令地址，临时屏蔽仍然生效。结果 `mov` 先执行，写下了 0，中断随后才到。原来只检查最终投递次数的测例无法发现这一条指令的延迟。

修复时把两个状态变化放进了[同一个函数](https://github.com/rcore-os/tgoskits/blob/9984b433f3d3e4e644b461fc88578cf7a9c5dcfb/kernels/starry/src/virt/x86/mod.rs#L55-L60)。

```rust
pub(crate) fn complete_instruction(&mut self, next_rip: u64) {
    self.regs.rip = next_rip;
    self.interrupt_shadow = false;
}
```

调用时机比函数本身更重要。`HLT` 模拟完成后可以解除屏蔽，端口读还在等待输入时则要继续保留。用户程序单独改写指令地址，也不能当作客机执行完了一条指令。

下面两行分别是同一份[时序测例](https://github.com/rcore-os/tgoskits/blob/9984b433f3d3e4e644b461fc88578cf7a9c5dcfb/tests/system/starry/qemu/x86_64/kvm-vmx/c/src/main.c#L667-L711)在修复前后的输出。

```text
KVM shadow: HLT ready=0 IRQ first=0 IN ready=0
KVM shadow: HLT ready=1 IRQ first=1 IN ready=1
```

三个检查点依次对应 `HLT` 完成后能否注入中断、第一条普通指令能否看到处理结果，以及端口输入补全后能否再次注入中断。把同一份测例放到 Linux KVM 上，三个值也都是 1。

### 6.7 Intel 与 AMD 同版验证

同一天，@samyunwei 提交了 SVM 后端的 PR。我在旧版联调代码上只替换用户态测例，内核保持不动。旧测例能通过，新测例却同时给出 `count=1` 和 `IRQ first=0`。这让我意识到，比较两台机器的结果时，连用的是哪一版测例也得一起记录。

我们在[同一份联调代码](https://github.com/samyunwei/tgoskits/commit/533ed838ca046c015bb74ff55e59d7019ece62ad)上核对了用户态测例源码和内层 QEMU 的文件摘要。我在 Intel 机器上运行 VMX，队友在 AMD 机器上运行 SVM。

两边开启 `kvm` 后，各自通过了 **333 项 StarryOS 内核测试**。共享程序在两台机器上都只收到一次中断，三个时序检查点均为 1。简易虚拟机管理器和原版 QEMU 都能启动 FreeRTOS。我将比较方法整理进 [G · #3749](https://github.com/rcore-os/tgoskits/pull/3749)，并保留了[双端汇总](https://github.com/rcore-os/tgoskits/issues/3543#issuecomment-8214898583)和 [AMD 原始记录](https://github.com/rcore-os/tgoskits/issues/3543#issuecomment-8215922871)。

并发测试采用外层双核、内层单 vCPU 的配置。两个线程同时请求运行同一颗 vCPU，第一个线程持有执行权时，第二个线程收到 `EBUSY`。这项结果验证了前面拆分执行机制时定下的规则，同一时刻只能有一个线程驱动这颗 vCPU。

## 7. KVM 与软件模拟的性能对比

挑战三还要求比较开启和关闭 KVM 的速度。第一次用默认的 100 万次消息传递做测试，两种模式的总耗时几乎一样。硬件加速已经启用，时间都花在了哪里？

**12 月 31 日**，我在 Intel 平台上保留原来的短队列，把消息传递次数增加到 1,000 万次做一组对照，又补了图像处理、排序、路径搜索和音频处理四种本地负载。每次运行都在 StarryOS 内启动原版 QEMU 6.2，给 FreeRTOS 分配一颗 vCPU。每对实验使用同一份固件，分别指定 `-enable-kvm` 和 `-accel tcg`。

为了确认两种模式做了相同的工作，新增的四种负载都用 C 实现，另用 Python 独立计算参考值。比如 Sobel 边缘检测要处理 384 帧灰度图，每帧核对边缘数量和梯度幅度之和。我在宿主上故意把一项预期值加一，四个程序都能检出错误。

每种负载独立测三轮，每轮先预热一对，再交替改变两种模式的先后顺序，记录五对正式结果。表中是每种负载 15 对样本的整轮耗时中位数，包含内层 QEMU 启动、任务执行、退出和结果校验。加速比用 TCG 的中位耗时除以 KVM 的中位耗时。

| FreeRTOS 负载 | KVM 耗时（ms） | TCG 耗时（ms） | 整轮加速比 | KVM 更快 |
| --- | ---: | ---: | ---: | ---: |
| Sobel 边缘检测 | 402.57 | 687.39 | 1.707× | 15/15 |
| 队列传递 1,000 万次 | 1,940.82 | 3,284.35 | 1.692× | 15/15 |
| 稳定归并排序 | 431.18 | 587.75 | 1.363× | 15/15 |
| 音频降采样 | 297.74 | 319.44 | 1.073× | 11/15 |
| 网格最短路径 | 713.13 | 754.74 | 1.058× | 11/15 |
| 队列传递 100 万次 | 541.87 | 540.83 | 0.998× | 8/15 |

{% asset_img pairs.png 六种 FreeRTOS 负载共九十对正式样本的整轮加速比 %}

*图 4　六种 FreeRTOS 负载的 KVM 与 TCG 性能对比，共 90 对样本。*

为了找出短队列耗时接近的原因，我在本地计时版固件里调整了调试端口的输出。首个任务开始执行时输出 `F`，最后一条消息处理并核对完毕时输出 `Q`。外层程序收到这两个标记时各记一次时间，两者之差就是主任务耗时，包含任务调度、消息收发和数据处理。

在 100 万次消息传递中，KVM 用了 177.86 毫秒，TCG 用了 310.23 毫秒，KVM 节省约 132 毫秒。原固件在消息传完后还要做一段固定的整数运算。这一段 KVM 用了 247.63 毫秒，TCG 只用 140.24 毫秒，差距又缩小了。计入启动和退出后，整轮耗时的中位数只差约 1 毫秒。这里各段分别取中位数，整轮耗时直接测量。

保持整数运算量不变，把消息传递次数增加到 1,000 万次，KVM 在 15 对实验中每次都更快，整轮耗时缩短 **40.9%**。这两组队列实验解答了我最初的疑问。同一个程序里，两种模式各有执行得更快的部分。消息传递占的时间越多，它在 KVM 下节省的时间对总耗时的影响就越明显。

边缘检测的主任务从 591.78 毫秒缩短到 273.93 毫秒，加速比为 **2.16 倍**。把启动和退出都算进去，整轮耗时缩短 **41.4%**。在这组 Intel 单 vCPU 实验中，边缘检测、长队列和稳定排序各有 15 对样本，KVM 每次都更快。音频降采样和网格最短路径两项，KVM 各有 11 次更快。

## 8. 学习收获与后续计划

### 8.1 从检查返回值到追踪执行顺序

做 rCore 实验时，我读到陷入和返回，最关心的是寄存器保存在哪里、恢复后程序从哪条指令继续执行。后来做虚拟化，看到内核把指令地址移到下一条，我会多想一步。上一条指令的结果已经写回了吗？如果此时恰好有中断，客机先看到哪个变化？

过去我习惯顺着函数调用往下读，读到返回就觉得这一段结束了。可在端口读的例子里，内核第一次返回，恰恰是因为它还缺一个字节。现在读这类代码，我会跟着这个字节走，从设备填入共享页，一直看到客机恢复执行，沿途标出谁有权修改它、下一方从什么时候起能读到它。这样再回头写测例，就知道应该在哪一步停下来检查。

### 8.2 我和 AI 怎么验证一份补丁

最开始，我和 AI 经常在同一轮里修改实现、补充测试。看到所有检查通过，我就开始整理 PR。后来我发现，如果实现和测例沿用了同一个假设，两边很容易一起漏掉问题。比如我只要求确认中断送到了一次，那么即使它晚到一条指令，计数检查也会通过。

现在我会先保留旧内核，只换测例。如果它也能通过，我得重新检查自己对问题的判断，或者换一个观察位置。等到错误可以稳定复现，再和 AI 一起看哪些代码必须改、哪些改动可以删掉。写 PR 时，我也多了一个检查习惯。把修复撤掉，能不能准确说出哪个程序会在哪一步出错？

### 8.3 从队友的代码里看自己的接口

我原来觉得，只要把 Intel 和 AMD 不同的指令分别放进两个模块，剩下的代码自然就能共用。直到和 @samyunwei 对接口时，我才发现[最初的运行接口](https://github.com/rcore-os/tgoskits/issues/3543#issuecomment-8060691915)直接接收了 Intel 专用的 `IntelCpu`。在我自己的调用代码里，这个参数看起来很自然。换到 SVM 一侧，连调用这个函数需要的对象都没有。

我们后来让上层只接触共用的 vCPU 句柄，各自的后端保留硬件状态。对我帮助最大的是，队友在接口还没定稿时就尝试接入了几个实际调用点。以前我倾向于把一整块功能写完、测完，再交给别人。现在如果有两个人要共用一个接口，我会先和对方各写一段最小的调用代码。两边都能说清楚谁来申请资源、谁来释放、失败时谁负责恢复，再继续往下写。

### 8.4 今后怎样深入学习操作系统

我想继续深入学习操作系统，先从进程调度和内存管理入手。以前学这两部分时，我习惯把进程状态图和页表结构分开画。现在我更想把它们放在同一个程序里看清楚。比如，同一段代码处理同一批数据，大多数时候都很快，偶尔却会停顿几十毫秒，这段时间里发生了什么？

我打算从一个熟悉的 Linux 程序开始，先读源码，自己推演它会在什么地方等待、由谁唤醒，再用内核跟踪工具把实际执行过程记录下来。如果线程已经被唤醒，就看看它等了多久才重新用上 CPU。如果停顿出现在访问内存时，就沿着缺页处理和页面回收的路径往下查。把自己的推测和记录对照起来，往往能找到最值得回头补的一段知识。

我也想继续参与开源项目。读到一段看似绕远的实现时，我会多翻几次提交记录，看看当时遇到了什么问题，为什么最后留下了这种写法。等到自己提出修改时，我希望能讲清楚原来的设计保护了什么，新的做法改善了什么，以及换一种负载后，这个判断是否依然成立。

## 9. 项目资料与复现方法

如果想复现前面提到的终端时序问题，可以从 Linux 上的驱动测试入手。准备好 Python 3 和 C 编译环境后，在 [tgoskits](https://github.com/rcore-os/tgoskits/tree/e75f0abf83dbe5841e19ea05db0133ca478ca4f8) 仓库根目录执行下面的命令，无需模型密钥、Codex 二进制文件或 QEMU。

```bash
python3 apps/starry/codex-cli/tests/test_driver.py -v
```

这条命令用真实的伪终端和受控的对端程序，检查两轮输入、异常退出和子进程回收。全部测试通过时，末尾会显示 `OK`。实际运行 Codex 和启动内层系统的步骤见下方文档。

本次项目中，我有 [11 个 PR 合入 dev](https://github.com/rcore-os/tgoskits/pulls?q=is%3Apr+author%3Agytgyt0213+is%3Amerged+base%3Adev)，其中 5 个属于挑战三，涵盖 vCPU 执行机制、内存授权、KVM 设备与双平台回归验证。

- [个人项目仓库](https://github.com/gytgyt0213/tgoskits) · [上游开发分支](https://github.com/rcore-os/tgoskits/tree/dev) · [学习周报](https://github.com/rcore-os/tgoskits/issues/3260)
- [Codex CLI 功能回归与 MiMo 交互](https://github.com/rcore-os/tgoskits/blob/e75f0abf83dbe5841e19ea05db0133ca478ca4f8/apps/starry/codex-cli/README.md) · [嵌套启动与 FreeRTOS 验证](https://github.com/rcore-os/tgoskits/blob/e75f0abf83dbe5841e19ea05db0133ca478ca4f8/apps/starry/nested-qemu/README.md)
- [KVM 设备与执行机制设计](https://github.com/rcore-os/tgoskits/blob/9984b433f3d3e4e644b461fc88578cf7a9c5dcfb/docs/design/starry-kvm-entry.md) · [VMX 和 SVM 复测说明](https://github.com/rcore-os/tgoskits/blob/e75f0abf83dbe5841e19ea05db0133ca478ca4f8/tests/system/starry/qemu/x86_64/kvm/README.md)
- 前期课程仓库　[Rust 语言基础](https://github.com/LearningOS/2026a-rustling-gytgyt0213) · [Rust 进阶与 OS 入门](https://github.com/LearningOS/2026a-oscamp-base-gytgyt0213) · [rCore](https://github.com/LearningOS/2026a-rcore-gytgyt0213) · [ArceOS](https://github.com/LearningOS/2026a-arceos-gytgyt0213)
