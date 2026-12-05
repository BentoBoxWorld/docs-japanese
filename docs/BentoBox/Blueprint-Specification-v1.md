# BentoBoxブループリント仕様

**バージョン1**

!!! warning "非推奨"
    このページは履歴参考のために保存されています。現在の完全な仕様 — ブループリント、ブロック、エンティティ、バンドルのすべてのフィールド、および検証用の公開JSON Schema — は[ブループリントファイルフォーマット](Blueprint-Format.md)ページです。

このドキュメント内のキーワード「MUST」「MUST NOT」「REQUIRED」「SHALL」「SHALL NOT」「SHOULD」「SHOULD NOT」「RECOMMENDED」「MAY」「OPTIONAL」は、[RFC 2119](http://www.ietf.org/rfc/rfc2119.txt)に従って解釈されます。

## はじめに

この仕様は、[Minecraft](https://minecraft.net)ワールドのリージョン（ブロックとエンティティで構成される）をシリアライズしてディスクまたはJSONベースデータベースに保存するフォーマットを定義しています。プラットフォーム、バージョン、改造状態に関係なく、最大限の互換性を持つように設計されています。

BentoBoxブループリントフォーマットは、Minecraftワールドのリージョンをディスクまたはユーザーが選んだストレージにシリアライズして、後でワールドに戻す機能を提供します。サードパーティのソフトウェアやプラグインに依存する必要がありません。

## リビジョン履歴

| バージョン | 日付 | BentoBoxバージョン | 説明 |
|---|---|---|---|
| 1 | 2019-06-09 | [1.5.0](https://github.com/BentoBoxWorld/BentoBox/releases/tag/1.5.0) | 初期バージョン、BentoBox Schemフォーマットの派生 |
| 1.1 | 2026 | 2.x | ストレージフォーマットが圧縮（zip）バイナリからプレーンJSONに変更；`.blueprint`が主要な拡張子になりました；レガシーの`.blu`（zip）ファイルは後方互換性のため引き続き読み込み可能 |

## 定義

### <a name="defMaterial"></a>マテリアル（Material）

[Material](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html)は[Bukkit API](https://dev.bukkit.org/)が提供するIDで、ブロックやアイテムの種類を定義しています。光、透明度、描画方法などのクライアント側のレンダリングオプションに影響します。実際のNamespacedKeyへのプログラム的なショートカットです。

## 仕様

### フォーマット

この仕様で定義された構造は、ユーザーが選んだストレージに[JSON](https://json.org)形式で保存されます。ブループリントファイルは`.blueprint`拡張子を持つ**プレーン（非圧縮）JSON**として保存されます。

レガシーブループリントファイルは`.blu`拡張子を持つzip（圧縮）バイナリ形式でした。BentoBoxは後方互換性のため`.blu`ファイルを読み込み続けますが、新しいブループリントはすべて`.blueprint`プレーンJSON形式で保存されます。

この仕様のファイルは、以下のいずれかの拡張子を使用しなければなりません：
* `.blueprint` — プレーンJSON（現在の推奨）
* `.blu` — zip/圧縮JSON（レガシー）

すべてのフィールド名は**大文字小文字を区別**します。

### スキーマ

#### フィールド

| フィールド名 | 型 | 説明 |
|---|---|---|
| name | `String` | ブループリントの表示名 |
| icon | `String` | ゲーム内でブループリントをアイコンとして表すアイテムの[マテリアル](#defMaterial) |
| attached | `Array` | |
| entities | `Array` | |
| blocks | `Array` | |
| xSize | `integer` | |
| ySize | `integer` | |
| zSize | `integer` | |
| bedrock | `Array` | |
