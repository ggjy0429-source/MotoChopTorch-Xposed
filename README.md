# MotoChopTorch-Xposed

系统级仿摩托罗拉（Moto）砍动摇一摇手电筒 Xposed 模块。

## 核心特点
* **零额外后台进程**：直接 Hook 系统框架（`PhoneWindowManager`），不驻留任何独立后台服务，内存占用几乎为 0（< 2MB）。
* **仿 Moto 砍动波形算法**：基于线性加速度传感器（`TYPE_LINEAR_ACCELERATION`），仅识别横向往复甩动，自动过滤上下颠簸与走路杂波。
* **防口袋误触**：调用距离传感器（`TYPE_PROXIMITY`），屏幕被遮挡时自动屏蔽触发。
* **广泛兼容**：支持 Android 8.0 至最新高版本安卓系统（需配合 LSPosed 使用）。

## 使用方法
1. 在右侧 **Releases** 页面下载最新版的 `.apk` 安装包并安装。
2. 打开 **LSPosed 管理器** -> 启用本模块 -> 作用域**仅勾选“系统框架”（System Framework）**。
3. **重启手机**后，快速横向甩动手机两次（伴随震动反馈）即可开关后置手电筒。
