# copy_rx

极简 Zola 主题。参考了 [woooo.tech 的分类页](https://www.woooo.tech/zh-cn/blog/categories/)，但只借用了几处：
等宽字体、圆角胶囊导航、「圆点标题 + 左侧竖线 + 分隔行」的文章列表、标签胶囊。
背景图、搜索、多语言、评论等都没有搬过来。

## 页面

| 模板 | 用于 | 内容 |
| --- | --- | --- |
| `index.html` | 首页 | 头像 / 链接，文章按年份分组 |
| `blog.html` | `/blog/categories/` | 按文章的**第一个标签**分组（A–Z），组内按日期倒序 |
| `blog-page.html` | 每篇文章 | 标题、日期、阅读时间、标签、可折叠目录、正文 |
| `about-page.html` | `/about/` | 关于页 |
| `404.html` | 404 | — |

- `extra.draft = false` 的文章才会显示；草稿在列表里隐藏，直接访问时显示「文章未公开」。
- 每篇文章至少要有一个标签（第一个标签就是它的分类）。
- 不显示 `cover_image` / `cover_sentence`（正文里的图片照常显示）。
- 明暗主题默认跟随系统，右上角按钮可手动切换（记在 localStorage）。

## 配置

`theme.toml` 的 `[extra]` 里有首页用到的默认值，可在站点 `config.toml` 的 `[extra]` 中覆盖：

```toml
[extra]
copy_rx_avatar = "https://..."   # 留空则不显示头像
copy_rx_github = "https://github.com/..."
copy_rx_email  = "you@example.com"
```

颜色、字体、宽度都在 `static/css/copy_rx.css` 顶部的变量里。

## 兼容性

CI 用 Zola 0.22（Tera v1），本地 Homebrew 是 Zola 0.23（Tera v2），模板只用了两者都支持的写法。
修改模板时请避免：`macro` / `import`、`map` / `filter` / `slice` / `concat` 过滤器、带参数的 test（如 `starting_with(...)`）、`now()`。
