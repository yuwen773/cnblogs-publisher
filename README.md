# CNBlogs Publisher

通过 MetaWeblog API 将文章发布到博客园（cnblogs.com）的 Claude Code 技能。

## 功能特性

- **发布文章** - 支持 Markdown 自动转 HTML，一键发布到博客园
- **编辑文章** - 通过 Post ID 编辑已有文章
- **删除文章** - 通过 Post ID 删除文章
- **上传图片** - 支持图片上传到博客园
- **获取分类** - 查看博客园可用分类
- **自动提取标题** - 从 Markdown 文件自动提取标题

## 安装

```bash
npx skills add yuwen773/cnblogs-publisher
```

## 配置

首次使用时会提示输入以下配置信息，自动保存到 `~/.cnblogs_config`：

| 配置项 | 说明 |
|--------|------|
| api_url | `https://rpc.cnblogs.com/metaweblog/你的用户名` |
| blog_id | 博客园后台 -> 管理 -> 设置 -> 博客接口 获取 |
| username | 博客园用户名 |
| token | 博客园后台获取的密钥 |

### 更新配置

```bash
rm ~/.cnblogs_config
```

## 使用方法

### 发布文章

```bash
# 直接发布
python scripts/publish.py new --title "标题" --content "内容" --categories "技术,AI"

# 从文件发布（自动提取标题）
python scripts/publish.py new --file ./post.md --categories "技术"
```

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

- Token 过期后删除 `~/.cnblogs_config` 重新配置
- 博客园允许重复标题，但建议保持唯一
- Windows/macOS/Linux 跨平台兼容

## License

MIT License
