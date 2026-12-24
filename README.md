# omofun Linux 移植版 (2.0.5)

基于官方 Windows 安装包 2.0.5 的 `app.asar` 与 Linux 版 Electron 38.7.2 组装，应用代码未改动，可直接在 Linux x64 上运行。

## 下载

从 [Releases](../../releases) 下载 `omofun-2.0.5-linux-x64.tar.gz`：

```bash
tar -xzf omofun-2.0.5-linux-x64.tar.gz
cd omofun-2.0.5-linux-x64
./omofun
```

## 说明

- 若启动报 SUID sandbox / chrome-sandbox 错误，使用 `./omofun --no-sandbox`
- 桌面快捷方式：把目录内 `omofun.desktop` 复制到 `~/.local/share/applications/`（内含绝对路径，移动目录后需修改）
- 开机自启设置在 Linux 上不生效，需要请自行创建 `~/.config/autostart/omofun.desktop`
- 配置/数据目录：`~/.config/omofun`
- 仅支持 x64
