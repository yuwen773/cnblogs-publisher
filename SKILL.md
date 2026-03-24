---
name: cnblogs-publisher
description: 发布博客到博客园（cnblogs.com）。当用户需要向博客园发布文章、编辑文章、删除文章、上传图片、获取分类列表，或请求将 Markdown/内容发布到博客园时触发。
---

# CNBlogs Publisher

通过 MetaWeblog API 将文章发布到博客园，支持文章润色功能。

## 配置管理

配置文件保存在 skill 目录的 `assets/.cnblogs_config`，跨平台兼容。

首次使用自动提示输入以下配置：

- **api_url**: `https://rpc.cnblogs.com/metaweblog/account`
- **blog_id**: 博客园后台 -> 管理 -> 设置 -> 博客接口 获取
- **username**: 博客园用户名
- **token**: 博客园后台获取的密钥

### 更新配置

首次配置后会保存到 skill 目录，无需手动管理。

## 发布文章

### Step 0: 润色检查 (MANDATORY - Do NOT Skip)

> ⚠️ MANDATORY RULE: 发布前必须完成润色检查，确保文章质量和作者署名正确。

使用 `--file` 参数发布时，在发布前执行以下检查：

#### 0.1 检查作者署名

读取文件内容，检查是否有作者署名信息：

1. **用户已指定作者**: 如果用户在请求中指定了 `--author "姓名"` 或说明了作者名 → 使用指定作者
2. **原文章有署名**: 如果文章有现有署名（如 `*by 作者*`、`**作者**`、`—— 作者`、`*本文档由...*`），**必须询问用户**：
   - "文章发现署名 [原署名]，需要保留、修改还是删除？"
   - **STOP here. Do NOT proceed to Step 1 until user responds.**
3. **无署名**: 如果没有署名且用户未指定，**必须询问用户**：
   - "是否需要添加署名？如需要请提供作者名"
   - **STOP here. Do NOT proceed to Step 1 until user responds.**

#### 0.2 询问是否需要润色

在确认作者署名后，询问：

"在发布前，是否需要先润色这篇文章？（润色包括：结构调整、语言优化、格式规范化、添加 TL;DR）"

- 如果用户回答"需要"或"润色" → 执行 0.3 润色流程
- 如果用户回答"不需要"或"直接发布" → 跳到 Step 1

#### 0.3 执行润色

如果用户需要润色，按照以下流程修改文件：

1. **结构调整**: 按照文章类型优化结构（技术博客 / 资讯汇总 / 个人博客）
2. **语言润色**: 修正语法、改善表达、增强可读性
3. **格式优化**: 标题层级、代码块、列表等
4. **TL;DR**: 长文章（>1000字）自动添加摘要
5. **去除废话**: 删除"众所周知"、"标志着"、"可以看出"等套话

**重要**: 直接修改原文件，不要创建新文件。

润色完成后 → 继续 Step 1 发布流程。

---

### Step 1: 发布文章

#### 1.1 直接发布

用户提供文章标题和内容后，直接调用 `scripts/publish.py`：

```bash
python scripts/publish.py new --title "标题" --content "内容" [--categories "分类1,分类2"]
```

#### 1.2 带文件发布

文章内容在文件中时：

```bash
python scripts/publish.py new --title "标题" --file ./post.md [--categories "技术,Python"]
```

### 常用 categories

查看可用分类：

```bash
python scripts/publish.py categories
```

### 上传图片

```bash
python scripts/publish.py upload --file ./image.png
```

## 编辑文章

```bash
python scripts/publish.py edit --post-id <文章ID> --title "新标题" --content "新内容"
```

## 删除文章

```bash
python scripts/publish.py delete --post-id <文章ID>
```

## 获取文章列表

```bash
python scripts/publish.py recent --count 10
```

## 完整 API 参考

见 [references/MetaWeblog.md](references/MetaWeblog.md)

## 注意事项

- **配置文件**: 保存在 `assets/.cnblogs_config`，跨平台兼容
- **XML 转义**: 内容中的 `&`、`<`、`>`、`"`、`'` 会自动转义
- **Token 过期**: 如发布失败提示认证错误，删除 `assets/.cnblogs_config` 重新配置
- **重复标题**: 博客园允许重复标题，但建议保持唯一
- **分类不存在**: 会自动使用默认分类
- **Windows/Linux 兼容**: 使用 Python 脚本，跨平台兼容
