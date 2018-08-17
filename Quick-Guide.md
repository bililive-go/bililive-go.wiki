# Bililive-go 快速指南

## 一些基本使用🌰

- 启动bgo，监听一个直播间

    `bililive-go -i https://www.panda.tv/10300`

- 启动bgo，同时监听多个直播间（每个`-i`后面跟一个直播间）

    `bililive-go -i https://www.panda.tv/10300 -i https://live.bilibili.com/1010`

- 启动bgo，监听一个直播间并指定录像文件的输出路径到`/Users/chigusa/Movies`

    `bililive-go -i https://www.panda.tv/10300 -o /Users/chigusa/Movies`