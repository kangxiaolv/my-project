# dsh-images（第三方插件，随仓库保存）

- 上游仓库：https://github.com/kadaliao/dsh-images
- 版本：0.13.0
- 取得来源：https://registry.npmjs.org/@kadaliao/dsh-images/-/dsh-images-0.13.0.tgz
- 取得日期：2026-12-17
- 许可：MIT，见本目录 `LICENSE`；内置配方的第三方许可见 `recipes/licenses/`。

本目录是该插件 npm 发布包的完整内容（含已构建的 `index.js` / `client.js` 与内置配方），
用于在 GitHub 不稳定时仍能随时取用；上游源码仓库不在此目录内。

注意：0.13.0 的 `package.json` 声明兼容 `@deepseek-ai/dsh-tools >=0.1.0-rc.6 <0.3.0`，
在 DSH 0.3.0-rc.2 上安装前需确认插件已发布兼容版本；放进本目录不会自动加载到 DSH。

## 更新方式（Git Bash）

```bash
cd /g/Github/my-project
rm -rf third_party/dsh-images
mkdir -p third_party/dsh-images
curl -L -o dsh-images.tgz https://registry.npmjs.org/@kadaliao/dsh-images/-/dsh-images-<版本号>.tgz
tar -xzf dsh-images.tgz -C third_party/dsh-images --strip-components=1
rm dsh-images.tgz
git add third_party/dsh-images && git commit -m "Update dsh-images to <版本号>" && git push
```
