# ChunkBlock

魔法のブロックがひとつ。チャンクもひとつ。そして、絶対に越えられない壁。

**ChunkBlock**は、おなじみのOneBlockの遊び方（魔法のブロックを掘ると別のブロックに変わって、フェーズがどんどん進んでいく）に、16ブロック先の頑丈な境界を足したゲームモードだよ。最初のチャンクの外は全部立ち入り禁止。歩いても、飛んでも、滑空しても、エンダーパールを投げても、乗り物に乗っても、掘っても入れない。外に出る方法はただひとつ、*もっと豊かになる*ことだけ。

島レベルがお金代わり。レベルを上げたら壁まで歩いて、**広げたい方向に向かって壁をパンチ**しよう。向こう側のチャンクが開いて、境界が1マス外へ動くよ。レベルが下がると壁が戻ってくる（新しいチャンクから順番に）。そうなったら、レベルを取り戻すまで畑は壁の向こう側だよ。

作成・メンテナンス：[tastybento](https://github.com/tastybento)。マジックブロックエンジンは[AOneBlock](../AOneBlock/index.md)から来たもので、フェーズファイルは互換性があります。チャンク制御はChunkBlock固有です。

{{ addon_description("ChunkBlock") }}

## プレイヤーがはまる理由

- 🔒 **本当に越えられない境界。** 歩き、ダッシュジャンプ、エリトラ、激流のトライデント、エンダーパール（使った分は返ってくる）、コーラスフルーツ、馬、ボート、トロッコ、クリエイティブの飛行まで、全部ブロックされるよ。しかも奈落から建築上限の上まで、*どの高さでも*。上を飛び越える抜け道も、下を掘り抜ける抜け道もなし。
- 💰 **レベル＝領土。** ショップでも、ランクでも、タイマーでもない。プレイヤーがもともと伸ばそうとしている島レベルが、そのまま土地を買うお金になるんだ。ブロックをひとつ置くたびに、次のチャンクへの頭金がたまっていくよ。
- 👊 **広げるのは自分の拳で。** GUIも`/buy chunk`もなし。オーナーが壁の前に立ってパンチすると、効果音と緑のパーティクルと一緒に世界が開くよ。方向は自分で選べるから、同じ形に育つ島はふたつとないんだ。
- ⚠️ **失うと痛い。でも理不尽じゃない。** レベルが下がると、最後に開いたチャンクから順番に、ぴったり逆順でロックされ直すよ。中のものには一切手をつけない。建物もチェストもモブも、レベルが戻ればちゃんとそこにあるよ。もっとやさしいゲームがいい？configを1行変えるだけで、領土が一度広がったら二度と縮まないようにできるよ。
- 🗺️ **フロンティアが見える。** プレイヤーごとのパーティクルのカーテンが、近くのロックされた面を全部示してくれるよ（オプションでクライアント側のバリアブロックも出せる）。`/ch chunks`を使えば、持っているチャンク、次に開けられるチャンク、そのコストが色分けのマップで表示されるよ。
- 🧱 **何ひとつ漏れ出さない。** ピストン、流れる液体、ディスペンサー、木の成長、火や草の広がり、爆発、モブの自然スポーンは全部境界線で止まるよ。落としたアイテムも、立ち入り禁止エリアに消えずに跳ね返ってくる。
- ⛏️ **中身はOneBlockそのもの。** 20のテーマ別フェーズ、15,500ブロック分のコンテンツ、重みつきのブロックとモブの抽選、レア度つきのチェスト、ホログラム、ボスバーとアクションバーの進捗表示。それが全部、だんだん広がる箱の中に詰まってるよ。

## セッションはどのような感じか

どこでもない場所の草ブロックの上でスポーン。四方八方に赤い壁。掘る。また掘る。丸石、土、それからいきなり端から歩いて落ちていくニワトリ。50ブロックくらい掘ったところで、チャットに「クレジットがあります」と出る。朝日が昇る側を向いて壁をパンチすると、壁が*崩れ落ちる*。さっきまでの2倍の世界。これでやっと、自分の塔を倒さずに小麦畑が作れる。

レベルが50上がるころには、島は3×3のチャンクになっていて、広げる方向もじっくり考えて選ぶようになってる。もうすぐ海のフェーズだから、崖のある東側に場所を空けておきたい。そしてダンジョンのフェーズで派手に死んで、チャンク1つ分のレベルを失う。かまどをずらっと並べた一番新しいチャンクが、バタンと閉じる。でも消えたわけじゃない。レベルを取り戻すまで、*壁の向こう*にあるだけ。

## セットアップ

!!! warning "Level アドオンは必須です"
    島レベルが唯一のチャンク通貨なので、ChunkBlockはLevel なしでは実行されません。Levelが見つからない場合、ChunkBlockは明確なメッセージと共にコンソールで自分自身を無効にし、半分実行開始しません。

0. BentoBoxをインストールし、サーバーを1回実行してフォルダを存在させます。
1. **Level** アドオンを`plugins/BentoBox/addons/`にインストールします。
2. **ChunkBlock** jar を`plugins/BentoBox/addons/`にドロップしてリスタートします。
3. ChunkBlockは`chunkblock_world`、データフォルダ、`config.yml`、`phases`フォルダ、`phases_index.yml`を作成します。
4. サーバーを停止し、`config.yml`を編集し、変更が生成に影響する場合は作成したワールドを削除します。
5. リスタートします。

ChunkBlockはAOneBlock、CaveBlockなどの他の場所で幸せに実行される——独自のワールド、コマンド（`/ch`、`/chadmin`）、権限（`chunkblock.*`）、フラグ、データベーステーブル。

!!! tip "推奨されるコンパニオン"
    - **Level** ——必須、チューニング価値あり：その死亡ペナルティとブロック値は、ChunkBlockで*領土*設定です。
    - **Border** ——互換性あり。島の全体保護限界を描画します。チャンクフロンティア内はChunkBlock独自のカーテンです。
    - **InvSwitcher** ——他のゲームモードからインベントリを分離します。
    - Challenges、Warps、Likes、Biomes、Greenhouses など通常のようにアンロックされたチャンク内で動作します。

## 互換性

| 機能 | サポート |
|---|---|
| サーバー | ✅ Paper / Spigot、Minecraft 1.21+ |
| BentoBox バージョン | ✅ 3.13.0 以上 |
| Java バージョン | ✅ Java 21 |
| Level アドオン | ⚠️ 必須——島レベルはチャンク通貨 |
| Nether / End | ⪀ デフォルト生成オフ、下記参照 |

## 設定

`config.yml`は標準BentoBoxゲームモードファイルにChunkBlock専用ブロック1つを加えたものです。すべてのオプションはファイル自体にコメント付きです。最新のコピーは[config.yml](https://github.com/BentoBoxWorld/ChunkBlock/blob/develop/src/main/resources/config.yml)にあります。

### チャンク設定

```yaml
chunkblock:
  # 1つのチャンク要求にいくつの島レベルが必要か。最小1。
  levels-per-chunk: 1
  # 島が要求できるチャンク最大数（中央チャンク含む）。
  # 441は完全な21×21チャンク正方形。-1は「保護範囲が保持するもの」という意味。
  max-chunks: 441
  # 支出より下のレベルを失うと、最新のチャンクが再ロックされます。
  # false = 'ラチェットモード': 要求されたチャンクは再ロックされません。
  relock-on-level-loss: true
  # 再ロックされるチャンク内のプレイヤーを移出。
  eject-players-on-relock: true
  # ロックされたチャンク内の自然モブスポーンをキャンセル。
  deny-mob-spawns-in-locked: true
  # ドロップアイテムをボーダーで反発させる代わりに失われないようにする。
  bounce-back-items: true
  border:
    # ロックされたチャンク面でプレイヤー当たりのパーティクルカーテン。
    show-particles: true
    particle-color:
      ==: Color
      ALPHA: 255
      RED: 255
      GREEN: 0
      BLUE: 0
    # クライアント側バリアブロックも送信。純粋にビジュアル。ワールドは決して修正されません。
    client-side-barrier-blocks: false
```

!!! abstract "完全ガイド：[チャンク要求](Chunks.md)"
    各設定がゲームの感覚をどのように影響するか、実践的なクレジット例、再ロックルール、カジュアルまたはハードコアサーバーのペースをチューニングする方法。

### 通常より重要なワールド設定

=== "distance-between-islands"
    !!! summary "8の倍数である必要があります"
        島中心が、チャンク内のど真ん中（x ≡ 8、z ≡ 8）に着地しなければならないか、マジックブロックはチャンク継目に座ります。ChunkBlockは読み込み時にこの値を最も近い8の倍数にスナップするため、手編集の`250`は黙って`248`になります。デフォルトは`256`です。

=== "protection-range"
    !!! summary "2番目の堅いサイズキャップ"
        クレームされたチャンクは島の保護範囲内に完全に収まらなければならないため、範囲は`max-chunks`が何と言おうと領土をキャップします。フィットする最大リングradius は`(protection-range − 8) ÷ 16`、端数切り捨て、`(2r + 1)²`チャンク与えます。

        デフォルト——`protection-range: 240`——では、これは radius 14、841チャンク、`max-chunks: 441`が実際に噛みつく設定です。`max-chunks`を上げれば、範囲がそれを保持し、範囲は決して`distance-between-islands`を超えられないことを思い出してください。

=== "offset-x / offset-z"
    !!! summary "意図的に欠席"
        他のゲームモードワールドオフセットを公開します。ChunkBlockは`start-x`/`start-z`から内部で計算するため、マジックブロックは常にチャンク中央に、設定は一切提供されません。

=== "nether and end"
    !!! summary "デフォルトでオフ"
        両方の`nether.generate`と`end.generate`はデフォルト`false`。いずれかをオンにして、その次元は独自の中央チャンクと同じ要求ルール、同じ島レベルで駆動されます。マジックブロックはOverworldでのみ存在します。

### フェーズ

マジックブロック、フェーズファイル、`phases_index.yml`は、AOneBlockで行うのとまったく同じように動作します——形式はバイト単位で互換性があり、コミュニティフェーズパックは直接ドロップされます。

!!! abstract "完全ガイド：[マジックブロックとフェーズ](Phases.md)"
    出荷された20フェーズ進行、フェーズインデックス、管理フェーズエディター、完全なフィールド参照の場所。

### カスタマイズ可能なGUI

ChunkBlockはBentoBoxテンプレートパネルAPIをフェーズGUIに使用します。初回実行時、`plugins/BentoBox/addons/ChunkBlock`下の`panels`フォルダに`phases_panel.yml`を作成します。[カスタマイズ可能なGUI](../../Tutorials/generic/Customizable-GUI.md)メカニクスを参照。`PREVIOUS`、`NEXT`、`PHASE`ボタンタイプは[AOneBlockドキュメント](../AOneBlock/index.md#customizable-guis)で説明されている通り動作します。

## コマンド

!!! tip
    デフォルトプレイヤーコマンドは`/ch`（別称`/chunkblock`）、デフォルト管理者コマンドは`/chadmin`（別称`/chunkblockadmin`、`/cha`）です。両方とも`config.yml`の`chunkblock.command`下で設定可能です。

=== "ChunkBlock ユニークプレイヤーコマンド"
    - `/ch chunks` ——チャンク数、支出可能なクレジット、領土のチャットマップ。
    - `/ch count` ——現在のマジックブロック数とフェーズ。
    - `/ch phases` ——フェーズGUI。
    - `/ch setcount <number>` ——既に到達したフェーズをリプレイ。
    - `/ch check` ——マジックブロックをリスポーンさせるか、パーティクルを表示。
    - `/ch bossbar` / `/ch actionbar` ——プログレスディスプレイをトグル。

=== "ChunkBlock ユニーク管理者コマンド"
    - `/chadmin chunks <player> [reset]` ——プレイヤーのチャンク、支出、クレジットを検査、または中央チャンクに再ロック。
    - `/chadmin bypass` ——自分用のチャンクロック強制をトグル。
    - `/chadmin setcount <player> <number> [lifetime]` ——プレイヤーのブロックカウントを設定。
    - `/chadmin setchest <phase> <rarity>` ——見ているチェストをフェーズに保存。
    - `/chadmin sanity [<phase>]` ——フェーズの確率をコンソールでチェック。
    - `/chadmin phases` ——フェーズ順序エディター。

[完全なChunkBlockコマンドリスト](Commands.md)

## 権限

!!! tip
    すべてのChunkBlock権限は`chunkblock.`とプレフィックスされています。

!!! warning "`chunkblock.mod.bypasschunks`はopsに与えられていません"
    チャンクロックバイパスのデフォルトは`false`——**not** `op`——だから、スタッフは権限プラグインで明示的に付与するまでみんなと同じルールでプレイします。BentoBoxの`chunkblock.mod.bypasslock`から意図的に分離されており、これは島*ロック*をバイパスし、異なる機能です。

=== "プレイヤー権限"
    - `chunkblock.island.chunks` ——`/ch chunks`を使用。デフォルト`true`。
    - `chunkblock.count` ——`/ch count`を使用。デフォルト`true`。
    - `chunkblock.phases` ——`/ch phases`を使用。デフォルト`false`。
    - `chunkblock.island.setcount` ——`/ch setcount`を使用。デフォルトOP。
    - `chunkblock.respawn-block` ——`/ch check`を使用。デフォルト`true`。
    - `chunkblock.island.bossbar` / `chunkblock.island.actionbar` ——プログレスディスプレイをトグル。デフォルト`true`。

=== "管理者権限"
    - `chunkblock.admin.chunks` ——`/chadmin chunks`を使用。デフォルトOP。
    - `chunkblock.mod.bypasschunks` ——チャンクロックから除外、`/chadmin bypass`を使用。**デフォルト`false`。**
    - `chunkblock.admin.setcount`、`chunkblock.admin.setchest`、`chunkblock.admin.sanity`、`chunkblock.admin.phases` ——デフォルトOP。

[完全なChunkBlock権限リスト](Permissions.md)

## フラグ

ChunkBlockは独自のフラグIDを登録するため、AOneBlockの隣で実行できます。

| フラグ | タイプ | 説明 | デフォルト |
|---|---|---|---|
| `CHUNKBLOCK_START_SAFETY` | ワールド設定 | プレイヤーは島作成後短時間移動できないため、すぐに落ちません。期間は設定の`starting-safety-duration`です。 | false |
| `CHUNKBLOCK_BOSSBAR` | 島設定 | フェーズプログレスボスバーを表示。設定で`bossbar: true`の場合のみ利用可能。 | true |
| `CHUNKBLOCK_ACTIONBAR` | 島設定 | フェーズプログレスアクションバーを表示。設定で`actionbar: true`の場合のみ利用可能。 | true |
| `MAGIC_BLOCK` | 保護 | マジックブロックを破壊するために必要な最小島ランク。 | COOP |

!!! warning "バージョン1.0.0からアップグレード"
    これらのフラグは1.0.0では`START_SAFETY`、`ONEBLOCK_BOSSBAR`、`ONEBLOCK_ACTIONBAR`と呼ばれていました。アップグレード後にいずれかをデフォルトから変更した場合、1回設定を再適用してください——古い値はもう読まれません。

## プレースホルダー

マジックブロックエンジンから継承されたフェーズプレースホルダーとともに、ChunkBlockは5つの領土プレースホルダーを追加します：

| プレースホルダー | 説明 |
|---|---|
| `%chunkblock_island_chunks%` | アンロックされたチャンク数（中央チャンク含む） |
| `%chunkblock_island_max_chunks%` | この島が要求できる最大チャンク |
| `%chunkblock_island_chunk_credit%` | 今支出可能なレベルクレジット |
| `%chunkblock_island_next_chunk_level%` | 次のチャンクを購入するために必要な総島レベル |
| `%chunkblock_island_ring%` | 最外部のクレームされたチャンクのリング番号 |

[完全なChunkBlockプレースホルダーリスト](Placeholders.md)

## よくあるご質問

??? question "光る赤い壁の先に進めないのはなぜ？"
    そのチャンクはまだロックされているからだよ。島のオーナーで、レベルのクレジットがあれば、壁をパンチすると開くよ。`/ch chunks`でクレジットと開けられるチャンクを確認してね。

??? question "チームメンバーもチャンクを開けられる？"
    開けられないよ。チャンクを開けるかどうかはオーナーが決めること。チームのみんなも領土は使えるし、クレジットの通知も見られるし、`/ch chunks`も使えるけど、境界でクレジットを使えるのはオーナーだけだよ。

??? question "レベルが下がって、畑が壁の向こうに行っちゃった。もう消えた？"
    消えてないよ。ロックされ直したチャンクの中身には一切手をつけないから、ブロックもチェストもモブも置いたまま残ってる。レベルを取り戻せばまた開けられるよ。ロックはいつも一番新しいチャンクからだから、なくした順番の逆で取り戻していくことになるよ。管理者は`relock-on-level-loss: false`で再ロックそのものをオフにできるよ。

??? question "立っていたチャンクがロックされた。どうなるの？"
    自分の島の中で、一番近いロックされていない場所に移動するよ。飛行状態はそのまま、落下ダメージはなし。着地点が安全じゃなければ、足元にブロックが作られるよ。取り残されたり、奈落に落ちたりする人はいないから安心してね。その島に関係ないプレイヤーは、代わりに自分の島のホームに送られるよ。

??? question "もっと早くチャンクを開けるには？"
    島レベルを上げよう。ブロックをもっとたくさん、もっと価値の高いものを置けばOK。管理者は、拡張をもっと気前よくしたいなら`levels-per-chunk`を下げて、マップをゆっくり開かせたいなら上げてね。

??? question "ななめのチャンクは開けられる？"
    直接は無理だよ。新しいチャンクは、すでに持っている領土と**面**で接している必要があるんだ。角のチャンクがほしいなら、先にとなりのどちらかを開けてね。

??? question "島はどこまで大きくなる？"
    `max-chunks`（デフォルトは441、21×21の正方形）と、島の保護範囲に収まる最大のチャンクの正方形の、小さいほうまでだよ。実際の上限は`/ch chunks`で確認できるよ。

??? question "何度も落ちて死んじゃうのはなぜ？"
    最初はチャンク1つ分しか場所がないからね。上に積む前に、まず横に広げよう。それと、死ぬとレベルが減ることがあって、レベルは領土だってことを忘れないでね。

??? question "どんなフェーズがあるの？"
    AOneBlockと同じ流れだよ：平原、地下、冬、海、ジャングル、沼地、ダンジョン、砂漠、ネザー、豊穣、荒廃、ディープダーク、エンド、繁茂した洞窟、鍾乳洞、マングローブの沼地、草地、サクラの林、尖った山頂、硫黄の洞窟。詳しくは[フェーズ](Phases.md)を見てね。

??? question "ネザーやエンドはある？"
    どちらもデフォルトではオフだよ。`config.yml`でオンにすると、それぞれに中心のチャンクができて、同じルールでチャンクを開けていけるよ。魔法のブロックがあるのはオーバーワールドだけだよ。

??? question "Borderアドオンは必要？"
    必要ないし、外す必要もないよ。Borderは島の保護範囲の外枠を、ChunkBlockはその内側のチャンクの境界を表示するんだ。表示するものが違うから、一緒に使っても問題なし。

??? question "バグを見つけた／機能のアイデアがある。どこに書けばいい？"
    [issue tracker](https://github.com/BentoBoxWorld/ChunkBlock/issues)に書いてね。

## 翻訳

{{ translations("ChunkBlock") }}

## API

ChunkBlockはデータを独自のデータベーステーブル`ChunkBlockIslands`に保存し、イベント、リクエストハンドラー、アドオンクラスを通じて領土状態を公開します。

プロジェクトにprovided依存関係として追加します：

```xml
<dependency>
    <groupId>world.bentobox</groupId>
    <artifactId>chunkblock</artifactId>
    <version>1.0.1</version>
    <scope>provided</scope>
</dependency>
```

### データオブジェクト

=== "OneBlockIslands"
    !!! summary "説明"
        島単位の状態：AOneBlockエンジンから継承されたマジックブロック進行プラス、チャンク領土。

        ソースへのリンク：[OneBlockIslands](https://github.com/BentoBoxWorld/ChunkBlock/blob/develop/src/main/java/world/bentobox/chunkblock/dataobjects/OneBlockIslands.java)

    !!! question "変数"
        - `uniqueId` ——島一意ID、島の`uniqueId`に等しい。
        - `blockNumber` ——現在の破壊ブロック番号。
        - `lifetime` ——これまでに破壊されたすべてのブロック数。
        - `phaseName` ——現在のフェーズ名。
        - `hologram` ——表示されているホログラムテキスト。
        - `unlockedChunks` ——順序付けられた`"dx,dz"`要求リスト、中央チャンクに相対。`"0,0"`は常に最初で削除できません。
        - `lastKnownLevel` ——前回の計算時の島レベル、利益と損失を検出するために使用。

    !!! example "コード例"
        ```java
        public void accessChunkBlockData(@NonNull Island island) {
            BentoBox.getInstance().getAddonsManager().<ChunkBlock>getAddonByName("ChunkBlock")
                .ifPresent(chunkBlock -> {
                    OneBlockIslands data = chunkBlock.getOneBlocksIsland(island);
                    int chunks = data.getUnlockedChunkCount();
                    List<String> claimOrder = data.getUnlockedChunks();

                    ChunkManager cm = chunkBlock.getChunkManager();
                    long credit = cm.getCredit(island);
                    long spent = cm.getSpentLevels(island);
                    int max = cm.getMaxChunks(island);
                    boolean here = cm.isUnlocked(island, someLocation);
                });
        }
        ```

### イベント

ChunkBlockはAOneBlockマジックブロックイベント（`BlockClearEvent`、`MagicBlockEntityEvent`、`MagicBlockEvent`、`MagicBlockPhaseEvent`——[AOneBlock APIセクション](../AOneBlock/index.md#events)を参照、同じフィールド、`world.bentobox.chunkblock.events`パッケージ内）に加えて独自の2つを発火させます。

=== "ChunkUnlockEvent"
    !!! summary "説明"
        島がクレームするたびに1回発火。**キャンセル不可**——クレームは既に決定され支払われています。これは通知です。

        クラスへのリンク：[ChunkUnlockEvent](https://github.com/BentoBoxWorld/ChunkBlock/blob/develop/src/main/java/world/bentobox/chunkblock/events/ChunkUnlockEvent.java)

    !!! question "変数"
        - `@NonNull Island island` ——チャンクをクレームした島。
        - `@NonNull Vector chunkOffset` ——中央チャンクに相対的なチャンクオフセット（xとz。yは常に0）。
        - `int unlockIndex` ——島のクレーム順序内のチャンクの位置。中央チャンクは0。

    !!! example "コード例"
        ```java
        @EventHandler(priority = EventPriority.MONITOR)
        public void onChunkUnlock(ChunkUnlockEvent event) {
            Island island = event.getIsland();
            Vector offset = event.getChunkOffset();
            int index = event.getUnlockIndex();
        }
        ```

=== "ChunkRelockEvent"
    !!! summary "説明"
        島がレベルドロップの時にチャンクを失うたびに1回発火。**キャンセル不可。** イベントは最近クレームされたものからパネアが、チャンクが実際に取られている順序と一致します。

        クラスへのリンク：[ChunkRelockEvent](https://github.com/BentoBoxWorld/ChunkBlock/blob/develop/src/main/java/world/bentobox/chunkblock/events/ChunkRelockEvent.java)

    !!! question "変数"
        - `@NonNull Island island` ——チャンクを失った島。
        - `@NonNull Vector chunkOffset` ——中央チャンクに相対的なチャンクオフセット。
        - `int unlockIndex` ——クレーム順序でチャンクが保有していた位置。

    !!! example "コード例"
        ```java
        @EventHandler(priority = EventPriority.MONITOR)
        public void onChunkRelock(ChunkRelockEvent event) {
            Island island = event.getIsland();
            Vector offset = event.getChunkOffset();
            int index = event.getUnlockIndex();
        }
        ```

### リクエストハンドラー

コンパイル時の依存関係を望まないプラグインは[Addon Request API](../../BentoBox/Request-Handler-API---How-plugins-can-get-data-from-addons.md)を使用できます。ChunkBlockはマジックブロックエンジンから`island-stats`と`location-stats`を登録プラス：

=== "unlocked-chunks"
    !!! summary "説明"
        プレイヤーの島の領土情報。`"player"` → `UUID`を送信。プレイヤーがChunkBlockワールドで島を持たない場合は空のマップを返します。

    !!! question "返却マップ"
        - `count` ——`Integer`、中央を含むアンロックされたチャンク。
        - `max` ——`Integer`、この島がアンロックできる最大。
        - `ring` ——`Integer`、最外部のアンロックされたチャンクのリング番号。
        - `spent` ——`Long`、チャンク上で既に支出されたレベル。
        - `credit` ——`Long`、支出可能なレベルクレジット。
        - `chunks` ——`List<String>`、クレーム順序の`"dx,dz"`オフセット。

    !!! example "コード例"
        ```java
        Map<String, Object> request = Map.of("player", player.getUniqueId());
        @SuppressWarnings("unchecked")
        Map<String, Object> result = (Map<String, Object>) new AddonRequestBuilder()
                .addonName("ChunkBlock")
                .label("unlocked-chunks")
                .addMetaData(request)
                .request();
        int chunks = (int) result.getOrDefault("count", 0);
        ```

## チェンジログ

??? note "バージョン1.0.0の新機能"
    **リリース：** 2026-07-28

    初回リリース。OneBlockループ、あなたが支払うときに成長するチャンク。

    - **ボーダーを殴ってチャンクを要求。** 島レベルは支出可能なクレジット（`levels-per-chunk`ごと、デフォルト1）。オーナーは壁を狙ってパンチまたは右クリックして次のチャンク、任意の方向を開きます。
    - **領土には後ろ足がある。** すべてのクレームは順番に記録されます。島レベルが支出したもの以下に低下した場合、最近クレームされたチャンクが再ロック、最新のものからです。ビルド内は触れられません。`relock-on-level-loss: false`はラチェットモード。
    - **本当に渡れないボーダー。** 歩き、ダッシュジャンプ、エリトラ、ripツイハリ、エンダーパール（払い戻し）、コーラスフルーツ、乗り物、ボート、フライはゲート設定です。ピストン、液体、ディスペンサー、樹木成長、蔓延、爆発は過ぎることができず、ドロップアイテムは跳ね返ります。
    - **見えるフロンティア。** プレイヤー単位のパーティクルカーテンがロック面をマークし、オプションクライアント側バリアブロック、クレジット獲得と要求祝いエフェクト。ワールドは決して修正されません。
    - **`/ch chunks`** ——領土の色分けチャットマップ、次に要求可能、クレジット。
    - **デザイン上安全。** 再ロックチャンクに捕まったプレイヤーは最も近いアンロック箇所に移動、飛行保存、落下ダメージなし。
    - **Level アドオンが必須** ——島レベルが唯一チャンク通貨。

    [Release 1.0.0](https://github.com/BentoBoxWorld/ChunkBlock/releases/tag/1.0.0)

!!! warning "バージョン1.0.1の新機能——フラグIDとデフォルトコマンド変更"
    **リリース：** 2026-07-30

    1.0.0に対して報告されたすべてのバグを修正するパッチリリース、他のゲームモードをChunkBlockの隣で実行するときのみ現れる2つの互換性問題。

    - 🐛 **ボーダー近くの採掘はもうクレームメッセージをスパムしません。** クレーム検出は実際にクリックしたブロックを無視し、壁を通過したため、壁から数ブロック離れたジェネレーターを採掘する通知*「このチャンクをクレームするにはN以上のレベルクレジットが必要」*スイングのたびに。クレームは実際のボーダーに対する本物の目標のみでトリガー、失敗フィードバックはレート制限されます。[#14](https://github.com/BentoBoxWorld/ChunkBlock/issues/14)を修正。
    - 🐛 **リスポーンはもはや見知らぬ島でプレイヤーを置き去りできません。** ロックされたチャンク内の古い、または放棄された島でのリスポーン着地は、プレイヤーを*その島内*で再配置、着地ブロック生成。その島に属さないプレイヤーは代わりに独自の島ホームに送られます。[#13](https://github.com/BentoBoxWorld/ChunkBlock/issues/13)を修正。
    - 🔡 **フェーズGUIはsetcount権限を尊重。** *「クリックして変更」*はもう`chunkblock.island.setcount`なしのプレイヤーに提供されず、GUIタイトルはChunkBlockフェーズと言う。[#11](https://github.com/BentoBoxWorld/ChunkBlock/issues/11)を修正。
    - 🔺 ⚙️ **独自フラグID、AOneBlockとの衝突なし。** ボスバー、アクションバー、スタート安全フラグは`CHUNKBLOCK_BOSSBAR`、`CHUNKBLOCK_ACTIONBAR`、`CHUNKBLOCK_START_SAFETY`。AOneBlockのIDを以前共有し、BentoBoxは重複フラグ登録を拒否——両者を実行するサーバーでは、どのアドオンが2番目にロードされたとしても、黙ってフラグが失われます。
    - 🔺 ⚙️ **デフォルトコマンドは`/cb`から`/ch`に変更。** CaveBlockは既に`/cb`と`/cbadmin`を使用するため、デフォルトは`ch chunkblock`（プレイヤー）と`chadmin chunkblockadmin cha`（管理者）。既存のサーバーは`config.yml`内のいかなるエイリアスでも保持；新規インストールだけが新しいデフォルトを取得します。
    - **Levelが見つからないとき、きれいなシャットダウン。** ChunkBlockは今、明確なメッセージで自分自身を無効にする代わりに、左半登録リスナーがすべての結合と移動でスパムエラーを残します。

    🔺 **アップグレード後：** ボスバー、アクションバー、またはスタート安全ワールド設定をデフォルトから変更した場合、1回設定を再適用してください——古い`ONEBLOCK_*` / `START_SAFETY`値はもう読まれません。

    🔡 **ロケールノート：** キーがリネーム（`protection.flags.CHUNKBLOCK_*`、フェーズGUIタイトル）。カスタマイズされたロケールファイルを再生成または更新。

    **互換性：** BentoBox API 3.13.0+、Minecraft 1.21+、Java 21。

    [Release 1.0.1](https://github.com/BentoBoxWorld/ChunkBlock/releases/tag/1.0.1)
