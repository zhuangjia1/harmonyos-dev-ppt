# harmonyos-dev-ppt

鸿蒙（HarmonyOS）应用开发与上架流程 — PPT 与示例代码包

包含内容：
- harmonyos-dev-ppt.pptx：约 20 页的培训 PPT（偏鸿蒙蓝风格），每页带讲稿（Speaker Notes）
- slides.md：PPT 的 Markdown 源（可用 Pandoc / decktape / md-to-pptx 转换为 PPTX）
- demo-source/
  - minimal-hap/: 最小 ArkUI（ArkTS/JS）示例工程，可在 DevEco Studio 模拟器运行
  - packaging/: 打包、签名、导出说明与脚本（示例 keystore 使用说明，不包含私钥）
- assets/: 封面图、截图资源
- release.zip：zip 包含 PPTX + demo-source + README (later)

如何使用：
1. 克隆本仓库：
   git clone https://github.com/zhuangjia1/harmonyos-dev-ppt.git

2. 生成 PPTX（本仓库包含 slides.md Markdown 源）：
   - 本地使用 pandoc + reveal.js 或 pandoc + python-pptx 等工具将 slides.md 转为 PPTX。
   - 推荐方法（��要安装 pandoc 和 pandoc-pptx 或 nodejs md-to-pptx 工具）：
     1) 安装 nodejs，然后安装 md-to-pptx: npm i -g md-to-pptx
     2) md-to-pptx slides.md -o harmonyos-dev-ppt.pptx --theme=blue
   - 或者使用我们的 online/CI script（见 demo-source/packaging/convert.sh）

3. 运行示例（最小 HAP）：
   - 打开 DevEco Studio → Import Project → 选择 demo-source/minimal-hap
   - 运行到模拟器或真机，参见 demo-source/minimal-hap/README.md 获取详细步骤

许可证：MIT