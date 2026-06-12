# 灵启塔罗 · 命运启示录

**ORACULUM TAROT** — 一款 Dark Academia 风格的塔罗占卜单页应用，零外部依赖，纯原生 HTML/CSS/JS。

![灵启塔罗](https://img.shields.io/badge/灵启塔罗-命运启示录-gold)

---

## 预览

在浏览器中打开 `index.html` 即可运行，或通过本地服务器：

```bash
python3 -m http.server 8080
# 访问 http://localhost:8080
```

## 功能

- **78 张完整塔罗牌库**：22 张大阿尔卡纳（手写 SVG）+ 56 张小阿尔卡纳（程序生成）
- **3D 齿轮牌阵**：CSS 3D 透视旋转，支持拖拽惯性物理、鼠标/触屏交互
- **递进式抽牌状态机**：单牌阵直接爆破揭示，三牌阵逐张飘落+最终爆破
- **Web Audio 合成音效**：圣殿钟鸣、轻触微鸣、启示琶音
- **Canvas 粒子系统**：鼠标轨迹粒子 + 卡牌爆破粒子
- **AI 魔法解牌引擎**：接入 Deepseek API，千人千面个性化命运解读
- **墨水打字机动画**：流式文本逐字浮现，配合低频微鸣音效
- **护身符壁纸**：将抽中的牌面保存为手机壁纸

---

## 配置 AI 解牌引擎

默认使用本地牌意数据库。如需启用 AI 个性化解牌：

1. 前往 [Deepseek API](https://platform.deepseek.com/) 获取 API Key或其他项目的API
2. 在 `index.html` 中找到下面这行（约第 653 行）：

```js
var GEMINI_API_KEY='YOUR_API_KEY_HERE';
```

3. 将 `YOUR_API_KEY_HERE` 替换为你的 API Key：

```js
var GEMINI_API_KEY='sk-xxxxxxxxxxxxxxxxxxxxxxxx';
```

4. 保存文件，刷新页面即可体验 AI 命运判词。

> 如果未配置 Key 或 API 请求失败，系统会自动降级为本地硬核牌意数据库，不会影响正常使用。

---

## 技术栈

| 模块 | 实现 |
|------|------|
| 视觉风格 | 纯 CSS（系统字体、3D 透视、动画关键帧） |
| 牌面图形 | 内联 SVG（手写大阿尔卡纳 + 程序模板小阿尔卡纳） |
| 3D 齿轮 | CSS `preserve-3d` + `translate3d` + `rotateY` |
| 音效 | Web Audio API（OscillatorNode + GainNode） |
| 粒子 | Canvas 2D + `requestAnimationFrame` |
| AI 引擎 | Deepseek API（流式传输 + SSE 解析） |
| 打字机 | 异步逐字渲染 + 标点智能停顿 |

---

## 牌阵说明

- **单牌裁决**：抽一张牌，直指问题核心
- **三牌抉择**：抽三张牌，分别对应过去 · 现在 · 未来

---

## 项目结构

```
命运启示录/
├── index.html    # 唯一文件，包含全部 CSS / HTML / JS
└── README.md
```

---

## License

MIT
