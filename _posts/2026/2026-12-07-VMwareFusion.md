---
layout: post
title:  VMware Fusion 问题解决
date:   2026-12-07 00:09:05
categories: VMware Mac
---

* content
{:toc}

MacBookPro（macOS 27.2.1）上使用 VMware Fusion 26.0.1 遇到的几个问题及解决方法

### 阻止关机

#### 问题

MacBookPro 关机时被 VMware Fusion 阻止

执行 ```ps -ef|grep vm``` 和 ```ps -ef|grep fusion```，把查出来的进程都杀掉了，但是 VMware Fusion 在状态栏还是有小黑点、点击图标还是有退出选项，说明进程没有杀干净

#### 解决

	sudo killall -9 vmware-vmx vmnet-natd "VMware Fusion"

按进程名强杀三个关键进程：

- ```vmware-vmx```：虚拟机核心进程，一台运行中的虚拟机对应一个，只要它还在，系统就认为 VMware 没有退出
- ```vmnet-natd```：NAT 网络守护进程，由 root 启动，所以需要 ```sudo```
- ```VMware Fusion```：主程序，名字带空格需要引号

### 升级系统后打开卡死

#### 问题

MacBookPro 系统升级到 27.2.1 后，VMware Fusion 打开就卡死

搜索确认这是一个已知问题，是 Fusion 26.0.1 与 macOS 27.2.x 的兼容性 bug，与虚拟机窗口顶部工具栏的 Devices（设备）按钮有关：新版 AppKit 改变了行为，Fusion 在工具栏布局期间调用 ```-[NSSegmentedCell setSegmentCount:]``` 时会抛出异常，导致卡死或直接崩溃退出

#### 解决

	defaults write com.vmware.fusion fusionDevicesToolbarItemIsExpanded -bool false

该命令把工具栏 Devices 项的展开状态改为收起，避开触发异常的代码路径

执行后重新打开 VMware Fusion 即可。注意：不要点击工具栏上的展开按钮，点了还会崩溃

### 打开虚拟机时崩溃

#### 问题

打开虚拟机时 VMware Fusion 直接崩溃退出，crash log 关键信息如下：

	Exception Type:    EXC_BREAKPOINT (SIGTRAP)
	Version:             26.0.1 (25689522)
	OS Version:          macOS 27.2.1 (26B131)

	Application Specific Backtrace 0:
	3   AppKit            -[NSWindow(NSDisplayCycle) _postWindowNeedsUpdateConstraints] + 1716
	9   AppKit            -[NSView setNeedsUpdateConstraints:] + 452
	11  AppKit            -[NSSegmentedCell setSegmentCount:] + 272
	12  VMware Fusion     VMware Fusion + 2332208
	16  AppKit            -[NSView layout] + 652
	17  AppKit            -[NSToolbarItemViewer layout] + 52

	Thread 0 Crashed::  Dispatch queue: com.apple.main-thread
	0   AppKit            +[NSApplication _crashOnException:] + 268

可以看出崩溃点就是上一节说的工具栏布局问题：```NSToolbarItemViewer layout``` 布局期间调用 ```NSSegmentedCell setSegmentCount:```，AppKit 抛出异常，最终在 ```+[NSApplication _crashOnException:]``` 崩溃

#### 解决

同上一节：

	defaults write com.vmware.fusion fusionDevicesToolbarItemIsExpanded -bool false

### 参考

- [VMware Fusion 26.0.1 conflicts with Mac OS Update 27.2.1 - Broadcom Community](https://community.broadcom.com/vmware-cloud-foundation/discussion/vmware-fusion-26-0-1-26h1u1-conflicts-with-mac-os-update-27-2-1)
- [VMWare fusion on macOS 27.2 won't boot any windows 11 VM - Reddit](https://www.reddit.com/r/vmware/comments/1xcr95p/vmware_fusion_on_macos_272_wont_boot_any_windows)
- [VMware Fusion crashing on VM launch on macOS 27 Golden Gate - Wade Tregaskis](https://wadetregaskis.com/vmware-fusion-crashing-on-vm-launch-on-macos-27-golden-gate)
