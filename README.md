# blog-friends

[English](#english) · [中文](#中文)

## English

This repository holds the friend list for my blog as a Nix flake. The flake turns the list into an HTML fragment (a `<ul class="friend-list">` of cards) that the blog's Friends page loads with `fetch()`, and it can also check that every friend's site is still online.

### Requirements

You need [Nix](https://nixos.org/download/) with flakes enabled. If you haven't enabled flakes yet, add the following line to `~/.config/nix/nix.conf`:

```text
experimental-features = nix-command flakes
```

### Adding a friend

Each friend is one entry in the `friends` list near the top of [`flake.nix`](flake.nix):

```nix
{
  name = "Example";
  url = "https://example.com/";
  icon = "https://example.com/avatar.png";
  description = "One line about the site.";
  rss = "https://example.com/atom.xml";
}
```

| Field | Required | Notes |
| --- | --- | --- |
| `name` | Yes | The site's name, shown in bold on the card. |
| `url` | Yes | The site's address. It must start with `https://`. |
| `icon` | No | An avatar image URL, which must start with `https://`. Without it, the card tries the site's `/favicon.ico`, and if that fails too, it shows the first letter of the name (or ❀ for names that don't start with a Latin letter or digit). |
| `description` | No | One line about the site, shown in grey and cut off after two lines. |
| `rss` | No | A feed URL, which must start with `https://`. It appears as `[ RSS ]` next to the name. |

After you edit the list, format the file and check that every entry is valid:

```sh
nix fmt flake.nix
nix flake check
```

`nix flake check` fails with a clear message when an entry is missing a required field or has a link that doesn't start with `https://`, for example `flake.nix: url for Example must start with https://`.

If you'd like to be listed on my blog, open a pull request that adds your entry. The CI checks below run on every pull request.

### Generating the fragment

`nix run` prints the fragment to standard output and writes nothing on its own, so you redirect it wherever you need it. From a clone of this repository:

```sh
nix run . > ../blog/content/friends/friends.html
```

You can also run the flake straight from GitHub without cloning it:

```sh
nix run github:fractuscontext/blog-friends > content/friends/friends.html
```

Every name, description and link is HTML-escaped before it reaches the fragment, because the page inserts the fragment with `innerHTML`. A name such as `<script>` therefore appears as plain text instead of running.

### Checking that friends' sites are up

```sh
nix run .#check
```

The check sends one request to each friend's `url`, waits up to 10 seconds, and doesn't follow redirects. Each friend gets one line:

| Line | Meaning | Fails the check |
| --- | --- | --- |
| `✅ Name` | The site answered with HTTP 200. | No |
| `🔀 Name: redirects (301)` | The site redirects elsewhere, so the `url` may need updating. | No |
| `❌ Name: HTTP 404` | The site answered with an error code. | Yes |
| `❌ Name: no response` | The request timed out, or the domain didn't resolve. | Yes |

The command exits with code 1 if any site fails, so it works in scripts and CI.

### Using the fragment on a website

The fragment relies on the classes `friend-list`, `friend-card`, `friend-icon`, `friend-body`, `friend-heading`, `friend-name`, `friend-rss` and `friend-blurb`, so your site's stylesheet needs rules for them. My blog's styles live in the [floral-cities](https://github.com/fractuscontext/hugo-theme-floral-cities) theme, in `assets/css/friends.css`.

Put `friends.html` next to the page and load it into an empty element:

```html
<div id="friends-stub"></div>

<script>
  fetch('./friends.html')
    .then((response) => {
      if (!response.ok) throw new Error(`HTTP ${response.status}`);
      return response.text();
    })
    .then((html) => {
      document.getElementById('friends-stub').innerHTML = html;
    });
</script>
```

Place the script after the element, so the element exists when the fetch finishes.

On a Hugo site, Hugo treats `.html` files inside `content/` as pages and won't copy them as plain files. To keep `friends.html` beside the page's `index.md`, tell Hugo that only Markdown files are pages, in `hugo.yaml`:

```yaml
contentTypes:
  text/markdown: {}
```

### Continuous integration

[`.github/workflows/ci.yml`](.github/workflows/ci.yml) runs on every push to `main`, on every pull request, every Monday at 00:00 UTC, and on demand from the Actions tab. It has two jobs:

| Job | What it does |
| --- | --- |
| `build` | Checks the formatting with `nix fmt -- --check`, validates the entries with `nix flake check`, generates `friends.html`, and uploads it as a `friends-html` artifact that you can download from the run page. |
| `health` | Runs `nix run .#check` against every friend's site. |

The health check is a separate job, so a friend's site being down doesn't hide whether the list itself is valid. It also runs on the weekly schedule, because sites can go offline when nobody touches this repository. A red `health` job on a pull request usually means an existing friend's site is down rather than that the new entry is wrong, so check which line shows ❌.

## 中文

这个仓库以 Nix flake 的形式保存我博客的友情链接列表。flake 会把列表转换成一段 HTML 片段（由卡片组成的 `<ul class="friend-list">`），博客的友链页面再用 `fetch()` 加载这段片段。同时，它也可以检查每位朋友的网站是否仍能访问。

### 环境要求

需要安装 [Nix](https://nixos.org/download/) 并启用 flakes。如果还没有启用 flakes，请在 `~/.config/nix/nix.conf` 中加入下面这一行：

```text
experimental-features = nix-command flakes
```

### 添加友链

每位朋友对应 [`flake.nix`](flake.nix) 开头附近 `friends` 列表中的一个条目：

```nix
{
  name = "Example";
  url = "https://example.com/";
  icon = "https://example.com/avatar.png";
  description = "一句话介绍这个网站。";
  rss = "https://example.com/atom.xml";
}
```

| 字段 | 是否必填 | 说明 |
| --- | --- | --- |
| `name` | 是 | 网站名称，以粗体显示在卡片上。 |
| `url` | 是 | 网站地址，必须以 `https://` 开头。 |
| `icon` | 否 | 头像图片的 URL，必须以 `https://` 开头。如果不填，卡片会尝试使用该网站的 `/favicon.ico`；如果这也加载失败，就显示名称的第一个字母（名称不以拉丁字母或数字开头时显示 ❀）。 |
| `description` | 否 | 一句话介绍，以灰色显示，超过两行的部分会被截断。 |
| `rss` | 否 | 订阅源的 URL，必须以 `https://` 开头，会以 `[ RSS ]` 的形式显示在名称旁边。 |

编辑列表之后，请格式化文件并检查所有条目是否有效：

```sh
nix fmt flake.nix
nix flake check
```

如果某个条目缺少必填字段，或者某个链接不以 `https://` 开头，`nix flake check` 会失败并给出明确的错误信息，例如 `flake.nix: url for Example must start with https://`。

如果你希望出现在我的博客上，请提交一个添加你自己条目的 pull request。每个 pull request 都会运行下文介绍的 CI 检查。

### 生成 HTML 片段

`nix run` 只把片段输出到标准输出，自身不会写入任何文件，因此你可以把输出重定向到需要的位置。在本仓库的克隆目录中运行：

```sh
nix run . > ../blog/content/friends/friends.html
```

也可以不克隆仓库，直接从 GitHub 运行：

```sh
nix run github:fractuscontext/blog-friends > content/friends/friends.html
```

由于页面使用 `innerHTML` 插入片段，所有名称、介绍和链接在写入片段之前都会经过 HTML 转义。因此，像 `<script>` 这样的名称只会显示为普通文字，而不会被执行。

### 检查朋友的网站是否在线

```sh
nix run .#check
```

检查程序会向每位朋友的 `url` 发送一次请求，最多等待 10 秒，并且不跟随重定向。每位朋友对应一行输出：

| 输出 | 含义 | 是否算作失败 |
| --- | --- | --- |
| `✅ Name` | 网站返回了 HTTP 200。 | 否 |
| `🔀 Name: redirects (301)` | 网站重定向到了别处，`url` 可能需要更新。 | 否 |
| `❌ Name: HTTP 404` | 网站返回了错误状态码。 | 是 |
| `❌ Name: no response` | 请求超时，或者域名无法解析。 | 是 |

只要有任何一个网站失败，命令就会以退出码 1 结束，所以它可以直接用在脚本和 CI 中。

### 在网站上使用片段

片段依赖以下 class：`friend-list`、`friend-card`、`friend-icon`、`friend-body`、`friend-heading`、`friend-name`、`friend-rss` 和 `friend-blurb`，因此你的网站样式表需要为它们编写规则。我博客的样式位于 [floral-cities](https://github.com/fractuscontext/hugo-theme-floral-cities) 主题的 `assets/css/friends.css` 中。

把 `friends.html` 放在页面旁边，然后把它加载到一个空元素中：

```html
<div id="friends-stub"></div>

<script>
  fetch('./friends.html')
    .then((response) => {
      if (!response.ok) throw new Error(`HTTP ${response.status}`);
      return response.text();
    })
    .then((html) => {
      document.getElementById('friends-stub').innerHTML = html;
    });
</script>
```

请把脚本放在元素之后，这样 fetch 完成时元素一定已经存在。

在 Hugo 网站中，Hugo 会把 `content/` 里的 `.html` 文件当作页面处理，而不会把它们当作普通文件复制。如果想让 `friends.html` 和页面的 `index.md` 放在同一个目录下，需要在 `hugo.yaml` 中告诉 Hugo 只有 Markdown 文件才是页面：

```yaml
contentTypes:
  text/markdown: {}
```

### 持续集成

[`.github/workflows/ci.yml`](.github/workflows/ci.yml) 会在每次推送到 `main`、每个 pull request、每周一 00:00 UTC，以及在 Actions 页面手动触发时运行。它包含两个任务：

| 任务 | 作用 |
| --- | --- |
| `build` | 用 `nix fmt -- --check` 检查格式，用 `nix flake check` 验证条目，生成 `friends.html`，并把它上传为名为 `friends-html` 的 artifact，可以在运行页面下载。 |
| `health` | 对每位朋友的网站运行 `nix run .#check`。 |

在线检查是一个独立的任务，所以某位朋友的网站宕机时，不会掩盖列表本身是否有效。它也会按每周计划运行，因为即使没有人改动这个仓库，网站也可能下线。如果 pull request 上的 `health` 任务失败，通常是某位已有朋友的网站宕机了，而不是新条目有问题，请查看哪一行显示了 ❌。
