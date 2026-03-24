# CNBlogs Publisher

通过 MetaWeblog API 将文章发布到博客园（cnblogs.com）的 Claude Code 技能，支持文章润色。

## 功能特性

- **发布文章** - 支持 Markdown 自动转 HTML，一键发布到博客园
- **编辑文章** - 通过 Post ID 编辑已有文章
- **删除文章** - 通过 Post ID 删除文章
- **上传图片** - 支持图片上传到博客园
- **获取分类** - 查看博客园可用分类
- **自动提取标题** - 从 Markdown 文件自动提取标题
- **文章润色** - 发布前自动检查作者署名、询问是否需要润色（结构调整、语言优化、格式规范化、添加 TL;DR）

## 安装

```bash
npx skills add yuwen773/cnblogs-publisher
```

## 配置

首次使用时会提示输入以下配置信息，自动保存到 skill 目录的 `assets/.cnblogs_config`：

| 配置项 | 说明 |
|--------|------|
| api_url | `https://rpc.cnblogs.com/metaweblog/你的用户名` |
| blog_id | 博客园后台 -> 管理 -> 设置 -> 博客接口 获取 |
| username | 博客园用户名 |
| token | 博客园后台获取的密钥 |

### 更新配置

删除 `assets/.cnblogs_config` 后重新使用即可。

## 使用方法

### 发布文章

```bash
# 从文件发布（自动提取标题、询问润色）
python scripts/publish.py new --title "标题" --file ./post.md --categories "技术"

# 直接发布
python scripts/publish.py new --title "标题" --content "内容" --categories "技术,AI"
```

**发布流程（带润色）：**

1. 检查作者署名 → 询问保留/修改/删除
2. 询问是否需要润色
3. 如需润色 → 执行润色（结构调整+语言优化+格式优化+TL;DR）
4. 发布到博客园

### 编辑文章

```bash
python scripts/publish.py edit --post-id <文章ID> --title "新标题" --file ./new-post.md
```

### 删除文章

```bash
python scripts/publish.py delete --post-id <文章ID>
```

### 查看分类

```bash
python scripts/publish.py categories
```

### 上传图片

```bash
python scripts/publish.py upload --file ./image.png
```

## 项目结构

```
cnblogs-publisher/
├── SKILL.md              # 技能定义
├── README.md             # 中文说明
├── README.en.md          # English documentation
├── LICENSE               # MIT 许可证
├── .gitignore            # Git 忽略配置
├── assets/               # 资源目录（配置文件）
│   └── .cnblogs_config   # 博客园 API 配置（敏感信息，不上传）
├── scripts/
│   └── publish.py        # 发布脚本
└── references/
    └── MetaWeblog.md     # API 参考文档
```

## 技术栈

- Python 3
- MetaWeblog API
- mistune (Markdown 转 HTML)

## 注意事项

- Token 过期后删除 `assets/.cnblogs_config` 重新配置
- 博客园允许重复标题，但建议保持唯一
- 配置文件保存在 skill 目录，Windows/macOS/Linux 跨平台兼容
- `assets/.cnblogs_config` 已加入 .gitignore，不会被提交到 Git

## License

MIT License
