# Somnus的博客

基于 [Hugo](https://gohugo.io/) 与 [PaperMod](https://github.com/adityatelange/hugo-PaperMod) 主题构建的个人博客，托管于 Cloudflare Pages（`https://blog.saulchen.com`），图片托管于 `https://img.saulchen.com`。

## 本地开发

需要 Hugo Extended `0.158.0+`：

```bash
git clone --recursive https://github.com/somnus0917/blog.git
cd blog
hugo server -D
```

## 生产构建

```bash
hugo --gc --minify
```
