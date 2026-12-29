# Loft · 笔记本电脑分解
先看 07_output/Loft_v1.0.mp4 和 08_preview/Contact.jpg。试片是中间一镜，初版是完整低码率审片，均不另计时长。

SH02 第 240 帧可见键盘、触控板和下盖之间的间隔。选中 CTRL | Loft，在姿态模式查看 Keys、Deck 和两侧 Pivot。SH01 第 1 帧与 SH03 第 240 帧的分件世界矩阵最大分量差为 0。

请在 Blender 4.5.3 LTS 打开 01_project 中的独立镜头。每镜本地帧 1–240，输出至相对目录 04_render 对应镜号。按数字键盘 0 进入相机，空格播放。完整还原后打开 05_edit/Master.blend 复核 720 帧相对路径剪辑。工程使用 Cycles，原机为 RTX 3050 Laptop GPU。其他硬件请按设备选择渲染后端。舞台采用图形化材质，利用表面法线与视角控制轮廓高光和明暗。

08_preview/Checks 中的同帧核对图按原图、复渲、成片排列。Edit_test.jpg 对比副本改材质、相机关键帧及重烘后的画面与重开原件后的画面。逐镜文件和时间码见 shotlist.csv。
