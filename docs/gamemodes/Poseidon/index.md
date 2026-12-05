# 🌊 Poseidon

作成・メンテナンス: [tastybento](https://github.com/tastybento)

謎の難破事故のあと、なぜか水の中で息ができるようになった。ただし条件つき。サメみたいに、ずっと泳ぎ続けないと生きていけないんだ。**Poseidon**は、そんな海の中でサバイバルするゲームモードだよ。

深海の廃墟から、キラキラ光るサンゴの街まで。頼れるのは海だけ。生き延びて、建てて、探検しよう。いつか、灼熱の陸に上がる勇気が出るまでね。

## 🐚 特徴

- 🧭 **まったく新しいサバイバル**: 動き続けることが生き残るカギ。止まったら危ないよ。
- 🏰 **水中王国づくり**: 深海にサンゴだらけのお城や水中都市を建てよう。
- ⚔️ **手ごわい相手**: しつこいドラウンド、海のモンスター、海底に眠る秘密に立ち向かおう。
- 🌋 **水没したネザー**: 水に沈んだネザーを探検しよう。
- 📖 **ストーリーつきチャレンジ**: いくつものレベルのクエストをクリアして、Poseidonの世界の謎を解き明かそう。
- 🏝️ **選べるスタート島**: シンプルな難破船、小さなモニュメント、サンゴに彩られた豪華な領域から、始まり方を選べるよ。

## 🔧 セットアップ手順

> おすすめ: Poseidonの機能をフルに使うには、[BentoBox Challengesアドオン](https://github.com/BentoBoxWorld/Challenges)も一緒にインストールしてください。

1. **Poseidonアドオンをダウンロードしてインストールします。**
2. **`/plugins/BentoBox/addons/`フォルダに配置します。**
3. **サーバーを起動します** — Poseidon用の新しいワールドが自動的に生成されます。
4. **事前生成が終わるまで待ちます。** 事前生成はプレイヤーがオンラインでないときだけ動きます。事前生成したチャンクが多いほど、動作が軽くなります。
5. **ログインしてチャレンジを設定します**:
    - `/padmin challenges`を使用する
    - 🕸️ウェブアイコンをクリックして**Poseidon Challenges**をダウンロードする
6. **スターター島を選択します**:
    - サンゴ付き難破船
    - 小型モニュメント付き難破船
    - 小型と大型モニュメント付き難破船
    - `/padmin bp`を使って島をカスタマイズする
7. **（オプション）** `config.yml`を調整するか、管理者設定GUIを使用する。
    - 大きな変更はデータベースの削除とワールドのリセットが必要な場合があります。

## ⚠️ 注意事項

- エンドワールドは現在**未整備**です。
- 島が事前生成されていない場合、ラグが発生することがあります。プレイヤーを招待する前に事前生成を完了させてください。

## ✅ 互換性

| 機能             | サポート状況                         |
|---------------------|------------------------------------|
| Minecraftバージョン   | ✅ 1.21.4以降（旧バージョンとの互換性なし） |
| BentoBoxバージョン    | ✅ 3.3.0以降                  |
| Javaバージョン        | ✅ Java 21                         |

## プレイヤーコマンド

デフォルトのプレイヤーコマンドは`/poseidon`または略して`/po`です。

## Config.yml

config.ymlファイルはPoseidon専用の設定セクションと、より汎用的なワールドおよび島の設定で構成されている点で他のゲームモードと似ています。Poseidonでは、島は「レルム」と呼ばれます。Poseidon固有の設定は以下の通りです:

```
poseidon:
  air-effect:
    # The time a player can be out of the water without suffering in seconds.
    grace-period: 3
    # Damage per second from being in the air.
    damage: 2
    # The time drinking water will prevent damage from air in seconds. Drinking water is the same as drinking a water breathing potion.
    water-effect-time: 30
  # Chance that water mobs will ignore posiedon's children. In percent.
  # Makes game easier..
  water-mob-ignore: 50
```

## パーミッション

パーミッションの一覧は[こちら](Permissions)をご覧ください。

## コマンド

コマンドの一覧は[こちら](Commands)をご覧ください。

## プレースホルダー

プレースホルダーの一覧は[こちら](Placeholders)をご覧ください。

## 変更履歴

??? note "v1.1.1 の新機能"
    **リリース日:** 2026-06-28

    バグ修正リリース — ドロップイン交換、設定またはロケールの変更なし。

    - 🔺 🐛 **平和難易度でのワールド作成中のサーバークラッシュを修正（Paper 26.2）。** ネザーポピュレーターはモンスター（溺死者/ガーディアン/シニアガーディアン）をスポーンしようとしました。これは平和難易度では許可されず、チャンクシステムをクラッシュさせました。モンスタースポーンは平和難易度ではスキップされるようになり、ワールド生成がクラッシュしないように防御的に保護されます。

    [Release v1.1.1](https://github.com/BentoBoxWorld/poseidon/releases/tag/1.1.1)

## 翻訳

{{ translations("Poseidon") }}
