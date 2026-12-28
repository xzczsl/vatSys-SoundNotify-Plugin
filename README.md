# vatSys-SoundNotify-Plugin

针对vatSys提示音过少而设计，解决目前发现的使用痛点，提升管制体验

本文件经过脱敏，体验一般。若想找回‘曾经’的体验请联系我或自定义

## 安装

退出 vatSys，将解压后的 `SoundNotify` 文件夹放入 `bin\Plugins` 或当前 Profile 的 `Plugins` 目录，重新启动。.wav文件支持自定义（现在的wav文件都是凑数的，麻烦自定义。或者找我要配置好的）

## 设置

在 vatSys 的 `Settings > Sound Notify` 中勾选声音开关。消息开关即时生效，启动声音开关在下次启动时生效。开关保存到 `%LOCALAPPDATA%\SoundNotify\switches.ini`。

编辑 `SoundNotify.ini` 可设置音频路径，重启后生效。路径支持插件文件夹内的相对路径或绝对路径。建议使用标准 PCM WAV 文件。

| 类型 | 配置项 | 默认文件 |
|---|---|---|
| 启动 | StartupFile | startup.wav |
| 私聊 | PrivateFile | private.wav |
| ATC 消息 | ATCFile | atc.wav |
| 系统消息 | SystemFile | system.wav |
| 频率文本 | RadioFile | radio.wav |
| 报错 | ErrorFile | error.wav |
| WX 天气变黄 | WXFile | wx.wav |
| 连接 | ConnectFile | connect.wav |
| 断开连接 | DisconnectFile | disconnect.wav |
| 对方接受交接 | HandoffFile | handoff.wav |
| 对方请求你接手 | HandinFile | handin.wav |
| 对方拒绝交接 | RejectedFile | rejected.wav |

旧版 `MessageFile` 仍可作为未指定独立文件时的通用回退路径。升级时使用新版 INI 可获得默认的区分音效。

本版在对应插件声音开启时，尝试移除 vatSys 的原生消息音回调。关闭该类插件声音会恢复原生回调。

针对 vatSys 0.4.9305.35667 编译
