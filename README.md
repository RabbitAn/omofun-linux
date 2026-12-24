# omofun Linux 移植版 (2.0.5，去广告)

基于官方 Windows 安装包 2.0.5 的 `app.asar` 与 Linux 版 Electron 38.7.2 组装，可在 Linux x64 上直接运行。

## 下载

从 [Releases](../../releases) 下载 `omofun-2.0.5-linux-x64.tar.gz`：

```bash
tar -xzf omofun-2.0.5-linux-x64.tar.gz
cd omofun-2.0.5-linux-x64
./omofun
```

## 改动与说明

- 去掉了详情页的播放器下方横幅广告位与右侧顶部广告位（屏蔽广告配置加载，单行补丁）
- 播放接口由服务端强制要求登录（未登录返回 UNAUTHENTICATED），客户端无法绕过；登录一次后 token 保存在 `~/.config/omofun` 自动续期
- 若启动报 SUID sandbox / chrome-sandbox 错误，使用 `./omofun --no-sandbox`
- 桌面快捷方式：把目录内 `omofun.desktop` 复制到 `~/.local/share/applications/`（内含绝对路径，移动目录后需修改）
- 开机自启设置在 Linux 上不生效，需要请自行创建 `~/.config/autostart/omofun.desktop`
- 配置/数据目录：`~/.config/omofun`
- 仅支持 x64
