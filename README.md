# 操作系统课程学习笔记（2026 Fall）

> 数据科学 2401 · 操作系统 · 汤子瀛《计算机操作系统》第四版
> 作者：yangxiankun

一套按「**原理 → 结构 → 实现 → 验证 → 自查**」五段式组织的操作系统课程笔记，覆盖进程管理、内存与存储管理、文件管理与 OS 接口三大目标。既对齐教材考点，也对照 Linux 内核源码和真机命令，让概念能讲清、代码能对上、结论能验证。

## 📚 笔记导航

| 目标 | 主题 | 主要内容 |
|:---:|---|---|
| **O1** | [进程管理](./01-目标01-进程管理笔记.html) | 程序并发与进程抽象、PCB 与 task_struct、状态转换、P/V 操作与三大经典问题、处理机调度、死锁与银行家算法、进程通信、线程 |
| **O2** | [内存与存储管理](./02-目标02-内存与存储管理笔记.html) | 连续分配与碎片、分页地址变换、快表 TLB、多级页表、请求调页、页面置换与 Belady 异常、抖动与工作集、分段对比、I/O 层次与缓冲 |
| **O3** | [文件管理与 OS 接口](./03-目标03-文件管理与OS接口笔记.html) | FCB 与 inode、目录结构、外存分配（FAT / 索引 / 混合索引）、空闲空间管理、磁盘调度、软硬链接、文件保护、系统调用 |

> 打开 [index.html](./index.html) 进入站点首页；GitHub Pages 地址为 `https://stellule.github.io/`。

## 🧩 组织方式

每篇笔记五段式展开：

1. **原理层** — 先回答「为什么需要这个机制」，摆出问题再看解法。
2. **结构层** — 给出真实数据结构字段：教材讲 PCB，就对照 Linux `task_struct`；讲页表项，就对照 x86-64 PTE 位。
3. **实现层** — 关键机制的操作流程与计算套路：P/V 类比代码、地址变换流程图、调度与置换算法手算例题。
4. **验证层** — 每篇附可执行观察命令（`/proc`、`ps`、`strace`、`stat`、`lsof`），把抽象结论搬到真机上看一遍。
5. **自查层** — 勾选清单检验是否真懂，而不是背下来。

此外每篇含：**0.1 思维导图**（Mermaid mindmap）、**4.5 题型精讲与易错辨析**（调度、银行家、页面置换、磁盘调度、混合索引等计算题）。

## 🔗 三篇之间的关联

- **O1 ↔ O2**：进程切换要换页表（`switch_mm`），地址空间由内存管理提供；写时复制（COW）横跨进程创建与缺页处理两侧。
- **O2 ↔ O3**：页缓存同时属于文件系统和虚拟内存；`mmap` 让两个子系统共用同一批物理页。
- **O1 ↔ O3**：`open()` 产生的文件描述符挂在进程上；`fork()` 时子进程继承文件表，影响父子进程对同一文件的读写位置。

## 🛠 本地预览

```bash
# 直接在浏览器打开首页即可，无需构建
# Windows
start index.html
# macOS
open index.html
# Linux
xdg-open index.html
```

思维导图与流程图使用本地 `mermaid.min.js` 渲染，**无需联网**。

## 📖 参考资料

- 汤子瀛等，《计算机操作系统》（第四版）
- Silberschatz, *Operating System Concepts*, 10th ed.
- Robert Love, *Linux Kernel Development*, 3rd ed.
- Intel SDM Vol. 3A（Paging / Protection）
- Linux `Documentation/scheduler/`、`Documentation/mm/`、`Documentation/filesystems/`

## 📝 说明

- 验证层命令在 Linux（内核 5.x/6.x + ext4）环境下使用；`strace`、`debugfs`、`slabtop` 需相应权限。
- 本站基于 GitHub Pages 构建，站点首页为 `index.html`，本文件用于仓库首页展示。
