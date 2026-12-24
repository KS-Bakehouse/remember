# 第三方依赖许可证审计报告（2026-12-24）

- **审计基线**：`KS-Bakehouse/remember`（提交 `06906a8`，`1.0.7+48`）
- **审计范围**：
  1. Python 后端便携包依赖与测试工具：通过隔离虚拟环境 `importlib.metadata` 实际读取 **43 个已安装分发包**（覆盖 `server/requirements-portable.txt` 全量 34 个精确版本）；
  2. Flutter 客户端直接依赖：从 `app/pubspec.lock` 解析（共 **69 个锁定包**，其中 **9 个非 SDK 直接依赖**）；
  3. 仓库声明：Apache-2.0（详见 `THIRD_PARTY_NOTICES.md`）。

---

## 一、核心风险摘要

| 风险项 | 依赖版本 | 许可证 | 严重度 | 当前代码影响 |
| :--- | :--- | :--- | :--- | :--- |
| **`pymupdf`** | `1.28.2` | **AGPL-3.0 / 商业双许可** | 🔴 **Release Blocker** | 仅 2 个源文件直接调用（共 4 个基础 API，见第三节） |
| `certifi` | `2026.7.22` | MPL-2.0 | 🟡 低（弱 Copyleft） | 按文件级分发，保留版权声明与许可证文本即可 |
| `python-dateutil` | `2.9.0.post0` | `Dual License`（元数据简写） | 🟡 低（需补全文本） | 实际分发时建议留存上游 Apache-2.0 / BSD-3-Clause 声明 |
| `faster-whisper` / Qwen / FFmpeg | 未纳入 `requirements-portable.txt` | 待按实际分发形态核查 | 🟡 按分发范围核查 | 本仓库源码与便携包均未内置模型权重及 FFmpeg 可执行文件 |

---

## 二、Python 已安装分发包全量清单（43 项）

| 包名 | 版本 | 元数据许可证 | 风险分级 |
| :--- | :--- | :--- | :--- |
| `aiosqlite` | `0.22.1` | MIT License | 🟢 宽松许可 |
| `annotated-doc` | `0.0.5` | MIT | 🟢 宽松许可 |
| `annotated-types` | `0.8.0` | MIT | 🟢 宽松许可 |
| `anyio` | `4.14.2` | MIT | 🟢 宽松许可 |
| `certifi` | `2026.7.22` | MPL-2.0 | 🟡 弱 Copyleft 留档 |
| `click` | `8.5.0` | BSD-3-Clause | 🟢 宽松许可 |
| `colorama` | `0.4.6` | BSD License | 🟢 宽松许可 |
| `fastapi` | `0.141.1` | MIT | 🟢 宽松许可 |
| `greenlet` | `3.5.5` | MIT AND PSF-2.0 | 🟢 宽松许可 |
| `h11` | `0.16.0` | MIT | 🟢 宽松许可 |
| `httpcore` | `1.0.9` | BSD-3-Clause | 🟢 宽松许可 |
| `httpx` | `0.28.1` | BSD-3-Clause | 🟢 宽松许可 |
| `icalendar` | `7.3.0` | BSD-2-Clause | 🟢 宽松许可 |
| `idna` | `3.19` | BSD-3-Clause | 🟢 宽松许可 |
| `iniconfig` | `2.3.1` | MIT | 🟢 宽松许可 |
| `lxml` | `6.1.3` | BSD-3-Clause | 🟢 宽松许可 |
| `packaging` | `26.4` | Apache-2.0 OR BSD-2-Clause | 🟢 宽松许可 |
| `pillow` | `12.3.0` | MIT-CMU | 🟢 宽松许可 |
| `pip` | `26.3.1` | MIT | 🟢 宽松许可 |
| `pluggy` | `1.7.0` | MIT | 🟢 宽松许可 |
| `pydantic` | `2.13.5` | MIT | 🟢 宽松许可 |
| `pydantic-settings` | `2.15.0` | MIT | 🟢 宽松许可 |
| `pydantic_core` | `2.46.5` | MIT | 🟢 宽松许可 |
| `Pygments` | `2.21.1` | BSD-2-Clause | 🟢 宽松许可 |
| `pymupdf` | `1.28.2` | Dual Licensed - GNU AFFERO GPL 3.0 or Artifex Commercial License | 🔴 高风险阻塞（AGPL-3.0/商业） |
| `pytest` | `9.2.0` | MIT | 🟢 宽松许可 |
| `pytest-asyncio` | `1.5.0` | Apache-2.0 | 🟢 宽松许可 |
| `python-dateutil` | `2.9.0.post0` | Dual License | 🟡 元数据需核对（上游为 Apache-2.0/BSD） |
| `python-dotenv` | `1.2.3` | BSD-3-Clause | 🟢 宽松许可 |
| `python-multipart` | `0.0.32` | Apache-2.0 | 🟢 宽松许可 |
| `python-pptx` | `1.0.2` | MIT | 🟢 宽松许可 |
| `PyYAML` | `6.0.3` | MIT | 🟢 宽松许可 |
| `ruff` | `0.17.8` | MIT | 🟢 宽松许可 |
| `six` | `1.17.0` | MIT | 🟢 宽松许可 |
| `SQLAlchemy` | `2.0.54` | MIT | 🟢 宽松许可 |
| `starlette` | `1.6.0` | BSD-3-Clause | 🟢 宽松许可 |
| `structlog` | `26.1.0` | MIT OR Apache-2.0 | 🟢 宽松许可 |
| `tenacity` | `9.1.4` | Apache 2.0 | 🟢 宽松许可 |
| `typing-inspection` | `0.4.4` | MIT | 🟢 宽松许可 |
| `typing_extensions` | `4.16.0` | PSF-2.0 | 🟢 宽松许可 |
| `tzdata` | `2026.4` | Apache-2.0 | 🟢 宽松许可 |
| `uvicorn` | `0.53.0` | BSD-3-Clause | 🟢 宽松许可 |
| `xlsxwriter` | `3.2.9` | BSD-2-Clause | 🟢 宽松许可 |

