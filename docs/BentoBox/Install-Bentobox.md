# ビデオチュートリアル

[![ビデオサムネイル](https://i.ytimg.com/vi/01MagYDuOCk/hqdefault.jpg?sqp=-oaymwEjCPYBEIoBSFryq4qpAxUIARUAAAAAGAElAADIQj0AgKJDeAE=&rs=AOn4CLCzVNO0ObSEMOOpYtUEtv4LjsMhBA)](https://www.youtube.com/watch?v=01MagYDuOCk)

# はじめに

BentoBoxは強力で多機能なプラグインです。BentoBoxWorldでは、わかりやすいインストール手順を紹介しています。

ほとんどのPaperプラグインと違い、BentoBoxはドラッグ&ドロップより少し手間がかかりますが、その分無限の可能性が広がります。

始めましょう！

***

# BentoBoxのダウンロード

BentoBoxは様々なウェブサイトで**無料**でダウンロードできます。公式リリースは[download.bentobox.world](https://download.bentobox.world)、[Hangar](https://hangar.papermc.io/BentoboxWorld/)、または[GitHub `Releases`タブ](https://github.com/BentoBoxWorld/bentobox/releases)で見つけられ、**テストされていない**開発ビルドは[Jenkins](https://ci.codemc.io/job/BentoBoxWorld/job/BentoBox/)からダウンロードできます。

# BentoBoxのセットアップ

BentoBoxをダウンロードしたら、サーバーの`plugins`フォルダに置いてください。必須の依存関係はありません。BentoBoxは見つけたプラグイン（Vault、PlaceholderAPI、Multiverse-Coreなど）に自動的にフックして機能を拡張します。

サーバーを起動し、プラグインが完全に読み込まれるまで待ちます。接続しても、**BentoBox本体だけでは何も起こりません**。実際に機能させるには、SkyBlockなどの[アドオン](Addons.md)が必要です。

サーバーを停止します。BentoBoxの`config.yml`ファイルが生成されます。

# アドオンのインストール

[アドオン](Addons.md)がBentoBoxを特別にします。ただし、これらは**プラグインではない**ため、`plugins`フォルダに入れると起動しません。

まず、追加したいアドオンをダウンロードします。公式アドオンは[https://download.bentobox.world](https://download.bentobox.world)から簡単に入手できます。個別にダウンロードする場合は[BentoBoxWorldのリポジトリ一覧](https://github.com/BentoBoxWorld)の各`Releases`タブを参照してください（**未テスト**の開発ビルドは[Jenkins](https://ci.codemc.io/job/BentoBoxWorld/)から）。

すべてダウンロードしたら、`plugins/BentoBox/addons`フォルダに置いてサーバーを起動し、設定ファイルが生成されるまで待ちます。その後、サーバーを停止して設定を編集してください。

アドオンがBentoBoxバージョンと互換性がない場合があります。公式アドオンには対応バージョンが記載されていますが、更新なしで新しいバージョンに対応していることも多いです。

# まとめ

以上でセットアップ完了です！ご利用いただきありがとうございます。ぜひBentoBoxをお楽しみください。
