---
date: '{{ .Date }}'
draft: true
title: {{ replace .File.ContentBaseName "-" " " | title | jsonify }}
summary: ""
tags: []
categories: []
---
