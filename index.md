---
layout: default
title: 規約・プライバシー
---
# {{ site.brand }} 規約・プライバシー

{{ site.brand }} が提供するアプリ・ウェブサービスの規約と、個人情報の取り扱いをまとめています。

## 全サービス共通

- [共通プライバシーポリシー]({{ '/privacy/' | relative_url }})
- [開示等のご請求について]({{ '/requests/' | relative_url }})
- お問い合わせ：{% include contact.html %}

## サービスごとの規約

| サービス | 利用規約 | プライバシー補足事項 |
|---|---|---|
{% for s in site.data.services %}| [{{ s.name }}]({{ s.url }}) | [利用規約]({% if s.terms contains '://' %}{{ s.terms }}{% else %}{{ s.terms | relative_url }}{% endif %}) | {% if s.privacy %}[補足事項]({{ s.privacy }}){% else %}共通ポリシーのとおり{% endif %} |
{% endfor %}
