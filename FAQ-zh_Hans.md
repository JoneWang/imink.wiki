## 使用 imink 时我的数据安全吗？

使用 imink 需要通过你的任天堂账号登录，获取游戏数据，在此过程中所有的请求，都使用安全的 HTTPS。

### 登录中的安全

与 NSO 应用使用相同的请求流程。并且目标服务器是完全安全可信的，是直接访问任天堂的官方服务器。

### 游戏数据

与你有关联的游戏数据将完全保存在本地，不会向上传到任何地方。

#### imink API

我们创建了一些 API 供 imink 使用：

[imink API Documentation](https://github.com/JoneWang/imink/wiki/imink-API-Documentation)

### 登录流程

![Login Flow](https://github.com/JoneWang/imink/raw/master/Resources/Login%20Flow.svg)
