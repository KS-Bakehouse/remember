# 参与贡献（Contributing Guide）

欢迎参与 Remember 的协作开发、测试验收与文档完善。

## 协作流程

1. **不要直接向 `main` 提交改动**。请从最新的 `main` 创建功能/修复分支（如 `chore/...`、`ci/...`、`fix/...`、`docs/...`）。
2. 提交 Pull Request（PR）并等待仓库维护者审阅与自动检查通过后再合并。
3. 本仓库 `.github/workflows/release.yml` 通过 `scripts/release_gate.py` 管控发版：仅当 `app/pubspec.yaml` 的版本号与 build code 同步递增时才会触发打包与发布。**文档、CI 与测试类 PR 请勿修改 `app/pubspec.yaml` 版本号。**

## 本地验证命令

```powershell
# 后端依赖与测试（建议使用独立虚拟环境）
python -m venv server/.venv
server/.venv/Scripts/python.exe -m pip install -r server/requirements-portable.txt pytest pytest-asyncio ruff
cd server
.\.venv\Scripts\python.exe -m pytest -q

# 脚本单测（需确保 git 在 PATH 中）
cd ..
server/.venv/Scripts/python.exe -m pytest scripts -q

# 代码风格检查
server/.venv/Scripts/python.exe -m ruff check server/app scripts
```

客户端验证（需 Flutter 3.24.5）：

```powershell
cd app
flutter pub get
flutter analyze
flutter test
```

## 安全与脱敏红线

提交 PR 前请确认不包含：
- 个人录音、课堂笔记、扫描教材、数据库文件（`*.db`）
- 本机绝对路径、访问令牌、API 密钥、签名私钥（`*.jks`）或 `*.user.*` 本地配置
