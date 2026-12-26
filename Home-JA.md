# Fire Emblem 8 Expansion

🌐 [English](Home) | **日本語** | [简体中文](Home-ZH)

[`fireemblem8-expansion`](https://github.com/laqieer/fireemblem8-expansion) のプロジェクト Wiki へようこそ。現代的な GCC/AAPCS ツールチェインで独自の『ファイアーエムブレム 聖魔の光石』拡張プロジェクトを構築するための **GitHub テンプレートリポジトリ**兼フレームワークです。

> **ドキュメント方針:** コアフレームワークの権威ある技術ドキュメントはリポジトリ内のバージョン管理された Markdown ファイル（`docs/`・`docs/ja/`・`docs/zh-Hans/`）であり、CI により**英語・日本語・簡体字中国語**の同期整合性が検証されます。同梱のプレイアブル作品（**『グラド復興記』 / Restoration of Grado**）については、リポジトリのソースデータから直接生成された3言語完全攻略＆データベース Wiki も公開しています。

## サンプル作品プレイヤー Wiki — 『グラド復興記』(Restoration of Grado)

全22章の攻略チャート、仲間加入条件、初期能力・成長率・Lv.20期待値、クラス上限・クラスチェンジ補正、武器・アイテム、店・宝箱、支援会話、戦闘計算式、ルート分岐・全エンディングを**ゲーム対応の3言語すべて**で収録しています。

| 言語 | プレイヤー Wiki ポータル | 主なダイレクトリンク |
| --- | --- | --- |
| **简体中文 (Simplified Chinese)** | [《古拉德复兴录》攻略与资料首页](Restoration-of-Grado-ZH) | [与原版区别](Restoration-of-Grado-ZH-Differences) · [人物加入](Restoration-of-Grado-ZH-Characters-Recruitment) · [全武器道具](Restoration-of-Grado-ZH-Items) · [分支与结局](Restoration-of-Grado-ZH-Choices-Endings) |
| **English** | [Restoration of Grado — Walkthrough & Data Home](Restoration-of-Grado-EN) | [Differences vs FE8](Restoration-of-Grado-EN-Differences) · [Recruitment](Restoration-of-Grado-EN-Characters-Recruitment) · [Weapons & Items](Restoration-of-Grado-EN-Items) · [Choices & Endings](Restoration-of-Grado-EN-Choices-Endings) |
| **日本語 (Japanese)** | [『グラド復興記』攻略＆データベース トップ](Restoration-of-Grado-JA) | [原作との違い](Restoration-of-Grado-JA-Differences) · [仲間加入表](Restoration-of-Grado-JA-Characters-Recruitment) · [武器・アイテム](Restoration-of-Grado-JA-Items) · [分岐・ED一覧](Restoration-of-Grado-JA-Choices-Endings) |

## 独自プロジェクトを始める（テンプレートリポジトリ）

[`fireemblem8-expansion`](https://github.com/laqieer/fireemblem8-expansion) は、独自の『ファイアーエムブレム 聖魔の光石』改造 ROM やキャンペーンを構築するための **GitHub テンプレートリポジトリ**です。GitHub 上で **[Use this template](https://github.com/laqieer/fireemblem8-expansion/generate)**（**Create a new repository**）をクリックするか、GitHub CLI で作成・初期化します。

```bash
gh repo create my-fe8-project --template laqieer/fireemblem8-expansion --public --clone
cd my-fe8-project
git submodule update --init --recursive
./scripts/quickstart.sh
```

非公開リポジトリにする場合は `--public` の代わりに `--private` を指定してください（フォークはフレームワーク本体へ貢献する場合のみ使用します）。続いて `config.mk` の `EXPANSION_ROM_TITLE`・`EXPANSION_ROM_GAME_CODE`・`EXPANSION_ROM_MAKER_CODE`・`EXPANSION_SAVE_COMPAT_EPOCH` を作品向けに更新し、`./configure` で任意機能やロケールを永続化した上で、直接編集または分離された `FE8_PROJECT` プロファイルとしてコンテンツを作成します。詳細は[クイックスタート＆テンプレートガイド](https://github.com/laqieer/fireemblem8-expansion/blob/master/docs/ja/quickstart.md)を参照し、著作権のある ROM・セーブ・パッチを Git に含めない（`python3 scripts/artifact_guard.py --revision HEAD`）よう確認した上で、完成作品は[Fire Emblem 8 Expansion 製プロジェクト一覧](Projects-Built-on-FE8-Expansion-JA)へぜひ登録してください。

## クイックスタート（フレームワーク）

リポジトリのチェックアウト直下で次を実行します。

```bash
./scripts/quickstart.sh
```

これによりサポート対象のモダンツールチェインを自動導入または検証し、リリース ROM をビルドして決定論的起動チェックを実行します。旧来の agbcc ビルドは明示的なアーカイブ経路でのみ利用可能です。

- [クイックスタート完全ガイド](https://github.com/laqieer/fireemblem8-expansion/blob/master/docs/ja/quickstart.md)
- [サポート対象ホスト・ツールチェイン・ターゲット](https://github.com/laqieer/fireemblem8-expansion/blob/master/docs/ja/framework-support.md)
- [リポジトリ README（日本語）](https://github.com/laqieer/fireemblem8-expansion/blob/master/README.ja.md)

## コントリビューター向けガイド

| 目的 | 参照ガイド |
| --- | --- |
| この GitHub テンプレートから独自プロジェクトを始める | [クイックスタート＆テンプレートガイド](https://github.com/laqieer/fireemblem8-expansion/blob/master/docs/ja/quickstart.md) |
| フレームワークの全体構造を理解する | [アーキテクチャ概要](https://github.com/laqieer/fireemblem8-expansion/blob/master/docs/ja/architecture.md) |
| キャラクター・クラス・アイテム・章・イベントを作成する | [生成データチュートリアル](https://github.com/laqieer/fireemblem8-expansion/blob/master/docs/ja/generated_data_tutorial.md) |
| スターター機能や危険範囲表示を有効化・拡張する | [スターター機能](https://github.com/laqieer/fireemblem8-expansion/blob/master/docs/ja/starter_features.md) |
| 拡張 UI テキストやロケールカタログを作成する | [ローカライズガイド](https://github.com/laqieer/fireemblem8-expansion/blob/master/docs/ja/localization.md) |
| README・ドキュメント・Wiki の英・日・中同期を維持する | [多言語ドキュメント同期ガイド](https://github.com/laqieer/fireemblem8-expansion/blob/master/docs/ja/multilingual_docs.md) |
| デバッグや決定論的ランタイムシナリオを追加する | [デバッグツール](https://github.com/laqieer/fireemblem8-expansion/blob/master/docs/ja/debugtools.md)・[gba-playtest](https://github.com/laqieer/fireemblem8-expansion/blob/master/docs/ja/gba-playtest.md) |
| コードやドキュメントに貢献する | [コントリビューションガイド](https://github.com/laqieer/fireemblem8-expansion/blob/master/docs/ja/CONTRIBUTING.md) |
| アーカイブ用途のバイト一致デコンパイル作業を行う | [アーカイブ・デコンパイルガイド](https://github.com/laqieer/fireemblem8-expansion/blob/master/docs/ja/archival-decomp.md) |

## サポート経路とアーカイブ経路

- **サポート対象:** AAPCS を採用したモダン `arm-none-eabi` GCC。引数なしの `make` でこの経路をビルド・起動検証します。
- **アーカイブ専用:** `make legacy` または `./scripts/quickstart.sh --legacy` による agbcc バイト一致ビルド。リリースフレームワーク経路ではありません。

管理されている全ガイドとサブシステムリファレンスの一覧は[ドキュメント目次](https://github.com/laqieer/fireemblem8-expansion/blob/master/docs/ja/README.md)を参照してください。

同梱作品やコミュニティ制作プロジェクトは[Fire Emblem 8 Expansion 製プロジェクト一覧](Projects-Built-on-FE8-Expansion-JA)をご覧ください。本フレームワークで構築した作品の登録も歓迎しています！

## 法的・リリース境界

ビルドに元の ROM は不要です。合法的に入手した `baserom.gba` は任意であり、アーカイブ用途の逆アセンブル比較にのみ使用します。ROM・セーブデータ・ステートセーブ・パッチ・生成バイナリ・未承認ゲームアセットを配布しないでください。

現在このリポジトリは `master` ブランチでソース開発を公開しています。公式バージョンリリースは引き続き来歴検証および人的承認ゲートの対象です。

- [プロジェクトガバナンス](https://github.com/laqieer/fireemblem8-expansion/blob/master/docs/ja/project-governance.md)
- [Issue 解決ポリシー](https://github.com/laqieer/fireemblem8-expansion/blob/master/docs/ja/issue-resolution-policy.md)
- [多言語ドキュメント同期ガイド](https://github.com/laqieer/fireemblem8-expansion/blob/master/docs/ja/multilingual_docs.md)
