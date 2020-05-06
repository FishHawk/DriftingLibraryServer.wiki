# DriftingLibraryServer

这是漂流图书馆的服务器端，包含一个express服务器和一个基于electron的启动器。

## 如何运行

运行`drifting-library.exe`，进入启动器并填写参数。

- `端口`：服务器端口，端口号应当在1024到65535之间（比如8080）。
- `库目录`：存放漫画的文件夹路径（比如E:\library），文件夹必须存在。

输入参数正确并点击启动，就可以启动服务器，启动后服务器的日志会输出在下面，如下图所示。如果要关闭服务器，关闭窗口即可。

如果想检测服务器是否启动，可以打开浏览器访问`http://localhost:8080/test`。如果显示Hello World!，则服务器运行正常。

![screenshot](/home/wh/Projects/DriftingLibraryServer.wiki/Home.assets/screenshot.png)

### 进阶

服务器可以直接启动，指令格式为`node server/index.js [port] [address]`，port是端口号，address是库文件夹，文件夹必须存在。

举例：`node server/index.js 8080 /home/xx/Projects/DriftingLibrary/default`。