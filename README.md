# Loft · 笔记本电脑分解

BB-0331　/　Blender 4.5.3 LTS　/　1920 × 1080　/　24 fps　/　30 秒

![每镜首中尾](Contact.jpg)

[中间一镜 · 10 秒](Trial_v0.1.mp4)　[完整审片 · 30 秒](Review_v0.9.mp4)　[1080p 成片](https://github.com/sansi112/loft-atelier-5485/releases/download/v1.1/Loft_Film.zip)　[源工程](Loft_Project.zip)

## 先看动作

SH02 第 240 帧可见键盘、触控板和下盖之间的间隔。选中 CTRL | Loft，在姿态模式查看 Keys、Deck 和两侧 Pivot。SH01 第 1 帧与 SH03 第 240 帧的分件世界矩阵最大分量差为 0。

解压独立工程包即可打开 01_project 中的三个镜头。剪辑轨道依赖完整图序，请先按下一节还原再打开 05_edit/Master.blend。小包中的全量清单用于最终核对。

## 还原与复验

在仓库根目录使用 Python 3.12.16，另将 Blender 4.5.3 LTS 和 FFmpeg 9.0.2 加入 PATH。完整下载约 587.3 MB，建议留 4 GB 可用空间。脚本使用无损 JPEG XL 传输 720 帧，恢复为每镜 240 张 RGB16 PNG。中断后可原命令续传，已有文件按 SHA-256 核验。请勿编辑恢复目录后再运行还原脚本。

~~~sh
python -m pip install -r requirements.txt
python restore.py ../delivery --jobs 4
python verify.py ../delivery/Loft
blender -b --factory-startup --disable-autoexec --python-exit-code 1 -P reopen.py -- ../delivery/Loft
~~~

[分镜表](shotlist.csv)　[核对图数据](Reproduction.csv)　[编辑测试](Edit_test.jpg)　[制作与授权](rights.md)　[第三方清单](third_party.csv)　[逐文件附件](contract_files.csv)

[直接播放或下载送审成片](07_output/Loft_v1.0.mp4)　[独立镜头](01_project/)　[剪辑](05_edit/)　[预览和验证](08_preview/)

根目录可直接浏览工程及媒体。04_render 的 720 张无损原图由本仓库的 Release 附件恢复。请按上面的命令在空目录中还原完整目录结构。
