## 1.使用 imink 时我的数据安全吗？

使用 imink 需要通过你的任天堂账号登录，获取游戏数据，在此过程中所有的请求，都使用安全的 HTTPS。你的游戏数据将只会保存在本地（同时这将意味着删除应用将会导致数据丢失）。

### 登录中的安全

登录中，将会请求以下三个服务器：

#### SplatNet2

与 NSO 应用使用相同的请求流程。并且目标服务器是完全安全可信的，是直接访问任天堂的官方服务器。

#### flapg API ([@NexusMine](https://twitter.com/NexusMine))

此 API 的作用仅为计算登录授权中的 f 参数。f 参数由 NSO app 中，libvoip.so 中的 gen_audio_h 和 gen_audio_h2 计算。此算法由 [@NexusMine](https://twitter.com/NexusMine) 破解并提供。

f 参数将决定是否能正常获取最终的 iksm_session（获取游戏数据必须使用 iksm_session）。在 [splatnet2statink](https://github.com/frozenpandaman/splatnet2statink) 和 [ikaWidget2](https://apps.apple.com/us/app/id1271025591) 两个项目中也使用此 API。

[More information](https://github.com/frozenpandaman/splatnet2statink/wiki/api-docs)

#### splatnet2statink API ([@frozenpandaman](https://twitter.com/frozenpandaman))

为了避免 flapg API 被滥用，必须使用此 API 进行授权才可以使用。

_如果你想使用 flapg API 和 splatnet2statink API，则必须联系他们并获得批准_

[More information](https://github.com/frozenpandaman/splatnet2statink/wiki/api-docs)

### 游戏数据

游戏数据完全保存在本地，不会向上传到任何地方。如果删除应用将会导致数据丢失（未来将会加入导出数据功能）。

#### imink API

为了 imink 更加方便的使用，以下与游戏相关的 API 将被使用。此 API 将不会上传任何数据，并且数据和用户无关联。

##### https://api.imink.jone.wang/schedules

获取当前战斗日程

##### https://api.imink.jone.wang/salmonrun_schedules

获取打工日程