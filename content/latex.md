---
title: "LaTeX 数学公式速查表"
date: 2026-06-30T16:00:00Z
lastmod: 2026-07-23T01:50:37Z
draft: false
url: "/latex/"
hidemeta: true
description: "Markdown/MathJax/KaTeX 常用数学公式、符号、结构与排版写法速查。"
tags:
  - "速查表"
  - "LaTeX"
  - "markdown"
  - "MathJax"
  - "数学公式"
---

**在线预览**输入文字/LaTeX，右侧即时渲染当 $a \ne 0$ 时： $$ x=\frac{-b\pm\sqrt{b^2-4ac}}{2a} $$

这是一份偏博客写作场景的 Markdown LaTeX 数学公式速查表，适用于 MathJax/KaTeX/Typora/Obsidian/Jupyter/知乎/CSDN 等常见环境。内容合并了我常用写法、易踩坑规则，以及 [科学空间的 MathJax/LaTeX 参考页](https://spaces.ac.cn/latex.html) 中的常见命令分类。

## 一、公式环境

<table><thead><tr><th style="text-align:left">场景</th><th style="text-align:left">写法</th><th style="text-align:left">说明</th></tr></thead><tbody><tr><td style="text-align:left">行内公式</td><td style="text-align:left"><code>`$x^2+y^2=z^2$`</code></td><td style="text-align:left">放在正文中，尺寸较紧凑：$x^2+y^2=z^2$</td></tr><tr><td style="text-align:left">行内公式</td><td style="text-align:left"><code>`\(x^2+y^2=z^2\)`</code></td><td style="text-align:left">MathJax 推荐写法之一，显示效果同上</td></tr><tr><td style="text-align:left">独立公式</td><td style="text-align:left"><code>`$$...$$`</code></td><td style="text-align:left">单独占一行，适合较长公式</td></tr><tr><td style="text-align:left">独立公式</td><td style="text-align:left"><code>`\[...\]`</code></td><td style="text-align:left">MathJax 推荐写法之一</td></tr><tr><td style="text-align:left">多行公式</td><td style="text-align:left"><code>aligned</code></td><td style="text-align:left">用 <code>\\</code> 换行，用 <code>&amp;</code> 对齐</td></tr><tr><td style="text-align:left">复杂块公式</td><td style="text-align:left"><code>{% math() %}…{% end %}</code></td><td style="text-align:left">本站专用：绕开 Markdown，直接交给 MathJax</td></tr></tbody></table>

```
当 $a \ne 0$ 时，方程 $ax^2+bx+c=0$ 的解为

$$
x = \frac{-b \pm \sqrt{b^2-4ac}}{2a}.
$$
```

渲染效果：

当 $a \ne 0$ 时，方程 $ax^2+bx+c=0$ 的解为

$$ x = \frac{-b \pm \sqrt{b^2-4ac}}{2a}. $$

本站写长公式时，推荐用 `math` shortcode 包住原生 MathJax/TeX 内容，避免 Markdown 先把 `_`、`*`、`\{`、`\\` 等符号解析掉：

```
\begin{aligned}
\pi^*(y|x) &= \frac{1}{Z(x)} \pi_{\text{ref}}(y|x) \\
\mathbb{D}_{KL}(P\|Q) &= \mathbb{E}_{x\sim P}\left[\log\frac{P(x)}{Q(x)}\right]
\end{aligned}
```

## 二、上下标与正下方

<table><thead><tr><th style="text-align:left">需求</th><th style="text-align:left">写法</th><th style="text-align:left">效果</th></tr></thead><tbody><tr><td style="text-align:left">上标</td><td style="text-align:left"><code>$x^2$</code></td><td style="text-align:left">$x^2$</td></tr><tr><td style="text-align:left">下标</td><td style="text-align:left"><code>$x_i$</code></td><td style="text-align:left">$x_i$</td></tr><tr><td style="text-align:left">多字符上标</td><td style="text-align:left"><code>$x^{n+1}$</code></td><td style="text-align:left">$x^{n+1}$</td></tr><tr><td style="text-align:left">多字符下标</td><td style="text-align:left"><code>$a_{ij}$</code></td><td style="text-align:left">$a_{ij}$</td></tr><tr><td style="text-align:left">上下标同时出现</td><td style="text-align:left"><code>$x_i^2$</code></td><td style="text-align:left">$x_i^2$</td></tr><tr><td style="text-align:left">撇号</td><td style="text-align:left"><code>$f^\prime(x), f^{\prime\prime}(x)$</code></td><td style="text-align:left">$f^\prime(x), f^{\prime\prime}(x)$</td></tr><tr><td style="text-align:left">行内强制下标在正下方</td><td style="text-align:left"><code>$\max\limits_{\theta} f(\theta)$</code></td><td style="text-align:left">$\max\limits_{\theta} f(\theta)$</td></tr><tr><td style="text-align:left">整体正下方标注</td><td style="text-align:left"><code>$\underset{\theta}{\arg\max}\, P(x\mid\theta)$</code></td><td style="text-align:left">$\underset{\theta}{\arg\max}\, P(x\mid\theta)$</td></tr><tr><td style="text-align:left">整体正上方标注</td><td style="text-align:left"><code>$\overset{*}{x}$</code></td><td style="text-align:left">$\overset{*}{x}$</td></tr></tbody></table>

要点：

- 行内公式里，`\sum`、`\max`、`\lim` 的上下标通常会挤在右侧；需要正下方时加 `\limits`。
- 独立公式里，很多大算子默认会把上下标放到正上方/正下方。
- `\arg\max\limits_{\theta}` 的 `\theta` 更靠近 `max`；`\underset{\theta}{\arg\max}` 会在整个 `argmax` 下方居中。

## 三、希腊字母

### 小写

<table><thead><tr><th style="text-align:left">英文</th><th style="text-align:left">读音</th><th style="text-align:left">写法</th><th style="text-align:left">效果</th><th style="text-align:left">英文</th><th style="text-align:left">读音</th><th style="text-align:left">写法</th><th style="text-align:left">效果</th></tr></thead><tbody><tr><td style="text-align:left">alpha</td><td style="text-align:left">阿尔法</td><td style="text-align:left"><code>$\alpha$</code></td><td style="text-align:left">$\alpha$</td><td style="text-align:left">beta</td><td style="text-align:left">贝塔</td><td style="text-align:left"><code>$\beta$</code></td><td style="text-align:left">$\beta$</td></tr><tr><td style="text-align:left">gamma</td><td style="text-align:left">伽马</td><td style="text-align:left"><code>$\gamma$</code></td><td style="text-align:left">$\gamma$</td><td style="text-align:left">delta</td><td style="text-align:left">德尔塔</td><td style="text-align:left"><code>$\delta$</code></td><td style="text-align:left">$\delta$</td></tr><tr><td style="text-align:left">epsilon</td><td style="text-align:left">艾普西隆</td><td style="text-align:left"><code>$\epsilon$</code></td><td style="text-align:left">$\epsilon$</td><td style="text-align:left">zeta</td><td style="text-align:left">泽塔</td><td style="text-align:left"><code>$\zeta$</code></td><td style="text-align:left">$\zeta$</td></tr><tr><td style="text-align:left">eta</td><td style="text-align:left">伊塔</td><td style="text-align:left"><code>$\eta$</code></td><td style="text-align:left">$\eta$</td><td style="text-align:left">theta</td><td style="text-align:left">西塔</td><td style="text-align:left"><code>$\theta$</code></td><td style="text-align:left">$\theta$</td></tr><tr><td style="text-align:left">iota</td><td style="text-align:left">约塔</td><td style="text-align:left"><code>$\iota$</code></td><td style="text-align:left">$\iota$</td><td style="text-align:left">kappa</td><td style="text-align:left">卡帕</td><td style="text-align:left"><code>$\kappa$</code></td><td style="text-align:left">$\kappa$</td></tr><tr><td style="text-align:left">lambda</td><td style="text-align:left">兰布达</td><td style="text-align:left"><code>$\lambda$</code></td><td style="text-align:left">$\lambda$</td><td style="text-align:left">mu</td><td style="text-align:left">缪</td><td style="text-align:left"><code>$\mu$</code></td><td style="text-align:left">$\mu$</td></tr><tr><td style="text-align:left">nu</td><td style="text-align:left">纽</td><td style="text-align:left"><code>$\nu$</code></td><td style="text-align:left">$\nu$</td><td style="text-align:left">xi</td><td style="text-align:left">克西</td><td style="text-align:left"><code>$\xi$</code></td><td style="text-align:left">$\xi$</td></tr><tr><td style="text-align:left">omicron</td><td style="text-align:left">奥密克戎</td><td style="text-align:left"><code>$o$</code></td><td style="text-align:left">$o$</td><td style="text-align:left">pi</td><td style="text-align:left">派</td><td style="text-align:left"><code>$\pi$</code></td><td style="text-align:left">$\pi$</td></tr><tr><td style="text-align:left">rho</td><td style="text-align:left">柔</td><td style="text-align:left"><code>$\rho$</code></td><td style="text-align:left">$\rho$</td><td style="text-align:left">sigma</td><td style="text-align:left">西格玛</td><td style="text-align:left"><code>$\sigma$</code></td><td style="text-align:left">$\sigma$</td></tr><tr><td style="text-align:left">tau</td><td style="text-align:left">陶</td><td style="text-align:left"><code>$\tau$</code></td><td style="text-align:left">$\tau$</td><td style="text-align:left">upsilon</td><td style="text-align:left">宇普西隆</td><td style="text-align:left"><code>$\upsilon$</code></td><td style="text-align:left">$\upsilon$</td></tr><tr><td style="text-align:left">phi</td><td style="text-align:left">斐</td><td style="text-align:left"><code>$\phi$</code></td><td style="text-align:left">$\phi$</td><td style="text-align:left">chi</td><td style="text-align:left">希</td><td style="text-align:left"><code>$\chi$</code></td><td style="text-align:left">$\chi$</td></tr><tr><td style="text-align:left">psi</td><td style="text-align:left">普西</td><td style="text-align:left"><code>$\psi$</code></td><td style="text-align:left">$\psi$</td><td style="text-align:left">omega</td><td style="text-align:left">欧米伽</td><td style="text-align:left"><code>$\omega$</code></td><td style="text-align:left">$\omega$</td></tr></tbody></table>

常见变体：

<table><thead><tr><th style="text-align:left">名称</th><th style="text-align:left">读音</th><th style="text-align:left">写法</th><th style="text-align:left">效果</th><th style="text-align:left">名称</th><th style="text-align:left">读音</th><th style="text-align:left">写法</th><th style="text-align:left">效果</th></tr></thead><tbody><tr><td style="text-align:left">varepsilon</td><td style="text-align:left">艾普西隆变体</td><td style="text-align:left"><code>$\varepsilon$</code></td><td style="text-align:left">$\varepsilon$</td><td style="text-align:left">vartheta</td><td style="text-align:left">西塔变体</td><td style="text-align:left"><code>$\vartheta$</code></td><td style="text-align:left">$\vartheta$</td></tr><tr><td style="text-align:left">varpi</td><td style="text-align:left">派变体</td><td style="text-align:left"><code>$\varpi$</code></td><td style="text-align:left">$\varpi$</td><td style="text-align:left">varrho</td><td style="text-align:left">柔变体</td><td style="text-align:left"><code>$\varrho$</code></td><td style="text-align:left">$\varrho$</td></tr><tr><td style="text-align:left">varsigma</td><td style="text-align:left">西格玛词尾形</td><td style="text-align:left"><code>$\varsigma$</code></td><td style="text-align:left">$\varsigma$</td><td style="text-align:left">varphi</td><td style="text-align:left">斐变体</td><td style="text-align:left"><code>$\varphi$</code></td><td style="text-align:left">$\varphi$</td></tr><tr><td style="text-align:left">digamma</td><td style="text-align:left">双伽马</td><td style="text-align:left"><code>$\digamma$</code></td><td style="text-align:left">$\digamma$</td><td style="text-align:left"></td><td style="text-align:left"></td><td style="text-align:left"></td><td style="text-align:left"></td></tr></tbody></table>

### 大写

大写字母读音同对应小写；常用大写命令如下。

<table><thead><tr><th style="text-align:left">名称</th><th style="text-align:left">读音</th><th style="text-align:left">写法</th><th style="text-align:left">效果</th><th style="text-align:left">名称</th><th style="text-align:left">读音</th><th style="text-align:left">写法</th><th style="text-align:left">效果</th></tr></thead><tbody><tr><td style="text-align:left">Gamma</td><td style="text-align:left">伽马</td><td style="text-align:left"><code>$\Gamma$</code></td><td style="text-align:left">$\Gamma$</td><td style="text-align:left">Delta</td><td style="text-align:left">德尔塔</td><td style="text-align:left"><code>$\Delta$</code></td><td style="text-align:left">$\Delta$</td></tr><tr><td style="text-align:left">Theta</td><td style="text-align:left">西塔</td><td style="text-align:left"><code>$\Theta$</code></td><td style="text-align:left">$\Theta$</td><td style="text-align:left">Lambda</td><td style="text-align:left">兰布达</td><td style="text-align:left"><code>$\Lambda$</code></td><td style="text-align:left">$\Lambda$</td></tr><tr><td style="text-align:left">Xi</td><td style="text-align:left">克西</td><td style="text-align:left"><code>$\Xi$</code></td><td style="text-align:left">$\Xi$</td><td style="text-align:left">Pi</td><td style="text-align:left">派</td><td style="text-align:left"><code>$\Pi$</code></td><td style="text-align:left">$\Pi$</td></tr><tr><td style="text-align:left">Sigma</td><td style="text-align:left">西格玛</td><td style="text-align:left"><code>$\Sigma$</code></td><td style="text-align:left">$\Sigma$</td><td style="text-align:left">Upsilon</td><td style="text-align:left">宇普西隆</td><td style="text-align:left"><code>$\Upsilon$</code></td><td style="text-align:left">$\Upsilon$</td></tr><tr><td style="text-align:left">Phi</td><td style="text-align:left">斐</td><td style="text-align:left"><code>$\Phi$</code></td><td style="text-align:left">$\Phi$</td><td style="text-align:left">Psi</td><td style="text-align:left">普西</td><td style="text-align:left"><code>$\Psi$</code></td><td style="text-align:left">$\Psi$</td></tr><tr><td style="text-align:left">Omega</td><td style="text-align:left">欧米伽</td><td style="text-align:left"><code>$\Omega$</code></td><td style="text-align:left">$\Omega$</td><td style="text-align:left">nabla</td><td style="text-align:left">纳布拉</td><td style="text-align:left"><code>$\nabla$</code></td><td style="text-align:left">$\nabla$</td></tr></tbody></table>

## 四、关系运算符

<table><thead><tr><th style="text-align:left">描述</th><th style="text-align:left">写法</th><th style="text-align:left">效果</th><th style="text-align:left">描述</th><th style="text-align:left">写法</th><th style="text-align:left">效果</th></tr></thead><tbody><tr><td style="text-align:left">等于</td><td style="text-align:left"><code>$=$</code></td><td style="text-align:left">$=$</td><td style="text-align:left">不等于</td><td style="text-align:left"><code>$\ne$</code> 或 <code>$\neq$</code></td><td style="text-align:left">$\ne$</td></tr><tr><td style="text-align:left">小于</td><td style="text-align:left"><code>$&lt;$</code> 或 <code>$\lt$</code></td><td style="text-align:left">$\lt$</td><td style="text-align:left">大于</td><td style="text-align:left"><code>$&gt;$</code> 或 <code>$\gt$</code></td><td style="text-align:left">$\gt$</td></tr><tr><td style="text-align:left">小于等于</td><td style="text-align:left"><code>$\le$</code> 或 <code>$\leq$</code></td><td style="text-align:left">$\leq$</td><td style="text-align:left">大于等于</td><td style="text-align:left"><code>$\ge$</code> 或 <code>$\geq$</code></td><td style="text-align:left">$\geq$</td></tr><tr><td style="text-align:left">更美观的小于等于</td><td style="text-align:left"><code>$\leqslant$</code></td><td style="text-align:left">$\leqslant$</td><td style="text-align:left">更美观的大于等于</td><td style="text-align:left"><code>$\geqslant$</code></td><td style="text-align:left">$\geqslant$</td></tr><tr><td style="text-align:left">约等于</td><td style="text-align:left"><code>$\approx$</code></td><td style="text-align:left">$\approx$</td><td style="text-align:left">渐近相等</td><td style="text-align:left"><code>$\simeq$</code></td><td style="text-align:left">$\simeq$</td></tr><tr><td style="text-align:left">同构/全等</td><td style="text-align:left"><code>$\cong$</code></td><td style="text-align:left">$\cong$</td><td style="text-align:left">恒等/等价</td><td style="text-align:left"><code>$\equiv$</code></td><td style="text-align:left">$\equiv$</td></tr><tr><td style="text-align:left">相似/同阶</td><td style="text-align:left"><code>$\sim$</code></td><td style="text-align:left">$\sim$</td><td style="text-align:left">正比于</td><td style="text-align:left"><code>$\propto$</code></td><td style="text-align:left">$\propto$</td></tr><tr><td style="text-align:left">远小于</td><td style="text-align:left"><code>$\ll$</code></td><td style="text-align:left">$\ll$</td><td style="text-align:left">远大于</td><td style="text-align:left"><code>$\gg$</code></td><td style="text-align:left">$\gg$</td></tr><tr><td style="text-align:left">垂直</td><td style="text-align:left"><code>$\perp$</code></td><td style="text-align:left">$\perp$</td><td style="text-align:left">平行</td><td style="text-align:left"><code>$\parallel$</code></td><td style="text-align:left">$\parallel$</td></tr><tr><td style="text-align:left">整除</td><td style="text-align:left"><code>$\mid$</code></td><td style="text-align:left">$\mid$</td><td style="text-align:left">不整除</td><td style="text-align:left"><code>$\nmid$</code></td><td style="text-align:left">$\nmid$</td></tr></tbody></table>

否定写法常用 `\not`：

<table><thead><tr><th style="text-align:left">写法</th><th style="text-align:left">效果</th></tr></thead><tbody><tr><td style="text-align:left"><code>$\not\equiv$</code></td><td style="text-align:left">$\not\equiv$</td></tr><tr><td style="text-align:left"><code>$\not\sim$</code></td><td style="text-align:left">$\not\sim$</td></tr><tr><td style="text-align:left"><code>$\not\subseteq$</code></td><td style="text-align:left">$\not\subseteq$</td></tr></tbody></table>

## 五、集合与逻辑

<table><thead><tr><th style="text-align:left">描述</th><th style="text-align:left">写法</th><th style="text-align:left">效果</th><th style="text-align:left">描述</th><th style="text-align:left">写法</th><th style="text-align:left">效果</th></tr></thead><tbody><tr><td style="text-align:left">属于</td><td style="text-align:left"><code>$\in$</code></td><td style="text-align:left">$\in$</td><td style="text-align:left">不属于</td><td style="text-align:left"><code>$\notin$</code></td><td style="text-align:left">$\notin$</td></tr><tr><td style="text-align:left">包含元素</td><td style="text-align:left"><code>$\ni$</code></td><td style="text-align:left">$\ni$</td><td style="text-align:left">空集</td><td style="text-align:left"><code>$\emptyset$</code></td><td style="text-align:left">$\emptyset$</td></tr><tr><td style="text-align:left">子集</td><td style="text-align:left"><code>$\subset$</code></td><td style="text-align:left">$\subset$</td><td style="text-align:left">真超集</td><td style="text-align:left"><code>$\supset$</code></td><td style="text-align:left">$\supset$</td></tr><tr><td style="text-align:left">子集或等于</td><td style="text-align:left"><code>$\subseteq$</code></td><td style="text-align:left">$\subseteq$</td><td style="text-align:left">超集或等于</td><td style="text-align:left"><code>$\supseteq$</code></td><td style="text-align:left">$\supseteq$</td></tr><tr><td style="text-align:left">并集</td><td style="text-align:left"><code>$\cup$</code></td><td style="text-align:left">$\cup$</td><td style="text-align:left">交集</td><td style="text-align:left"><code>$\cap$</code></td><td style="text-align:left">$\cap$</td></tr><tr><td style="text-align:left">大并</td><td style="text-align:left"><code>$\bigcup_i A_i$</code></td><td style="text-align:left">$\bigcup_i A_i$</td><td style="text-align:left">大交</td><td style="text-align:left"><code>$\bigcap_i A_i$</code></td><td style="text-align:left">$\bigcap_i A_i$</td></tr><tr><td style="text-align:left">差集</td><td style="text-align:left"><code>$A\setminus B$</code></td><td style="text-align:left">$A\setminus B$</td><td style="text-align:left">笛卡尔积</td><td style="text-align:left"><code>$A\times B$</code></td><td style="text-align:left">$A\times B$</td></tr><tr><td style="text-align:left">任意</td><td style="text-align:left"><code>$\forall$</code></td><td style="text-align:left">$\forall$</td><td style="text-align:left">存在</td><td style="text-align:left"><code>$\exists$</code></td><td style="text-align:left">$\exists$</td></tr><tr><td style="text-align:left">不存在</td><td style="text-align:left"><code>$\nexists$</code></td><td style="text-align:left">$\nexists$</td><td style="text-align:left">因此</td><td style="text-align:left"><code>$\therefore$</code></td><td style="text-align:left">$\therefore$</td></tr><tr><td style="text-align:left">因为</td><td style="text-align:left"><code>$\because$</code></td><td style="text-align:left">$\because$</td><td style="text-align:left">蕴含</td><td style="text-align:left"><code>$\Rightarrow$</code></td><td style="text-align:left">$\Rightarrow$</td></tr><tr><td style="text-align:left">当且仅当</td><td style="text-align:left"><code>$\Leftrightarrow$</code></td><td style="text-align:left">$\Leftrightarrow$</td><td style="text-align:left">逻辑非</td><td style="text-align:left"><code>$\neg$</code></td><td style="text-align:left">$\neg$</td></tr><tr><td style="text-align:left">逻辑与</td><td style="text-align:left"><code>$\land$</code></td><td style="text-align:left">$\land$</td><td style="text-align:left">逻辑或</td><td style="text-align:left"><code>$\lor$</code></td><td style="text-align:left">$\lor$</td></tr></tbody></table>

常用数集：

<table><thead><tr><th style="text-align:left">描述</th><th style="text-align:left">写法</th><th style="text-align:left">效果</th></tr></thead><tbody><tr><td style="text-align:left">自然数</td><td style="text-align:left"><code>$\mathbb{N}$</code></td><td style="text-align:left">$\mathbb{N}$</td></tr><tr><td style="text-align:left">整数</td><td style="text-align:left"><code>$\mathbb{Z}$</code></td><td style="text-align:left">$\mathbb{Z}$</td></tr><tr><td style="text-align:left">有理数</td><td style="text-align:left"><code>$\mathbb{Q}$</code></td><td style="text-align:left">$\mathbb{Q}$</td></tr><tr><td style="text-align:left">实数</td><td style="text-align:left"><code>$\mathbb{R}$</code></td><td style="text-align:left">$\mathbb{R}$</td></tr><tr><td style="text-align:left">复数</td><td style="text-align:left"><code>$\mathbb{C}$</code></td><td style="text-align:left">$\mathbb{C}$</td></tr></tbody></table>

## 六、二元运算符

<table><thead><tr><th style="text-align:left">描述</th><th style="text-align:left">写法</th><th style="text-align:left">效果</th><th style="text-align:left">描述</th><th style="text-align:left">写法</th><th style="text-align:left">效果</th></tr></thead><tbody><tr><td style="text-align:left">加减</td><td style="text-align:left"><code>$\pm$</code></td><td style="text-align:left">$\pm$</td><td style="text-align:left">减加</td><td style="text-align:left"><code>$\mp$</code></td><td style="text-align:left">$\mp$</td></tr><tr><td style="text-align:left">乘号</td><td style="text-align:left"><code>$\times$</code></td><td style="text-align:left">$\times$</td><td style="text-align:left">点乘</td><td style="text-align:left"><code>$\cdot$</code></td><td style="text-align:left">$\cdot$</td></tr><tr><td style="text-align:left">星号</td><td style="text-align:left"><code>$\ast$</code></td><td style="text-align:left">$\ast$</td><td style="text-align:left">卷积</td><td style="text-align:left"><code>$\star$</code></td><td style="text-align:left">$\star$</td></tr><tr><td style="text-align:left">除号</td><td style="text-align:left"><code>$\div$</code></td><td style="text-align:left">$\div$</td><td style="text-align:left">分式斜线</td><td style="text-align:left"><code>$a/b$</code></td><td style="text-align:left">$a/b$</td></tr><tr><td style="text-align:left">圆加</td><td style="text-align:left"><code>$\oplus$</code></td><td style="text-align:left">$\oplus$</td><td style="text-align:left">圆乘</td><td style="text-align:left"><code>$\otimes$</code></td><td style="text-align:left">$\otimes$</td></tr><tr><td style="text-align:left">圆点</td><td style="text-align:left"><code>$\odot$</code></td><td style="text-align:left">$\odot$</td><td style="text-align:left">菱形</td><td style="text-align:left"><code>$\diamond$</code></td><td style="text-align:left">$\diamond$</td></tr><tr><td style="text-align:left">楔积</td><td style="text-align:left"><code>$\wedge$</code></td><td style="text-align:left">$\wedge$</td><td style="text-align:left">逻辑或/vee</td><td style="text-align:left"><code>$\vee$</code></td><td style="text-align:left">$\vee$</td></tr><tr><td style="text-align:left">交</td><td style="text-align:left"><code>$\cap$</code></td><td style="text-align:left">$\cap$</td><td style="text-align:left">并</td><td style="text-align:left"><code>$\cup$</code></td><td style="text-align:left">$\cup$</td></tr></tbody></table>

## 七、分式、根号与常用结构

<table><thead><tr><th style="text-align:left">描述</th><th style="text-align:left">写法</th><th style="text-align:left">效果</th></tr></thead><tbody><tr><td style="text-align:left">分式</td><td style="text-align:left"><code>$\frac{a+b}{c+d}$</code></td><td style="text-align:left">$\frac{a+b}{c+d}$</td></tr><tr><td style="text-align:left">行内较小分式</td><td style="text-align:left"><code>$\tfrac{a}{b}$</code></td><td style="text-align:left">$\tfrac{a}{b}$</td></tr><tr><td style="text-align:left">展示较大分式</td><td style="text-align:left"><code>$\dfrac{a}{b}$</code></td><td style="text-align:left">$\dfrac{a}{b}$</td></tr><tr><td style="text-align:left">平方根</td><td style="text-align:left"><code>$\sqrt{x}$</code></td><td style="text-align:left">$\sqrt{x}$</td></tr><tr><td style="text-align:left">n 次根</td><td style="text-align:left"><code>$\sqrt[n]{x}$</code></td><td style="text-align:left">$\sqrt[n]{x}$</td></tr><tr><td style="text-align:left">上划线</td><td style="text-align:left"><code>$\overline{AB}$</code></td><td style="text-align:left">$\overline{AB}$</td></tr><tr><td style="text-align:left">下划线</td><td style="text-align:left"><code>$\underline{AB}$</code></td><td style="text-align:left">$\underline{AB}$</td></tr><tr><td style="text-align:left">上花括号</td><td style="text-align:left"><code>$\overbrace{a+\cdots+a}^{n}$</code></td><td style="text-align:left">$\overbrace{a+\cdots+a}^{n}$</td></tr><tr><td style="text-align:left">下花括号</td><td style="text-align:left"><code>$\underbrace{x+\cdots+x}_{n}$</code></td><td style="text-align:left">$\underbrace{x+\cdots+x}_{n}$</td></tr><tr><td style="text-align:left">上箭头</td><td style="text-align:left"><code>$\overrightarrow{AB}$</code></td><td style="text-align:left">$\overrightarrow{AB}$</td></tr><tr><td style="text-align:left">左箭头</td><td style="text-align:left"><code>$\overleftarrow{AB}$</code></td><td style="text-align:left">$\overleftarrow{AB}$</td></tr><tr><td style="text-align:left">帽子</td><td style="text-align:left"><code>$\widehat{ABC}$</code></td><td style="text-align:left">$\widehat{ABC}$</td></tr><tr><td style="text-align:left">波浪帽</td><td style="text-align:left"><code>$\widetilde{ABC}$</code></td><td style="text-align:left">$\widetilde{ABC}$</td></tr></tbody></table>

## 八、括号与分隔符

<table><thead><tr><th style="text-align:left">描述</th><th style="text-align:left">写法</th><th style="text-align:left">效果</th></tr></thead><tbody><tr><td style="text-align:left">小括号</td><td style="text-align:left"><code>$(x)$</code></td><td style="text-align:left">$(x)$</td></tr><tr><td style="text-align:left">中括号</td><td style="text-align:left"><code>$[x]$</code></td><td style="text-align:left">$[x]$</td></tr><tr><td style="text-align:left">花括号</td><td style="text-align:left"><code>$\{x\}$</code></td><td style="text-align:left">${x}$</td></tr><tr><td style="text-align:left">绝对值</td><td style="text-align:left"><code>$\lvert x\rvert$</code></td><td style="text-align:left">$\lvert x\rvert$</td></tr><tr><td style="text-align:left">范数</td><td style="text-align:left"><code>$|x|$</code> 或 <code>$\lVert x\rVert$</code></td><td style="text-align:left">$\lVert x\rVert$</td></tr><tr><td style="text-align:left">角括号</td><td style="text-align:left"><code>$\langle x,y\rangle$</code></td><td style="text-align:left">$\langle x,y\rangle$</td></tr><tr><td style="text-align:left">向上取整</td><td style="text-align:left"><code>$\lceil x\rceil$</code></td><td style="text-align:left">$\lceil x\rceil$</td></tr><tr><td style="text-align:left">向下取整</td><td style="text-align:left"><code>$\lfloor x\rfloor$</code></td><td style="text-align:left">$\lfloor x\rfloor$</td></tr><tr><td style="text-align:left">自适应大小</td><td style="text-align:left"><code>$\left[ \frac{a}{b} \right]$</code></td><td style="text-align:left">$\left[ \frac{a}{b} \right]$</td></tr><tr><td style="text-align:left">只有左分隔符</td><td style="text-align:left"><code>$\left. \frac{dy}{dx} \right\rvert_{x=0}$</code></td><td style="text-align:left">$\left. \frac{dy}{dx} \right\rvert_{x=0}$</td></tr><tr><td style="text-align:left">手动放大</td><td style="text-align:left"><code>$\Bigl( \bigl( x \bigr) \Bigr)$</code></td><td style="text-align:left">$\Bigl( \bigl( x \bigr) \Bigr)$</td></tr></tbody></table>

成对括号常用模板：

```
\left( ... \right)
\left[ ... \right]
\left\{ ... \right\}
\left| ... \right|
\left\langle ... \right\rangle
```

## 九、箭头

<table><thead><tr><th style="text-align:left">描述</th><th style="text-align:left">写法</th><th style="text-align:left">效果</th><th style="text-align:left">描述</th><th style="text-align:left">写法</th><th style="text-align:left">效果</th></tr></thead><tbody><tr><td style="text-align:left">左箭头</td><td style="text-align:left"><code>$\leftarrow$</code></td><td style="text-align:left">$\leftarrow$</td><td style="text-align:left">右箭头</td><td style="text-align:left"><code>$\rightarrow$</code></td><td style="text-align:left">$\rightarrow$</td></tr><tr><td style="text-align:left">赋值箭头</td><td style="text-align:left"><code>$\gets$</code></td><td style="text-align:left">$\gets$</td><td style="text-align:left">映射到</td><td style="text-align:left"><code>$\mapsto$</code></td><td style="text-align:left">$\mapsto$</td></tr><tr><td style="text-align:left">长左箭头</td><td style="text-align:left"><code>$\longleftarrow$</code></td><td style="text-align:left">$\longleftarrow$</td><td style="text-align:left">长右箭头</td><td style="text-align:left"><code>$\longrightarrow$</code></td><td style="text-align:left">$\longrightarrow$</td></tr><tr><td style="text-align:left">双线左箭头</td><td style="text-align:left"><code>$\Leftarrow$</code></td><td style="text-align:left">$\Leftarrow$</td><td style="text-align:left">双线右箭头</td><td style="text-align:left"><code>$\Rightarrow$</code></td><td style="text-align:left">$\Rightarrow$</td></tr><tr><td style="text-align:left">左右箭头</td><td style="text-align:left"><code>$\leftrightarrow$</code></td><td style="text-align:left">$\leftrightarrow$</td><td style="text-align:left">当且仅当</td><td style="text-align:left"><code>$\Leftrightarrow$</code></td><td style="text-align:left">$\Leftrightarrow$</td></tr><tr><td style="text-align:left">长双线箭头</td><td style="text-align:left"><code>$\Longrightarrow$</code></td><td style="text-align:left">$\Longrightarrow$</td><td style="text-align:left">长当且仅当</td><td style="text-align:left"><code>$\Longleftrightarrow$</code></td><td style="text-align:left">$\Longleftrightarrow$</td></tr><tr><td style="text-align:left">上箭头</td><td style="text-align:left"><code>$\uparrow$</code></td><td style="text-align:left">$\uparrow$</td><td style="text-align:left">下箭头</td><td style="text-align:left"><code>$\downarrow$</code></td><td style="text-align:left">$\downarrow$</td></tr><tr><td style="text-align:left">上下箭头</td><td style="text-align:left"><code>$\updownarrow$</code></td><td style="text-align:left">$\updownarrow$</td><td style="text-align:left">向量箭头</td><td style="text-align:left"><code>$\vec{x}$</code></td><td style="text-align:left">$\vec{x}$</td></tr><tr><td style="text-align:left">上方带字</td><td style="text-align:left"><code>$\xrightarrow{n\to\infty}$</code></td><td style="text-align:left">$\xrightarrow{n\to\infty}$</td><td style="text-align:left">上下带字</td><td style="text-align:left"><code>$\xleftarrow[下方]{上方}$</code></td><td style="text-align:left">$\xleftarrow[下方]{上方}$</td></tr></tbody></table>

## 十、标准函数

数学函数应该用直立体命令，不要直接写成斜体字母。例如 `\sin x` 比 `sin x` 更规范。

<table><thead><tr><th style="text-align:left">类型</th><th style="text-align:left">命令</th></tr></thead><tbody><tr><td style="text-align:left">三角函数</td><td style="text-align:left"><code>\sin</code> <code>\cos</code> <code>\tan</code> <code>\cot</code> <code>\sec</code> <code>\csc</code></td></tr><tr><td style="text-align:left">反三角函数</td><td style="text-align:left"><code>\arcsin</code> <code>\arccos</code> <code>\arctan</code></td></tr><tr><td style="text-align:left">双曲函数</td><td style="text-align:left"><code>\sinh</code> <code>\cosh</code> <code>\tanh</code> <code>\coth</code></td></tr><tr><td style="text-align:left">对数/指数</td><td style="text-align:left"><code>\log</code> <code>\ln</code> <code>\lg</code> <code>\exp</code></td></tr><tr><td style="text-align:left">极值</td><td style="text-align:left"><code>\max</code> <code>\min</code> <code>\sup</code> <code>\inf</code></td></tr><tr><td style="text-align:left">极限</td><td style="text-align:left"><code>\lim</code> <code>\limsup</code> <code>\liminf</code></td></tr><tr><td style="text-align:left">代数/概率</td><td style="text-align:left"><code>\det</code> <code>\dim</code> <code>\ker</code> <code>\hom</code> <code>\gcd</code> <code>\Pr</code></td></tr><tr><td style="text-align:left">角度</td><td style="text-align:left"><code>\deg</code></td></tr></tbody></table>

常用示例：

<table><thead><tr><th style="text-align:left">需求</th><th style="text-align:left">写法</th><th style="text-align:left">效果</th></tr></thead><tbody><tr><td style="text-align:left">正弦函数</td><td style="text-align:left"><code>$\sin x$</code></td><td style="text-align:left">$\sin x$</td></tr><tr><td style="text-align:left">对数</td><td style="text-align:left"><code>$\log_2 n$</code></td><td style="text-align:left">$\log_2 n$</td></tr><tr><td style="text-align:left">极限</td><td style="text-align:left"><code>$\lim_{x\to 0}\frac{\sin x}{x}=1$</code></td><td style="text-align:left">$\lim_{x\to 0}\frac{\sin x}{x}=1$</td></tr><tr><td style="text-align:left">行内极限正下方</td><td style="text-align:left"><code>$\lim\limits_{x\to 0}\frac{\sin x}{x}=1$</code></td><td style="text-align:left">$\lim\limits_{x\to 0}\frac{\sin x}{x}=1$</td></tr><tr><td style="text-align:left">argmax 右下角</td><td style="text-align:left"><code>$\arg\max_{\theta} f(\theta)$</code></td><td style="text-align:left">$\arg\max_{\theta} f(\theta)$</td></tr><tr><td style="text-align:left">argmax 居中下方</td><td style="text-align:left"><code>$\underset{\theta}{\arg\max}\, f(\theta)$</code></td><td style="text-align:left">$\underset{\theta}{\arg\max}\, f(\theta)$</td></tr></tbody></table>

## 十一、求和、积分与微积分

<table><thead><tr><th style="text-align:left">描述</th><th style="text-align:left">写法</th><th style="text-align:left">效果</th></tr></thead><tbody><tr><td style="text-align:left">求和</td><td style="text-align:left"><code>$\sum_{i=1}^{n} i$</code></td><td style="text-align:left">$\sum_{i=1}^{n} i$</td></tr><tr><td style="text-align:left">求积</td><td style="text-align:left"><code>$\prod_{i=1}^{n} x_i$</code></td><td style="text-align:left">$\prod_{i=1}^{n} x_i$</td></tr><tr><td style="text-align:left">并和</td><td style="text-align:left"><code>$\coprod_i A_i$</code></td><td style="text-align:left">$\coprod_i A_i$</td></tr><tr><td style="text-align:left">一重积分</td><td style="text-align:left"><code>$\int_a^b f(x)\,dx$</code></td><td style="text-align:left">$\int_a^b f(x)\,dx$</td></tr><tr><td style="text-align:left">二重积分</td><td style="text-align:left"><code>$\iint_D f(x,y)\,dx\,dy$</code></td><td style="text-align:left">$\iint_D f(x,y)\,dx\,dy$</td></tr><tr><td style="text-align:left">三重积分</td><td style="text-align:left"><code>$\iiint_\Omega f\,dV$</code></td><td style="text-align:left">$\iiint_\Omega f\,dV$</td></tr><tr><td style="text-align:left">曲线/曲面积分</td><td style="text-align:left"><code>$\oint_C f(z)\,dz$</code></td><td style="text-align:left">$\oint_C f(z)\,dz$</td></tr><tr><td style="text-align:left">无穷</td><td style="text-align:left"><code>$\infty$</code></td><td style="text-align:left">$\infty$</td></tr><tr><td style="text-align:left">导数</td><td style="text-align:left"><code>$\frac{dy}{dx}$</code></td><td style="text-align:left">$\frac{dy}{dx}$</td></tr><tr><td style="text-align:left">偏导</td><td style="text-align:left"><code>$\frac{\partial f}{\partial x}$</code></td><td style="text-align:left">$\frac{\partial f}{\partial x}$</td></tr><tr><td style="text-align:left">二阶偏导</td><td style="text-align:left"><code>$\frac{\partial^2 f}{\partial x^2}$</code></td><td style="text-align:left">$\frac{\partial^2 f}{\partial x^2}$</td></tr><tr><td style="text-align:left">梯度</td><td style="text-align:left"><code>$\nabla_{\theta}J(\theta)$</code></td><td style="text-align:left">$\nabla_{\theta}J(\theta)$</td></tr><tr><td style="text-align:left">拉普拉斯算子</td><td style="text-align:left"><code>$\nabla^2 f$</code></td><td style="text-align:left">$\nabla^2 f$</td></tr><tr><td style="text-align:left">微分间距</td><td style="text-align:left"><code>$\int f(x)\,dx$</code></td><td style="text-align:left">$\int f(x)\,dx$</td></tr></tbody></table>

## 十二、向量、矩阵与线性代数

<table><thead><tr><th style="text-align:left">描述</th><th style="text-align:left">写法</th><th style="text-align:left">效果</th></tr></thead><tbody><tr><td style="text-align:left">向量</td><td style="text-align:left"><code>$\vec{x}$</code></td><td style="text-align:left">$\vec{x}$</td></tr><tr><td style="text-align:left">粗体向量</td><td style="text-align:left"><code>$\mathbf{x}$</code></td><td style="text-align:left">$\mathbf{x}$</td></tr><tr><td style="text-align:left">单位向量</td><td style="text-align:left"><code>$\hat{x}$</code></td><td style="text-align:left">$\hat{x}$</td></tr><tr><td style="text-align:left">转置</td><td style="text-align:left"><code>$A^\top$</code></td><td style="text-align:left">$A^\top$</td></tr><tr><td style="text-align:left">逆矩阵</td><td style="text-align:left"><code>$A^{-1}$</code></td><td style="text-align:left">$A^{-1}$</td></tr><tr><td style="text-align:left">行列式</td><td style="text-align:left"><code>$\det(A)$</code></td><td style="text-align:left">$\det(A)$</td></tr><tr><td style="text-align:left">范数</td><td style="text-align:left"><code>$\lVert x\rVert_2$</code></td><td style="text-align:left">$\lVert x\rVert_2$</td></tr><tr><td style="text-align:left">内积</td><td style="text-align:left"><code>$\langle x,y\rangle$</code></td><td style="text-align:left">$\langle x,y\rangle$</td></tr><tr><td style="text-align:left">点乘</td><td style="text-align:left"><code>$x\cdot y$</code></td><td style="text-align:left">$x\cdot y$</td></tr><tr><td style="text-align:left">叉乘</td><td style="text-align:left"><code>$x\times y$</code></td><td style="text-align:left">$x\times y$</td></tr><tr><td style="text-align:left">矩阵迹</td><td style="text-align:left"><code>$\operatorname{tr}(A)$</code></td><td style="text-align:left">$\operatorname{tr}(A)$</td></tr><tr><td style="text-align:left">秩</td><td style="text-align:left"><code>$\operatorname{rank}(A)$</code></td><td style="text-align:left">$\operatorname{rank}(A)$</td></tr></tbody></table>

矩阵模板：

```
$$
A =
\begin{bmatrix}
1 & 2 \\
3 & 4
\end{bmatrix}
$$
```

渲染效果：

$$ A = \begin{bmatrix} 1 & 2 \\ 3 & 4 \end{bmatrix} $$

常见矩阵环境：

<table><thead><tr><th style="text-align:left">环境</th><th style="text-align:left">分隔符</th><th style="text-align:left">示例</th></tr></thead><tbody><tr><td style="text-align:left"><code>matrix</code></td><td style="text-align:left">无括号</td><td style="text-align:left"><code>\begin{matrix} ... \end{matrix}</code></td></tr><tr><td style="text-align:left"><code>pmatrix</code></td><td style="text-align:left">小括号</td><td style="text-align:left"><code>\begin{pmatrix} ... \end{pmatrix}</code></td></tr><tr><td style="text-align:left"><code>bmatrix</code></td><td style="text-align:left">中括号</td><td style="text-align:left"><code>\begin{bmatrix} ... \end{bmatrix}</code></td></tr><tr><td style="text-align:left"><code>Bmatrix</code></td><td style="text-align:left">花括号</td><td style="text-align:left"><code>\begin{Bmatrix} ... \end{Bmatrix}</code></td></tr><tr><td style="text-align:left"><code>vmatrix</code></td><td style="text-align:left">单竖线</td><td style="text-align:left"><code>\begin{vmatrix} ... \end{vmatrix}</code></td></tr><tr><td style="text-align:left"><code>Vmatrix</code></td><td style="text-align:left">双竖线</td><td style="text-align:left"><code>\begin{Vmatrix} ... \end{Vmatrix}</code></td></tr></tbody></table>

## 十三、分段函数与方程组

分段函数：

```
$$
f(x)=
\begin{cases}
x^2, & x \ge 0, \\
-x, & x < 0.
\end{cases}
$$
```

$$ f(x)= \begin{cases} x^2, & x \ge 0, \\ -x, & x < 0. \end{cases} $$

方程组：

```
$$
\begin{cases}
x+y=1, \\
2x-y=3.
\end{cases}
$$
```

$$ \begin{cases} x+y=1, \\ 2x-y=3. \end{cases} $$

## 十四、多行公式与对齐

在公式中直接回车通常不会换行；使用 `aligned`，用 `\\` 换行，用 `&` 指定对齐点。

```
$$
\begin{aligned}
\theta &\leftarrow \theta - \eta \nabla_{\theta}J(\theta) \\
\Delta\theta &\propto F^{-1}g \\
\hat{\theta} &= \underset{\theta}{\arg\max}\,P(x\mid\theta)
\end{aligned}
$$
```

$$ \begin{aligned} \theta &\leftarrow \theta - \eta \nabla_{\theta}J(\theta) \\ \Delta\theta &\propto F^{-1}g \\ \hat{\theta} &= \underset{\theta}{\arg\max}\,P(x\mid\theta) \end{aligned} $$

多列对齐：

```
$$
\begin{array}{rcl}
a+b &=& c \\
x-y &=& z
\end{array}
$$
```

$$ \begin{array}{rcl} a+b &=& c \\ x-y &=& z \end{array} $$

## 十五、字体与字母样式

<table><thead><tr><th style="text-align:left">描述</th><th style="text-align:left">写法</th><th style="text-align:left">效果</th></tr></thead><tbody><tr><td style="text-align:left">罗马体</td><td style="text-align:left"><code>$\mathrm{d}x$</code></td><td style="text-align:left">$\mathrm{d}x$</td></tr><tr><td style="text-align:left">粗体</td><td style="text-align:left"><code>$\mathbf{x}$</code></td><td style="text-align:left">$\mathbf{x}$</td></tr><tr><td style="text-align:left">斜体</td><td style="text-align:left"><code>$\mathit{ABC}$</code></td><td style="text-align:left">$\mathit{ABC}$</td></tr><tr><td style="text-align:left">无衬线</td><td style="text-align:left"><code>$\mathsf{ABC}$</code></td><td style="text-align:left">$\mathsf{ABC}$</td></tr><tr><td style="text-align:left">打字机体</td><td style="text-align:left"><code>$\mathtt{ABC}$</code></td><td style="text-align:left">$\mathtt{ABC}$</td></tr><tr><td style="text-align:left">花体</td><td style="text-align:left"><code>$\mathcal{D}$</code></td><td style="text-align:left">$\mathcal{D}$</td></tr><tr><td style="text-align:left">黑板粗体</td><td style="text-align:left"><code>$\mathbb{R}$</code></td><td style="text-align:left">$\mathbb{R}$</td></tr><tr><td style="text-align:left">Fraktur</td><td style="text-align:left"><code>$\mathfrak{g}$</code></td><td style="text-align:left">$\mathfrak{g}$</td></tr><tr><td style="text-align:left">文本</td><td style="text-align:left"><code>$\text{if } x&gt;0$</code></td><td style="text-align:left">$\text{if } x&gt;0$</td></tr></tbody></table>

常用机器学习记号：

<table><thead><tr><th style="text-align:left">描述</th><th style="text-align:left">写法</th><th style="text-align:left">效果</th></tr></thead><tbody><tr><td style="text-align:left">数据集</td><td style="text-align:left"><code>$\mathcal{D}$</code></td><td style="text-align:left">$\mathcal{D}$</td></tr><tr><td style="text-align:left">损失函数</td><td style="text-align:left"><code>$\mathcal{L}(\theta)$</code></td><td style="text-align:left">$\mathcal{L}(\theta)$</td></tr><tr><td style="text-align:left">期望</td><td style="text-align:left"><code>$\mathbb{E}_{x\sim p(x)}[f(x)]$</code></td><td style="text-align:left">$\mathbb{E}_{x\sim p(x)}[f(x)]$</td></tr><tr><td style="text-align:left">概率</td><td style="text-align:left"><code>$\Pr(X=x)$</code></td><td style="text-align:left">$\Pr(X=x)$</td></tr><tr><td style="text-align:left">正态分布</td><td style="text-align:left"><code>$\mathcal{N}(\mu,\sigma^2)$</code></td><td style="text-align:left">$\mathcal{N}(\mu,\sigma^2)$</td></tr></tbody></table>

## 十六、重音、修饰与标记

<table><thead><tr><th style="text-align:left">描述</th><th style="text-align:left">写法</th><th style="text-align:left">效果</th><th style="text-align:left">描述</th><th style="text-align:left">写法</th><th style="text-align:left">效果</th></tr></thead><tbody><tr><td style="text-align:left">帽子</td><td style="text-align:left"><code>$\hat{x}$</code></td><td style="text-align:left">$\hat{x}$</td><td style="text-align:left">宽帽子</td><td style="text-align:left"><code>$\widehat{xyz}$</code></td><td style="text-align:left">$\widehat{xyz}$</td></tr><tr><td style="text-align:left">波浪</td><td style="text-align:left"><code>$\tilde{x}$</code></td><td style="text-align:left">$\tilde{x}$</td><td style="text-align:left">宽波浪</td><td style="text-align:left"><code>$\widetilde{xyz}$</code></td><td style="text-align:left">$\widetilde{xyz}$</td></tr><tr><td style="text-align:left">横线</td><td style="text-align:left"><code>$\bar{x}$</code></td><td style="text-align:left">$\bar{x}$</td><td style="text-align:left">上划线</td><td style="text-align:left"><code>$\overline{x+y}$</code></td><td style="text-align:left">$\overline{x+y}$</td></tr><tr><td style="text-align:left">点</td><td style="text-align:left"><code>$\dot{x}$</code></td><td style="text-align:left">$\dot{x}$</td><td style="text-align:left">双点</td><td style="text-align:left"><code>$\ddot{x}$</code></td><td style="text-align:left">$\ddot{x}$</td></tr><tr><td style="text-align:left">向量</td><td style="text-align:left"><code>$\vec{x}$</code></td><td style="text-align:left">$\vec{x}$</td><td style="text-align:left">反向向量</td><td style="text-align:left"><code>$\overleftarrow{AB}$</code></td><td style="text-align:left">$\overleftarrow{AB}$</td></tr><tr><td style="text-align:left">上标注</td><td style="text-align:left"><code>$\overset{!}{=}$</code></td><td style="text-align:left">$\overset{!}{=}$</td><td style="text-align:left">下标注</td><td style="text-align:left"><code>$\underset{x=0}{\lim}$</code></td><td style="text-align:left">$\underset{x=0}{\lim}$</td></tr></tbody></table>

## 十七、空格、换行与文本混排

LaTeX 会自动处理大部分数学间距；需要手动调整时用这些命令。

<table><thead><tr><th style="text-align:left">写法</th><th style="text-align:left">效果</th><th style="text-align:left">说明</th></tr></thead><tbody><tr><td style="text-align:left"><code>$a\,b$</code></td><td style="text-align:left">$a\,b$</td><td style="text-align:left">小空格，常用于 <code>\,dx</code></td></tr><tr><td style="text-align:left"><code>$a\:b$</code></td><td style="text-align:left">$a\:b$</td><td style="text-align:left">中小空格</td></tr><tr><td style="text-align:left"><code>$a\;b$</code></td><td style="text-align:left">$a\;b$</td><td style="text-align:left">中空格</td></tr><tr><td style="text-align:left"><code>$a\quad b$</code></td><td style="text-align:left">$a\quad b$</td><td style="text-align:left">一个 quad</td></tr><tr><td style="text-align:left"><code>$a\qquad b$</code></td><td style="text-align:left">$a\qquad b$</td><td style="text-align:left">两个 quad</td></tr><tr><td style="text-align:left"><code>$a\!b$</code></td><td style="text-align:left">$a\!b$</td><td style="text-align:left">负空格</td></tr><tr><td style="text-align:left"><code>$\text{若 } x&gt;0$</code></td><td style="text-align:left">$\text{若 } x&gt;0$</td><td style="text-align:left">公式中插入中文/文本</td></tr></tbody></table>

推荐写法：

```
\int_a^b f(x)\,dx
\mathbb{E}_{x\sim p(x)}\left[ f(x) \right]
f(x)=0,\quad x\ne 0
```

## 十八、颜色、取消线与盒子

这些命令在 MathJax 中常见，但不同平台支持程度不完全一致。

<table><thead><tr><th style="text-align:left">描述</th><th style="text-align:left">写法</th><th style="text-align:left">备注</th></tr></thead><tbody><tr><td style="text-align:left">颜色</td><td style="text-align:left"><code>$\color{red}{x+y}$</code></td><td style="text-align:left">MathJax 常见支持</td></tr><tr><td style="text-align:left">盒子</td><td style="text-align:left"><code>$\boxed{x=1}$</code></td><td style="text-align:left">核心命令，较稳</td></tr><tr><td style="text-align:left">背景色</td><td style="text-align:left"><code>$\bbox[yellow]{x+y}$</code></td><td style="text-align:left">平台相关</td></tr><tr><td style="text-align:left">删除线</td><td style="text-align:left"><code>$\cancel{x}$</code></td><td style="text-align:left">平台相关，可能需要扩展</td></tr></tbody></table>

较稳的渲染示例：

$$ \boxed{x=1} $$

如果某个平台不显示 `\cancel` 或 `\bbox`，通常是该平台没有加载对应扩展；写博客时尽量少依赖这些增强命令。

## 十九、常用模板

### 梯度下降

```
\theta \leftarrow \theta - \eta \nabla_{\theta}J(\theta)
```

$$ \theta \leftarrow \theta - \eta \nabla_{\theta}J(\theta) $$

### 最大似然估计

```
\hat{\theta}
= \underset{\theta}{\arg\max}\,P(x\mid\theta)
```

$$ \hat{\theta} = \underset{\theta}{\arg\max}\,P(x\mid\theta) $$

### 贝叶斯公式

```
P(A\mid B)=\frac{P(B\mid A)P(A)}{P(B)}
```

$$ P(A\mid B)=\frac{P(B\mid A)P(A)}{P(B)} $$

### softmax

```
\operatorname{softmax}(z_i)
= \frac{e^{z_i}}{\sum_{j=1}^{K} e^{z_j}}
```

$$ \operatorname{softmax}(z_i) = \frac{e^{z_i}}{\sum_{j=1}^{K} e^{z_j}} $$

### 交叉熵

```
\mathcal{L}
= -\sum_{i=1}^{n} y_i \log \hat{y}_i
```

$$ \mathcal{L} = -\sum_{i=1}^{n} y_i \log \hat{y}_i $$

### 高斯分布

```
\mathcal{N}(x;\mu,\sigma^2)
= \frac{1}{\sqrt{2\pi\sigma^2}}
  \exp\left(-\frac{(x-\mu)^2}{2\sigma^2}\right)
```

$$ \mathcal{N}(x;\mu,\sigma^2) = \frac{1}{\sqrt{2\pi\sigma^2}} \exp\left(-\frac{(x-\mu)^2}{2\sigma^2}\right) $$

### 矩阵乘法

```
C_{ij}=\sum_{k=1}^{n} A_{ik}B_{kj}
```

$$ C_{ij}=\sum_{k=1}^{n} A_{ik}B_{kj} $$

## 二十、避坑清单

<table><thead><tr><th style="text-align:left">问题</th><th style="text-align:left">推荐做法</th></tr></thead><tbody><tr><td style="text-align:left">行内公式太高</td><td style="text-align:left">换成独立公式，或使用 <code>\tfrac</code></td></tr><tr><td style="text-align:left">下标没有在正下方</td><td style="text-align:left">行内加 <code>\limits</code>，或用 <code>\underset</code></td></tr><tr><td style="text-align:left">多字符上下标只显示第一个字符</td><td style="text-align:left">用 <code>{}</code>，例如 <code>x_{n+1}</code></td></tr><tr><td style="text-align:left">公式中回车不换行</td><td style="text-align:left">使用 <code>aligned</code> 或 <code>array</code>，并用 <code>\\</code></td></tr><tr><td style="text-align:left">多行公式没有对齐</td><td style="text-align:left">在等号/箭头前加 <code>&amp;</code></td></tr><tr><td style="text-align:left">绝对值和范数太矮</td><td style="text-align:left">用 <code>\left\lvert...\right\rvert</code> 或 <code>\lVert...\rVert</code></td></tr><tr><td style="text-align:left">竖线符号语义不清</td><td style="text-align:left">条件概率推荐 <code>\mid</code>，范数推荐 <code>\lVert...\rVert</code></td></tr><tr><td style="text-align:left">函数名变成斜体</td><td style="text-align:left">用 <code>\sin</code>、<code>\log</code>、<code>\max</code>、<code>\operatorname{rank}</code></td></tr><tr><td style="text-align:left">中文或普通文字在公式中显示异常</td><td style="text-align:left">用 <code>\text{...}</code></td></tr><tr><td style="text-align:left">Markdown 表格里写公式被竖线拆开</td><td style="text-align:left">避免裸竖线，改用 <code>\mid</code>、<code>\lvert</code>、<code>\rvert</code></td></tr><tr><td style="text-align:left">平台不支持某命令</td><td style="text-align:left">优先使用 MathJax/KaTeX 常见核心命令，少用增强扩展</td></tr></tbody></table>

### 本站 Markdown + MathJax 特别注意

本站页面的公式流程是：Markdown 先被 Zola 渲染成 HTML，浏览器里 MathJax 再渲染公式。因此某些 TeX 写法本身没错，但可能在 MathJax 看到之前已经被 Markdown 改坏。复杂公式优先用 `{% math() %}…{% end %}`。

<table><thead><tr><th style="text-align:left">容易踩坑的写法</th><th style="text-align:left">稳定写法</th><th style="text-align:left">原因</th></tr></thead><tbody><tr><td style="text-align:left"><code>\bigg\{...\bigg\}</code></td><td style="text-align:left"><code>\bigg\lbrace...\bigg\rbrace</code></td><td style="text-align:left"><code>\{</code> 可能被 Markdown 当作转义处理</td></tr><tr><td style="text-align:left"><code>\pi^*</code></td><td style="text-align:left"><code>\pi^{\ast}</code></td><td style="text-align:left"><code>*</code> 可能触发 Markdown 斜体</td></tr><tr><td style="text-align:left"><code>P\|Q</code> 或 <code>P||Q</code></td><td style="text-align:left"><code>P\Vert Q</code></td><td style="text-align:left">竖线容易被 Markdown 或表格语法干扰</td></tr><tr><td style="text-align:left"><code>\|\Delta\theta\|</code></td><td style="text-align:left"><code>\lVert\Delta\theta\rVert</code></td><td style="text-align:left">范数语义更清楚，也更稳</td></tr><tr><td style="text-align:left">行尾 <code>\\</code></td><td style="text-align:left">行尾 <code>\\\\</code>，或使用 <code>math</code> shortcode 后写正常 <code>\\</code></td><td style="text-align:left">Markdown 行尾反斜杠可能被当作硬换行</td></tr><tr><td style="text-align:left"><code>_</code> 多的长公式</td><td style="text-align:left">用 <code>math</code> shortcode</td><td style="text-align:left">下标里的 <code>_</code> 可能和 Markdown 强调语法打架</td></tr></tbody></table>

如果写在 `math` shortcode 里，上面这些可以按更接近原生 MathJax 的习惯写；如果直接写在普通 Markdown 里，就优先使用右侧稳定写法。

## 二十一、快速索引

<table><thead><tr><th style="text-align:left">想查</th><th style="text-align:left">关键词</th></tr></thead><tbody><tr><td style="text-align:left">正下方、argmax、max 下标</td><td style="text-align:left"><code>\limits</code>、<code>\underset</code></td></tr><tr><td style="text-align:left">约等于、正比、不等于</td><td style="text-align:left"><code>\approx</code>、<code>\propto</code>、<code>\ne</code></td></tr><tr><td style="text-align:left">希腊字母 theta、tau、Delta</td><td style="text-align:left"><code>\theta</code>、<code>\tau</code>、<code>\Delta</code></td></tr><tr><td style="text-align:left">梯度、偏导、拉普拉斯</td><td style="text-align:left"><code>\nabla</code>、<code>\partial</code>、<code>\nabla^2</code></td></tr><tr><td style="text-align:left">多行公式、换行、对齐</td><td style="text-align:left"><code>aligned</code>、<code>\\</code>、<code>&amp;</code></td></tr><tr><td style="text-align:left">矩阵、方程组、分段函数</td><td style="text-align:left"><code>bmatrix</code>、<code>cases</code>、<code>array</code></td></tr><tr><td style="text-align:left">花体、黑板粗体、实数集</td><td style="text-align:left"><code>\mathcal</code>、<code>\mathbb</code></td></tr><tr><td style="text-align:left">括号自动变大</td><td style="text-align:left"><code>\left</code>、<code>\right</code></td></tr><tr><td style="text-align:left">箭头、映射、带字箭头</td><td style="text-align:left"><code>\leftarrow</code>、<code>\mapsto</code>、<code>\xrightarrow</code></td></tr></tbody></table>

参考：

- [科学空间：MathJax 在线 / LaTeX 参考](https://spaces.ac.cn/latex.html)
- 本站 Markdown 数学公式写作习惯与常用机器学习公式模板
