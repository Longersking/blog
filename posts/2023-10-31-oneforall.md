---
title: oneforall配置安装
date: 2023-10-31
category: 技术文章
tags: [渗透测试, 工具命令]
link: https://blog.longersking.site/p/2023-10-31-oneforall/
source: csdn
original_url: https://blog.csdn.net/longwanlian/article/details/134149568
---

下载地址[GitHub - shmilylty/OneForAll: OneForAll是一款功能强大的子域收集工具](https://github.com/shmilylty/OneForAll)

下载完成后进入项目目录

如我的安装放在E:\SafeTool\OneForAll-master位置

![](https://blog.longersking.site/assets/3bea757187ef8e8b.webp)

在此路径下输入cmd

![](https://blog.longersking.site/assets/31dd8eddb4f32183.webp)

然后输入一下命令

```python
python -m pip install -U pip setuptools wheel -i https://mirrors.aliyun.com/pypi/simple/
pip3 install -r requirements.txt -i https://mirrors.aliyun.com/pypi/simple/

pip install --upgrade --force-reinstall exrex
```

使用

```python
pip install --upgrade --force-reinstall exrex
```
