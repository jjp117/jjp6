# 视频添加器

把电脑里的视频和图片，一键变成大疆相机认得的文件，直接放进相机的相册文件夹。

<h3 align="center">
  <a href="https://github.com/jjp117/jjp6/releases/">
    <img src="https://img.shields.io/badge/下载-Windows%20发行客户端-16A34A?style=for-the-badge" alt="下载 Windows 发行客户端">
  </a>
</h3>

## 这是什么

大疆运动相机 / Pocket / 无人机拍出来的视频，是**成对**存放的：

```
DJI_20261227190138_0013_D.MP4     ← 正片
DJI_20261227190138_0013_D.LRF     ← 低码率伴随文件，名字必须和 MP4 一样
```

相机只认这种命名，且两者缺一不可。图片则是：

```
DJI_20261113112738_0001_D.JPG
```

手动重命名、复制粘贴一对一对做非常慢，**视频添加器**把这件事全自动完成：

- 选一个盘符（相机存储卡）→ 自动找到 `DCIM\DJI_xxx_xxx` 相册文件夹 → 扫描现有文件
- 拖进视频 / 图片（或点一下选择文件），按拖入顺序处理
- 视频自动生成同名 **MP4 + LRF** 两份；不是 H.264 的自动用 FFmpeg 转成 H.264
- 图片自动转成 **JPG**
- 时间戳用系统当前时间（`DJI_年月日时分秒_编号_D`，14 位，图片和视频一致），编号从现有最大编号往后排
- 完成后弹出系统通知「任务已完成」
- 关窗不退出，缩成右下角小窗后台运行；开机自动启动
- 绿色免安装，**只有一个 exe**：FFmpeg 与 FFprobe 已经嵌在 exe 内部，首次用到时自动解到临时目录调用，exe 同目录不需要任何其它文件
- 界面跟随系统深浅色

## 下载 / 安装

到上面的按钮下载 `视频添加器.exe`，双击即用。不需要安装，不需要管理员权限，不需要旁边放任何文件。

## 使用方法

1. 插上相机或读卡器，打开 `视频添加器.exe`
2. 第一个下拉框选盘符，例如 `K:\`
3. 程序自动进 `DCIM` 找 `DJI_xxx_xxx` 相册文件夹：只有一个会自动选中；有多个在第二个下拉框选
4. 扫描完成后，把视频 / 图片拖到下方绿色虚线框里（或点它打开文件选择框）
5. 点「开始加入」，等进度条走完即可

第一次打开会有一个三页向导：点任意位置下一页，右键上一页；免责声明需要滚动到底部才能按「确定」。向导走完后会在 exe 同目录生成 `wizard.done` 文件，之后不再弹出；删掉这个文件，下次打开就会重新出现向导。

## 支持格式

| 类型 | 支持 |
| --- | --- |
| 视频 | mp4 / mov / m4v / mkv / avi / flv / wmv / webm / 3gp / ts / mts / m2ts / mpg / mpeg |
| 图片 | jpg / jpeg / png / bmp / webp / gif / tif / tiff |

其他文件（例如 txt 文本）会被直接拒绝，不会做任何处理。

## 工作原理

1. 开始加入前，现场重扫相册文件夹里所有文件，取最大编号（例如 0027）；每个新文件编号 = 最大 + 1（0028、0029……）
2. 视频：复制到缓存；用 FFprobe 检测视频流编码，不是 H.264 就转 H.264/AAC MP4；再复制成 `*.MP4` 和 `*.LRF` 两份写入相册文件夹，修改时间设为当前时间
3. 图片：非 JPG 用 FFmpeg 转 JPG；JPG 直接复制；修改时间设为当前时间
4. 命名：`DJI_<yyyyMMddHHmmss>_<4位编号>_D.JPG`（图片）、`DJI_<yyyyMMddHHmmss>_<4位编号>_D.MP4/.LRF`（视频）
5. 不修改、不删除任何原始文件

## 开机自启与后台

- 首次运行自动写入 `HKCU\Software\Microsoft\Windows\CurrentVersion\Run`，开机在右下角小窗运行
- 点主窗口右上角 ✕ 不会退出：缩成右下角小窗；双击小窗回到主界面，右键可退出
- 没有设置界面，也不提供关闭自启的开关

## 开源协议

本项目按 **GNU Affero General Public License v3.0（AGPL-3.0）** 开源协议发布。

你可以自由使用、修改、分发；但如果你修改了本项目，无论以何种方式分发，甚至只是把它部署成网络服务供他人使用，都必须公开你修改后的完整源码，并同样以 AGPL-3.0 授权。详见 [LICENSE](LICENSE)。

本项目与深圳市大疆创新科技有限公司无任何关联

## 第三方组件

- [FFmpeg](https://ffmpeg.org/) / FFprobe：用于视频转码、编码探测与图片格式转换，遵循其自身的 LGPL/GPL 许可，已嵌入 exe 内部分发。

## 源码结构

```
VideoAdder.csproj   工程文件（.NET Framework 4.8 WinForms）
Program.cs          入口
App.cs              主窗口 / 小窗 / 托盘通知协调
MainForm.cs         主界面：选盘符、扫描、拖入、开始加入
WizardForm.cs       首次打开的三页向导
MiniForm.cs         右下角后台小窗
Dji.cs              大疆命名规则
Ffmpeg.cs           内嵌 FFmpeg/FFprobe 的释放与调用
Theme.cs            深浅色主题
Store.cs            wizard.done 与开机自启
app.manifest        清单
app.ico             程序图标
```

## 自行编译

需要 .NET SDK。把 `ffmpeg.exe`、`ffprobe.exe`、`app.ico` 放在工程目录后：

```powershell
dotnet publish -c Release -o .\EXE
```

`EXE\视频添加器.exe` 就是最终成品（FFmpeg / FFprobe 已嵌在 exe 里）。
