# policies

運営ブランドの規約・プライバシーポリシーを GitHub Pages で公開するためのリポジトリ。

- **公開用の文書だけを置く。** 内部の報告書・セキュリティ情報・個人情報（運営者の本名・住所を含む）は置かない。
- 名称・問い合わせ先・制定日は `_config.yml` でだけ管理する（ページに直接書かない）。ブランド名を変えるときは `brand` の1行を変えて push する。
- サービスの追加・変更は `_data/services.yml` を編集する。Google アナリティクスの有無などは、実装と一致させる。
- リポジトリ名にブランド名を含めないことで、ブランドを変えても URL（`https://<ユーザー名>.github.io/policies/`）が変わらない。

## 構成

| パス | 内容 |
|---|---|
| `privacy.md` | 共通プライバシーポリシー（`/privacy/`） |
| `requests.md` | 開示等のご請求について（`/requests/`） |
| `apps/*.md` | ゲーム系アプリの利用規約（`_layouts/game-terms.html` のひな形を使う） |
| `index.md` | 一覧 |

アプリ内に規約を持つサービス（名刺メルマガ名簿など）は、アプリ側にプライバシー補足事項と利用規約があり、ここからリンクする。

## 手元で確認する

```bash
gem install jekyll
jekyll serve   # http://localhost:4000/policies/
```
