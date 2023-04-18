## 创建你的Python环境

要想让bot跑起来，没有一个Python的环境怎么办？

本篇wiki会教你在你的电脑/云服务器上搭建好可以运行`KOOK`机器人的Python环境

## 1.windows

在windows下写Python代码的方式有很多种，这里我介绍的是`vs code`

如果你已经有了Pycham等代码环境，直接使用即可，也没必要看这篇wiki😋

### 1.1安装Python

> 进入Python官网 https://www.python.org/

找到download，下载最新的Python版本包

<img src="https://user-images.githubusercontent.com/87506951/179712281-aa143a64-4a01-46c5-9ddd-0fde875c1811.png" width="660px" height="400px">

这里下载官方推荐的`installer`即可

<img src="https://user-images.githubusercontent.com/87506951/179712444-c6d7e24f-2371-4f93-b166-a8fc17ac561b.png" width="700px" height="250px">

>注：如果下载速度很慢，可以考虑使用迅雷等下载工具

下载完成后，打开安装包，**无脑下一步**即可！

安装完毕后，在windows开始中找到`命令提示符`，也就是windows平台的cmd工具。

在里面输入`Python`，出现以下界面即为安装成功！

<img src="https://user-images.githubusercontent.com/87506951/179713050-d14f2fc0-02c9-438e-9222-eebe691746fb.png" width="780px" height="180px">

### 1.2 安装VSC
>微软官网下载 https://code.visualstudio.com/

安装同样是无脑下一步！

注：请不要修改VSC的安装位置，可能导致VSC**无法正常运行**Python程序！

打开VSC后，界面是英文的。别急，让我们安装几个插件，就可以愉快使用了

点击左侧的这个按钮进入插件面版

<img src="https://user-images.githubusercontent.com/87506951/179714852-d8fb0cdd-e138-4cf4-8d34-82e6cbd26f86.png" width="200px" height="200px">

在这里可以安装插件，需要安装的插件有下面这些
```c
Chinese(Simplified)  //VSC汉化插件
Python  //python环境
Pylance //python环境
Pip Manager //安装、管理pip包
Terminal Here //方便我们打开终端
vscode-json //json格式化插件
```
下好上面的插件后，你的左侧应该会多出来一个`pip manager`的按钮，在这里可以下载运行KOOK机器人需要的包

<img src="https://user-images.githubusercontent.com/87506951/179716151-1df7d324-e4ea-4846-b6d8-1cf01b86b14a.png" width="200px" height="250px">

到这里，windows下的Python环境搭建就完成了！

### 1.3 尝试写个最简单的Python代码

在VSC里面创建一个`test.py`文件（这里会让你选择一个工作目录，弄一个新的文件夹就可以了）

填入下面的代码

```python
print('hello world')
```
按`CTRL+SHIFT+T`打开命令面板（左下角齿轮也可以打开），输入`Terminal Here`，选择下面这个选项

<img src="https://user-images.githubusercontent.com/87506951/179716727-b8096325-d594-424b-b645-b5e091b1ef1c.png" width="500px" height="70px">

在VSC的底部会打开这样的一个终端

<img src="https://user-images.githubusercontent.com/87506951/179717037-14be3e91-89fc-48f1-8698-53bc3fb17105.png" width="400px" height="120px">

我们在这里输入`Python test.py`，即可运行刚刚写的hello world代码

如果一切正常，应该是会输出这样的结果

![image](https://user-images.githubusercontent.com/87506951/179717221-51182eb5-57ad-4832-a0e7-4655be20353e.png)

完成配置！

----

## 2.Linux平台

关于Linux平台的Python环境搭建，可以参考[01-Linux_install_python](https://github.com/Aewait/Valorant-Kook-Bot/wiki/01-Linux_install_python)

请**不要**直接使用ROOT用户操作！！

这里就不多说啦！
