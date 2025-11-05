# packaging

包含打包与签名的参考说明

步骤（示例）：
1. 使用 DevEco Studio 导出 HAP：Build -> Build Bundle / Build -> Generate HAP
2. 签名：使用 Keystore（.jks 或 .keystore），在导出时填写签名信息
3. 版本号与包名：确保 versionCode / versionName 与 module.json 中一致
4. 上架注意：准备隐私政策 URL、测试账号、兼容性说明

示例脚本（convert.sh）：
```
#!/bin/bash
# 依赖：nodejs + md-to-pptx 或 pandoc
if command -v md-to-pptx >/dev/null 2>&1; then
  md-to-pptx slides.md -o harmonyos-dev-ppt.pptx --theme=blue
else
  echo "请先安装 md-to-pptx: npm i -g md-to-pptx 或安装 pandoc"
fi
```
