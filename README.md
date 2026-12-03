# Teaching Notes Sidebar

[简体中文](#中文) · [Chrome manual checks](docs/chrome-debug-checklist.md)

Chinese Teaching Note Builder is a Manifest V3 extension for teachers preparing Chinese vocabulary or sentence notes. Paste or type Chinese in Chrome's side panel, choose a level, and get a note plus an English explanation. The extension does not read the current page or inject UI into it.

## Install and use

1. Clone or download this repository. Use desktop Chrome with the [Side Panel API](https://developer.chrome.com/docs/extensions/reference/api/sidePanel) (available in Chrome 114 and later).
2. Open `chrome://extensions/`. Turn on **Developer mode**, select **Load unpacked**, and choose the repository folder containing [manifest.json](manifest.json). No Node.js, build step, or package install is needed to load it.
3. Pin the extension and click its toolbar icon to open the side panel. In the extension's **Options**, select a provider and model, enter your own API key, and save. DeepSeek is selected by default.
4. Start with synthetic input such as `经济发展`. Choose **A** for pinyin only, **B** for Chinese with word-grouped pinyin, or **C** for Chinese only. The English explanation is separate in each mode. Click **Generate**.
5. Copy the note, the explanation, or all fields. **Export MD** downloads notes already saved by successful generations. It does not include unsaved edits. **Reset** clears the visible fields and returns to A, but does not erase saved notes.

This repository documents unpacked installation. It does not provide a Chrome Web Store installation link.

## Providers and data

- The settings list eight built-in providers (DeepSeek, MiniMax, GLM, OpenAI, Claude, Kimi, Qwen, and Gemini) and a **Custom** OpenAI-compatible option. Model and region access depend on the account and provider. The configured model IDs are not a guarantee of current availability.
- **Generate** sends the input and level instructions directly to the selected API, with your key used to authenticate. **Test Connection** sends a small synthetic prompt to that API with your key. Either may be billable. Note generation is not offline, and provider retention is governed by the provider's terms.
- **Custom** requires a complete API URL. The app accepts HTTPS or loopback HTTP and rejects redirects. Saving a URL does not grant browser access to its origin. The manifest only grants host permissions to the eight built-in hosts. A different endpoint may fail if it does not allow the extension's origin. See [Chrome's cross-origin request rules](https://developer.chrome.com/docs/extensions/develop/concepts/network-requests).
- The API key, settings, draft input and level, and saved source text and notes persist in `chrome.storage.local` in the Chrome profile. It is not a credential vault. Use synthetic examples when trying the extension, and keep learner records, keys and exported notes out of public issues and screenshots.

## Project map and checks

| Entry | Purpose |
| --- | --- |
| [manifest.json](manifest.json) and [background.js](background.js) | Extension permissions, menu entry points and toolbar action. |
| [sidepanel.html](sidepanel.html) and [sidepanel.js](sidepanel.js) | Input, A/B/C levels, generation, copy and Markdown export. |
| [settings.html](settings.html) and [settings.js](settings.js) | Provider, model and API key settings. |
| [lib/llm-client.js](lib/llm-client.js), [lib/prompt-builder.js](lib/prompt-builder.js) and [lib/storage.js](lib/storage.js) | Provider requests, teaching prompt construction and local persistence. |
| [tests/](tests/) and [CI workflow](.github/workflows/ci.yml) | Automated fixture tests and version alignment check. |
| [Chrome debug checklist](docs/chrome-debug-checklist.md) | Manual scenarios for the current side-panel UI. The March 2026 plans are historical. |
| [SECURITY.md](SECURITY.md) | How to report security issues privately. |

For local tests, use Node.js 22.12+ in the 22.x line, or Node.js 24 or later. The CI job uses Node.js 20, which requires 20.19+ for the locked Vite version.

```sh
npm ci
npm test
```

Installing the locked dev dependencies may contact npm. Vitest and jsdom use simulated Chrome APIs and provider responses. The suite does not load an extension in a real Chrome profile or check live model availability. In the debug checklist, steps that use a real key and endpoint require a separate live test.

## 中文

这是一个 Chrome 教学笔记侧边栏。输入或粘贴中文后，选择 **A**（仅拼音）、**B**（中文与按词拼音）或 **C**（仅中文），即可生成笔记和独立的英文释义。扩展不读取当前网页，也不往网页注入界面。

- **安装**：用支持侧边栏的桌面 Chrome 打开 `chrome://extensions/`，打开开发者模式，点「加载已解压的扩展程序」，选中包含 `manifest.json` 的仓库根目录。无需构建或安装 npm 包。固定图标后，点图标打开侧边栏。
- **使用**：在扩展选项里选服务商和模型，保存自己的 API Key。先用「经济发展」等合成文字测试。成功生成后会自动保存。**Export MD** 导出已保存笔记，不含未保存的编辑。**Reset** 只清空面板，不删除历史笔记。
- **数据**：生成请求会把输入和级别要求直接发给所选服务商，并使用 API Key 鉴权。「Test Connection」也会发真实请求，两种操作都可能计费。Key、草稿和笔记都存在本 Chrome 配置的本地扩展存储里，不是加密保险库。不要提交学生资料或在公开截图中展示 Key。
- **验证**：上面的 `npm ci` 和 `npm test` 使用模拟数据和接口。真实 Chrome 安装请参照[手动检查清单](docs/chrome-debug-checklist.md)，不要把模拟测试通过当成真实服务商可用。

## Credits and license · 致谢与许可证

Maintained by [Tony Sheng](https://github.com/shengdabai). Related projects include [Insidebar AI](https://github.com/shengdabai/insidebar-ai), [FreeSpace](https://github.com/shengdabai/freespace) and [Browser Extensions](https://github.com/shengdabai/browser-extensions).

This project is licensed under the [MIT License](LICENSE).
