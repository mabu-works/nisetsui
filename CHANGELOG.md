# 更新履歴

更新履歴はこのファイルに記録します。見出しは `v版（YYYY-MM-DD）`、分類は 追加 / 変更 / 修正 / 削除 を使います。

## v2.0.1（2026-12-09）

### 変更

- コード整形とディレクトリ構造の見直し（機能・文言・公開URLの変更なし）。整形設定として densha と同じ `.prettierrc.json`（printWidth 100、インデント2、ダブルクォート、セミコロンあり、末尾カンマ）と `.editorconfig` を追加し、HTML / CSS / JavaScript / JSON / YAML の全ファイルを Prettier で整形した。ロジックと期待値は変更なし（単体テスト21件は整形後も全パス）。
- テスト置き場を `test/` から `tests/` に改名し、sabasute と同じ型に揃えた（`package.json` の test スクリプトも追随）。
- Service Worker のキャッシュ名を `nisetsui-v2` から `nisetsui-v2.0.1` に更新（資産の内容が整形で変わるため。旧キャッシュは activate 時に削除される）。
- Windows版は対象外のため 1.0.0 のまま。

## v2.0.0（2026-12-09）

### 変更

- Web版を HTML / CSS / JavaScript の基礎から再設計（sabasute v3.1.0 と同じ方式）。HTML はセマンティック構造（header / nav / main / section / footer、見出し階層、skip link）へ書き直し、CSS は `style.css` をデザイントークン→ベース→レイアウト→コンポーネント→レスポンシブの層構成で再構成した。配色・雰囲気・URL・機能・データ・文言の意味は変更なし。
- 見出しの絵文字を廃止し、テーマ切り替えボタンのアイコンを絵文字から SVG に変更（出し分けは CSS が `data-theme` で行う）。フッターはブランド＋説明＋ナビ構成に統一した。
- プライマリボタンのグラデーションを濃いめのアクセント色に変更し、白文字とのコントラスト比 4.5:1 以上を確保した。その他の配色も両テーマでコントラスト 4.5:1 以上を確認済み。
- Service Worker のキャッシュ名を `nisetsui-v1` から `nisetsui-v2` に更新（旧キャッシュは activate 時に削除される）。
- Windows版は対象外のため 1.0.0 のまま。

## v1.0.0（2026-11-28）

### 追加

- 統一開発フロー（Issue → ブランチ → PR → CI → Rebase and merge）に沿って、リポジトリをゼロから再作成。
- 描画の純ロジックを `js/render-core.js` に分離し、単体テスト（`npm test`、21件）を追加。旧実装との差分検証（約31,700件の比較）と、ヘッドレス描画のピクセル単位の一致確認を実施。
- CI に `workflow_dispatch` と単体テストのステップを追加。

### 変更

- バージョン管理を日付管理から 1.0.0 にリセット（Windows 版の csproj は従来どおり 1.0.0）。
- Service Worker のキャッシュ名を `nisetsui-v3` から `nisetsui-v1` にリセット（旧キャッシュは activate 時に削除される）。
- Windows 版 exe の配布方法を GitHub Release への添付から、各自が `windows/build.bat` / `windows/build.sh` でビルドする形に変更（全リポジトリ共通の「Release はノートのみ」方針に合わせる）。README のダウンロードリンクは削除した。

### 削除

- なし（機能の削除はない。再作成前の全機能を再現している）。

## 2026-11-25（ドキュメント）

- README・CHANGELOG を新ドキュメント設計（2026-11-25）に合わせて再構成（メタ表の追加、節構成と見出し形式の統一）。内容の事実は変更なし。

## 2026-11-24

### 追加

- Windows 版を追加（`windows/`、.NET 8 / WinForms）。Web 版と同じカードレイアウト・アイコン描画・カウント表記（万/億）でツイート風画像を生成し、PNG 保存できる。フォントは Yu Gothic UI で代替し、隠し機能（Discordアイコン取得）は未収録。ビルドは `windows/build.bat` / `windows/build.sh`、成果物は `windows/dist/Nisetsui.exe`（git には含めない）。
- GitHub Release「Windows版 v1.0.0」を公開（タグ `v1.0.0`、exe を添付）。

### 変更

- README・CHANGELOG の書式を統一フォーマットに整理。
