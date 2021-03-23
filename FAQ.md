# Is my data safe while using imink?

Syncing battle and Salmon Run results in imink requires you to log in with your Nintendo Account. All the connection is secure and the requests are performed solely over HTTPS.

## Login Security

Requests will be sent to the following three servers during the login process:

##### SplatNet 2

This is the official Nintendo server providing service for Nintendo Switch Online app.

##### flapg API ([@NexusMine](https://twitter.com/NexusMine))

The use of this API is to return a value f that can be sent to Nintendo to generate an iksm_session cookie, which is used to access SplatNet 2 information (e.g. stage rotation, shop, user battles). The value f is calculated from gen_audio_h and gen_audio_h2 in libvoip.so of Nintendo Switch Online app.

This API is also used by [splatnet2statink](https://github.com/frozenpandaman/splatnet2statink) and [ikaWidget2](https://apps.apple.com/us/app/id1271025591).

[More information](https://github.com/frozenpandaman/splatnet2statink/wiki/api-docs)

##### splatnet2statink API ([@frozenpandaman](https://twitter.com/frozenpandaman))

To prevent abuse, the splatnet2statink API must be used in conjunction with flapg API in order to generate f tokens.

If you wish use the flapg API and splatnet2statink API, please reach out their respective developers for prior approval.

[More information](https://github.com/frozenpandaman/splatnet2statink/wiki/api-docs)

## Game Data

All your personal game data will only be stored locally on your device, and will not be uploaded anywhere else.

Reminder: Uninstalling the app will remove all the app data stored locally. We may support data export in the future.

## imink API

The following APIs are adopted to make imink easier to use. These APIs won’t make any requests or uploads, and is not related to the user or personal data.

##### Fetching battle schedule

https://api.imink.jone.wang/schedules

##### Fetching Salmon Run schedule

https://api.imink.jone.wang/salmonrun_schedules