> 说明：`server/requirements.txt` 额外声明了开发/云端/模型可选依赖（`alembic`、`asyncpg`、`faster-whisper`、`openai`、`boto3`），因不在便携包安装清单内，本次未装入隔离环境；如后续随客户端分发，需补充同口径扫描。

---

## 三、PyMuPDF（AGPL-3.0）代码引用核查与无侵入迁移评估

对 `server/` 下全部 `.py` 文件执行全量正则扫描，仅发现 **2 个文件、9 处出现**：

| 文件与行号 | 调用 API | 功能用途 |
| :--- | :--- | :--- |
| `server/app/providers/vision/cloud_vision.py:118,126,137` | `fitz.open`、`document.page_count`、`document.load_page`、`page.get_pixmap(matrix=fitz.Matrix(2.2, 2.2))`、`pixmap.save` | 将指定 PDF 页渲染为 PNG 供多模态视觉读取 |
| `server/app/services/textbook_service.py:126,140` | `pymupdf.open`、`len(doc)`、`doc[idx].get_pixmap(dpi=150)`、`pix.save` | 将指定教材页渲染为 PNG |
| `server/app/services/textbook_service.py:163,181` | `pymupdf.open`、`doc[idx].get_text()` | 提取指定 PDF 页内嵌文本流 |

### 兼容 Apache-2.0 的 3 种治理路径对比

| 方案 | 许可兼容性 | 改动成本 | 优缺点 |
| :--- | :--- | :--- | :--- |
| **方案 A（推荐）：`pypdfium2`（渲染） + `pypdf`（文本提取）** | Apache-2.0 / BSD-3-Clause（完全兼容） | **低**（仅替换上述 2 个文件内约 30 行封装，对外接口不变） | 彻底解除 AGPL 传染风险；`pypdfium2` 基于 PDFium 渲染速度与质量成熟 |
| **方案 B：购买 Artifex PyMuPDF 商业许可** | 合规 | 零代码改动 | 持续付费，不适合学生开源/免费工具 |
| **方案 C：整项目改为 AGPL-3.0 兼容分发** | 合规 | 低（改声明与源码提供方式） | 放弃 Apache-2.0 单一许可，限制下游闭源使用 |

---

## 四、Flutter 客户端直接依赖清单（源自 `app/pubspec.lock`）

锁文件共包含 **69 个包**，以下为 `app/pubspec.yaml` 声明的 **9 个非 SDK 直接依赖**：

| 包名 | 锁定版本 | 依赖类型 | 许可证复核状态 |
| :--- | :--- | :--- | :--- |
| `crypto` | `3.0.8` | `direct main` | 待联网/Flutter 环境复核 SPDX |
| `dio` | `5.11.1` | `direct main` | 待联网/Flutter 环境复核 SPDX |
| `flutter_lints` | `3.0.2` | `direct dev` | 待联网/Flutter 环境复核 SPDX |
| `flutter_markdown` | `0.7.7+1` | `direct main` | 待联网/Flutter 环境复核 SPDX |
| `flutter_math_fork` | `0.7.2` | `direct main` | 待联网/Flutter 环境复核 SPDX |
| `intl` | `0.19.0` | `direct main` | 待联网/Flutter 环境复核 SPDX |
| `markdown` | `7.3.0` | `direct main` | 待联网/Flutter 环境复核 SPDX |
| `path_provider` | `2.1.5` | `direct main` | 待联网/Flutter 环境复核 SPDX |
| `shared_preferences` | `2.5.3` | `direct main` | 待联网/Flutter 环境复核 SPDX |

> 注：本机未安装 Flutter SDK，未从 pub.dev 缓存批量读取各包 `LICENSE` 原文。后续在配置了 Flutter 环境的 CI 或开发机上，可通过 `flutter pub deps` + `LicenseRegistry` 导出完整声明清单补齐闭环。
