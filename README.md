# wenje-beamer

本地 beamer 主题 `beamerthemewenjebeamer`, 封装 MiKTeX 自带的 metropolis. 用它的 deck 开头只需两行:

```
\documentclass[10pt]{ctexbeamer}
\usetheme{wenjebeamer}
```

## 为什么不直接改 metropolis

`beamerthememetropolis.sty` 装在 `%APPDATA%\MiKTeX\tex\latex\beamertheme-metropolis`, 属于 MiKTeX 官方包, 升级会整目录覆盖. 本主题另起包名与目录, 只依赖 metropolis, 不碰它的任何文件.

## 封装了哪些东西

- `booktabs`, `ccicons` (`scale=2`), `pgfplots` 加 `dateplot` 库, `appendixnumberbeamer`, `xspace`
- `etoolbox` 补丁: `metropolis@block` 的正文盒子前补 `vskip 1ex`, 块标题与块正文不再贴在一起
- `\themename` 宏, 带 `\@ifundefined` 保护
- 主题选项原样转给 metropolis, 例如 `\usetheme[progressbar=frametitle]{wenjebeamer}`

字体一个字没改: 西文 Fira Sans Light / Fira Sans / Fira Mono, 中文由 ctexbeamer 的 Windows 字体集接管, 数学 CMR.

## 安装

拷 `beamerthemewenjebeamer.sty` 到 MiKTeX 用户树并刷新文件名库:

```
copy beamerthemewenjebeamer.sty "%APPDATA%\MiKTeX\tex\latex\wenje-beamer\"
initexmf --update-fndb
```

改完本仓的 sty 必须重拷并重刷, MiKTeX 不跟随源码.

## 文件

- `beamerthemewenjebeamer.sty`: 主题本体, 唯一源文件
- `demo.tex`: metropolis 官方演示, 开头换成本主题
- `demo.pdf`: 该演示的编译结果, 当效果样张
- `logo.svg` / `logo.eps` / `logo.pdf`, `demo.bib`: 演示用素材

## 已知

`numbering=fraction` 显示 `1/100` 这类总数, 与封装无关: 直接 `\usetheme[numbering=fraction]{metropolis}` 同样如此.
