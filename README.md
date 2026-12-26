# Moyu-Whitelist

[订阅模块](https://raw.githubusercontent.com/NatsumeHaChi/Moyu-Whitelist/main/Moyu.module) · [最近成功检查](last-check.txt) · [运行记录](https://github.com/NatsumeHaChi/Moyu-Whitelist/actions/workflows/moyu.yml)

Shadowrocket → 配置 → 模块 → ＋，粘贴订阅模块的原始链接并启用。设置 → 自动更新 → 模块，选择 1 天。停用旧版及其他修改解密列表的模块。请保留自己的主配置。

## 范围与限制

- 每天 UTC 19:17（北京时间次日 03:17）计划检查 [墨鱼 ddgksf2013 StartUpAds](https://ddgksf2013.top/rewrite/StartUpAds.conf)，也可在 Actions 手动运行。调度可能延迟。最近成功时间为 UTC。
- 工作流内置 14 个整域拦截和 94 条基础路径，来自 ddgksf2013 的 StartUpAds 和 BilibiliAds 存档筛选改写。基础规则不会随上游自动删除，B 站专项规则保持固定。
- 每次重新计算额外路径，只接受固定 87 个主机上符合筛选条件的简单广告路径和已审核模板。忽略未知主机、敏感关键词及上游脚本。校验失败时不发布。请勿手改生成文件。
- 模块覆盖解密主机列表，不自动开启 HTTPS 解密。关闭解密时仍可使用整域拦截。启用后同一主机上的其他 HTTPS 路径也可能被解密，无法按 App 身份隔离。要求金融 App 全部免解密时请保持解密关闭。
