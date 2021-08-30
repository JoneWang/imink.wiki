## 使用 imink 时我的数据安全吗？

使用 imink 需要通过你的任天堂账号登录，获取游戏数据，在此过程中所有的请求，都使用安全的 HTTPS。

### 登录中的安全

登录中，将会请求以下三个服务器：

##### SplatNet2

与 NSO 应用使用相同的请求流程。并且目标服务器是完全安全可信的，是直接访问任天堂的官方服务器。

### 游戏数据

与你有关联的游戏数据将完全保存在本地，不会向上传到任何地方。

***注意：如果删除应用将会导致数据丢失（未来将会加入导出数据功能）。***

#### imink API

为了 imink 更加方便的使用，以下与游戏相关的 API 将被使用。此 API 将不会上传数据，并且数据和用户无关联。

[imink API Documentation](https://github.com/JoneWang/imink/wiki/imink-API-Documentation)