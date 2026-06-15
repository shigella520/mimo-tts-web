# MiMo TTS v2.5 极简语音合成工具

> 目前 TTS 模型限时免费中。

一个基于 Web 的极简语音合成界面，用于与小米 MiMo `mimo-v2.5-tts` 预置音色模型交互。

## 功能特点

- 语音合成：将文本转换为自然语音
- 唱歌模式：支持 v2.5 官方推荐的 `(唱歌)` 标签
- 风格标签：支持情绪、语调、音色定位、方言、角色扮演等标签
- 音频标签：插入 `[咳嗽]`、`[停顿]`、`[轻笑]`、`[深呼吸]` 等细粒度控制
- 导演提示：通过 `user` 消息传入语速、气息、停顿、情绪等自然语言指令
- 音色选择：内置官方文档中的预置音色，同时支持手动填写自定义 Voice ID
- 下载导出：支持下载音频和复制 Base64 数据
- 本地存储：可选保存 API Key 到本地

## 快速开始

### 1. 获取 API Key

前往 [小米 MiMo 开发者平台](https://platform.xiaomimimo.com/#/console/api-keys) 注册并获取 API Key。

### 2. 打开工具

直接在浏览器中打开 `index.html` 文件，无需安装任何依赖。

### 3. 配置与使用

1. 在 **API 配置** 区域输入你的 API Key。
2. 勾选 **保存到本地**（可选）。
3. 在 **合成配置** 区域选择风格标签、填写导演提示、插入音频标签并输入要合成的文本。
4. 选择预置音色，或在自定义 Voice ID 中填写平台里的其它音色 ID。
5. 点击 **生成语音**。
6. 在 **生成结果** 区域播放、下载或复制音频。

## 技术栈

- 前端：纯 HTML5 + CSS3 + JavaScript
- API：小米 MiMo `mimo-v2.5-tts`
- 特性：响应式设计、无依赖、开箱即用

## 项目结构

```text
mimo-tts-tool/
├── index.html      # 主界面文件（包含所有代码）
└── README.md       # 本文件
```

这是一个单文件应用，所有 HTML、CSS 和 JavaScript 都包含在 `index.html` 中，便于部署和分享。

## API 参考

### 请求地址

```http
POST https://api.xiaomimimo.com/v1/chat/completions
```

### 请求头

| 参数 | 值 |
|------|-----|
| Content-Type | application/json |
| api-key | 你的 API Key |

### 请求体示例

```json
{
  "model": "mimo-v2.5-tts",
  "messages": [
    {
      "role": "user",
      "content": "用明亮、兴奋、语速稍快的声音，像刚分享好消息一样。"
    },
    {
      "role": "assistant",
      "content": "(开心 清亮)我今天超级开心！因为能帮到你真是太棒了！"
    }
  ],
  "audio": {
    "format": "wav",
    "voice": "mimo_default"
  }
}
```

### 响应示例

```json
{
  "choices": [
    {
      "message": {
        "audio": {
          "data": "base64encodedaudio...",
          "format": "wav",
          "voice": "mimo_default"
        }
      }
    }
  ]
}
```

## v2.5 使用要点

- 目标合成文本必须放在 `role: assistant` 的 `content` 字段中。
- `role: user` 的消息是可选导演提示，不会被朗读，可用于控制语气与风格。
- 风格标签放在目标文本开头，格式为 `(风格1 风格2)待合成内容`。
- 唱歌建议使用 `(唱歌)歌词`，歌词建议采用中文。
- 音频标签可插入到文本任意位置，例如 `我没事[停顿]只是有点累了`。
- 这个极简工具当前使用非流式 `mimo-v2.5-tts` 预置音色模型；音色设计和音色复刻模型没有内置在当前界面中。
- 如果平台或账号中可见更多可用音色，可直接把对应 Voice ID 填到“自定义 Voice ID”中，工具会原样传入 `audio.voice`。

## 音色

官方 v2.5 文档当前列出的预置音色如下：

| 音色名 | Voice ID | 语言 | 性别 |
|--------|----------|------|------|
| MiMo-默认 | `mimo_default` | 因部署集群而异 | 因部署集群而异 |
| 冰糖 | `冰糖` | 中文 | 女性 |
| 茉莉 | `茉莉` | 中文 | 女性 |
| 苏打 | `苏打` | 中文 | 男性 |
| 白桦 | `白桦` | 中文 | 男性 |
| Mia | `Mia` | 英文 | 女性 |
| Chloe | `Chloe` | 英文 | 女性 |
| Milo | `Milo` | 英文 | 男性 |
| Dean | `Dean` | 英文 | 男性 |

页面里的“自定义 Voice ID”会覆盖下拉框选择，适合使用官方文档未列出但平台可用的音色。

## 自定义开发

添加新的风格标签：

```html
<span class="tag" data-style="新风格">新风格</span>
```

添加新的音频标签按钮：

```html
<button class="event-btn" onclick="insertEvent('[新事件]')">新事件</button>
```

添加新的快速模板：

```javascript
newtemplate: {
    user: '导演提示',
    assistant: '合成文本内容'
}
```

## 注意事项

1. API Key 安全：建议仅在本地环境保存 API Key，公共环境请手动输入。
2. 网络要求：需要能够访问 `api.xiaomimimo.com`。
3. 文本长度：单次合成文本建议不超过 500 字。
4. 使用限制：请遵守小米 MiMo API 的使用条款和限制。

## 更新日志

### v1.1.0 (2026-06-15)

- 升级模型为 `mimo-v2.5-tts`
- 替换旧版 `<style>...</style>` 风格语法为 v2.5 `(风格)` 标签
- 增加 v2.5 预置音色列表
- 支持自定义 Voice ID
- 更新音频标签和快速模板
- 更新 README API 示例与使用说明

### v1.0.0 (2026-03-24)

- 初始版本发布
- 支持唱歌模式
- 支持预设风格标签
- 支持声音事件
- 支持快速模板
- 响应式设计
- 本地存储 API Key
