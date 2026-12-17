# 微信小游戏 SDK v4.0.9

2026-12-14

适用包型为微信基础包和微信全量包。修复 `getUserLabel` 解密后上报 `wx_iaa_feature` 丢失 `wx_iaa_value` 的问题：4.0.6–4.0.8 没有拆开解密结果里的 `decode_data`，档位值没有随事件上报。其他接口、包型和 4.0.8 一致。

## 下载与换包

1. 选择项目原有包型，下载同一文件夹里的 `index.js` 和 `tencent-sdk.js`，完整替换工程 `channelSDK` 中对应的 SDK 文件。重新构建后确认实际加载版本为 `4.0.9`。
2. 初始化、登录、支付和 `getUserLabel(params, callback)` 调用都不用改。
3. 微信真机冷启动并登录，调用一次 `getUserLabel`，确认上报的 `wx_iaa_feature` 带 `wx_iaa_value`。

## 文件校验

| 文件 | 字节 | SHA-256 |
| --- | ---: | --- |
| [微信基础包/index.js](./微信基础包/index.js) | 170,529 | `24f87ce15d7506722e8d9ea3452bba93014c1009d04ff258c57698f276600485` |
| [微信基础包/tencent-sdk.js](./微信基础包/tencent-sdk.js) | 63,756 | `01b40ac17a9dc054eb222246db2faff46460bbdf3c5a2a3a1bad0d091b9ffbf6` |
| [微信全量包/index.js](./微信全量包/index.js) | 191,704 | `92ba56fb33c6b1520655ea8805f9d45e929d6a638385123da3555ad3f2b1d678` |
| [微信全量包/tencent-sdk.js](./微信全量包/tencent-sdk.js) | 63,756 | `01b40ac17a9dc054eb222246db2faff46460bbdf3c5a2a3a1bad0d091b9ffbf6` |

[构建源码与回归用例](https://git.jiaxianghudong.com/rx-frontend/Rxsdkv3/-/commit/59bd9733309f30ea37f331ebc76325390b17adec)。在 4.0.8 正式包的构建源码上只改了 `getUserLabel` 的解析。两个包型通过了隔离环境的 IAA 查询、档位上报、0 档和失败回调检查。
