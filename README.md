# code-shortcut

`code-shortcut` は VS Code 専用のデスクトップショートカット作成ツールです。  
アイコンは固定で、引数で表示名のみ変更できます。

## 使い方

```bash
./code-shortcut <対象フォルダ> [表示名]
./code-shortcut --dry-run <対象フォルダ> [表示名]
```

- `対象フォルダ`: 開きたいフォルダ（例: `.`）
- `表示名`: 省略可能。ショートカットの表示名だけ変更
- `--dry-run` / `-n`: テストモード。実際にはファイルを作成せず、作成先と内容だけ表示

実行例:

```bash
./code-shortcut .
./code-shortcut . "マイプロジェクト"
./code-shortcut --dry-run . "テスト表示"
```

同名のショートカットファイルが既にある場合は、上書きせずエラーで終了します。

ショートカット作成先はデフォルトで `~/Desktop` です。  
`XDG_DESKTOP_DIR` を指定すると作成先を変更できます。

作成されるファイルは次の形式です。

- デフォルト: `~/Desktop/マイプロジェクト.desktop`
- `XDG_DESKTOP_DIR` 指定時: `/tmp/shortcuts/マイプロジェクト.desktop`

一般的な作成先ディレクトリの例:

- 英語環境: `/home/yun/Desktop`
- 日本語環境: `/home/yun/デスクトップ`
