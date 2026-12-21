> ⚠️ **已停止维护 · 不再继续更新**
> 本模组不再更新：不会适配后续游戏版本，也不再修复问题。
> 现有版本与说明保留在此，仅供存档与自行取用；游戏更新后可能失效。
> This mod is no longer maintained. No further updates or compatibility fixes will be provided.

---

# 电弧发射器：五重电弧

- 保留原电弧类型和 55 米范围；用五个相同枪口节点同时放电，**五道电弧可能命中同一目标**
- 两个可选模式均设为自动、80 RPM；不再提供非自动的备用模式
- 最短 / 完整 / 过量蓄力时间设为 0.55 / 0.60 / 0.65 秒；开启安全模式后蓄满自动发射
- 没有把电弧换成雷霆的短程电弧

## 依赖

**只需要 Bingus Shared Loader v15 及以上**（或兼容的新版本）。

无需其他前置，下载即用。

## 安装

导入本包到 Arsenal / HD2 Mod Manager，**只启用一个同名版本**，启用后部署，彻底退出游戏再重新启动。Loader 放到列表最后（若开启「首个 mod 优先」则放最前）。进入飞船后等候约 10 秒再取出武器测试。

## 版本与适配

- 适配游戏构建 **25327279**。
- 运行时受保护写入与回读已通过，用户已实测确认生效。
- 多道电弧、持续按住扳机连射和副模式切换仍建议自行复核。

## 日志

```
%LOCALAPPDATA%\CowboyBingus\Helldivers2\Logs\ArcThrowerEnhanced.log
```

写入成功会记录 `applied_template_gameplay_unverified`；数据不匹配时记录 `*_not_write` 并**拒绝写入**，不会强行覆盖。

## 注意

- 内存模组属**客户端运行时改动**：只在本次游戏会话内生效，退出游戏即恢复原状。
- 联机表现可能与队友不一致，并存在**反作弊风险**。建议仅在知情固定队环境中使用。
- 卸载：用管理器禁用本包并重新部署；手动安装需保持 `patch_N` 编号连续，**不要直接删除中间编号的文件**。

### Noncommercial use / 非商业使用

[STARM-NC-1.0](LICENSE) applies only to the author’s original contributions. Free sharing and modifications require attribution. Free public videos and streams may earn platform ad revenue. Other commercial use requires written permission. Anthropic is excluded. Third-party terms remain in effect.

仅限作者原创部分。允许署名后免费转载和修改，免费公开的实况、展示、评测和教程可获得平台广告分成。其他商用须另获书面许可。禁止 Anthropic 使用。第三方内容沿用原授权。
