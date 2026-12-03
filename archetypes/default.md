---
type: posts # 使用 LoveIt 的文章模板 (目录 / 分享 / 字数统计)
date: "{{ .Date }}"
draft: true
title: '{{ replace .File.ContentBaseName "-" " " | title }}'
slug: "index" # URL 用英文，文件名可保留中文
# 特色图片：图片放到 assets/images/<英文名>/featured-image.png，这里填相对 assets/ 的路径
# featuredImage: 'images/example/featured-image.png'
summary: ""
description: ""
categories: []
tags: []
isCJKLanguage: true
---
