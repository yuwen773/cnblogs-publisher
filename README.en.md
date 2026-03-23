# CNBlogs Publisher

A Claude Code skill for publishing articles to cnblogs.com via MetaWeblog API.

## Features

- **Publish Articles** - Markdown to HTML conversion, one-click publishing
- **Edit Articles** - Edit existing posts by Post ID
- **Delete Articles** - Remove posts by Post ID
- **Upload Images** - Upload images to cnblogs
- **List Categories** - View available categories
- **Auto Title Extraction** - Extract title from Markdown files automatically

## Installation

```bash
npx skills add yuwen773/cnblogs-publisher
```

## Configuration

On first use, you'll be prompted to enter configuration saved to `~/.cnblogs_config`:

| Config | Description |
|--------|-------------|
| api_url | `https://rpc.cnblogs.com/metaweblog/your-username` |
| blog_id | Get from cnblogs Admin -> Settings -> Blog Interface |
| username | Your cnblogs username |
| token | Token from cnblogs admin |

### Update Configuration

```bash
rm ~/.cnblogs_config
```

## Usage

### Publish Article

```bash
# Direct publish
python scripts/publish.py new --title "Title" --content "Content" --categories "Tech,AI"

# From file (auto extract title)
python scripts/publish.py new --file ./post.md --categories "Tech"
```

### Edit Article

```bash
python scripts/publish.py edit --post-id <POST_ID> --title "New Title" --file ./new-post.md
```

### Delete Article

```bash
python scripts/publish.py delete --post-id <POST_ID>
```

### List Categories

```bash
python scripts/publish.py categories
```

### Upload Image

```bash
python scripts/publish.py upload --file ./image.png
```

## Project Structure

```
cnblogs-publisher/
├── SKILL.md              # Skill definition
├── README.md             # Chinese documentation
├── README.en.md         # English documentation
├── LICENSE               # MIT License
├── scripts/
│   └── publish.py        # Publishing script
└── references/
    └── MetaWeblog.md     # API reference
```

## Tech Stack

- Python 3
- MetaWeblog API
- mistune (Markdown to HTML)

## Notes

- Delete `~/.cnblogs_config` to reconfigure if token expires
- cnblogs allows duplicate titles, but unique titles are recommended
- Cross-platform: Windows/macOS/Linux

## License

MIT License
