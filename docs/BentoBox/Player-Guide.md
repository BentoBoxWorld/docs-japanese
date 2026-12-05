# プレイヤーガイド { #player-guide }

BentoBoxのサーバーは初めて？ここでは島をもらうところから、フレンドを呼ぶ、島を守る、あちこち移動するまで、基本をまとめて紹介するよ。

!!! info "サーバーごとにコマンドが違うよ"
    このページでは、SkyBlock（BSkyBlock）のコマンド`/island`で説明しているよ。ほかのゲームモードは自分用のコマンドを持っていて、たとえばOneBlockは`/ob`、AcidIslandは`/ai`、CaveBlockは`/cave`。遊んでいるサーバーに合わせて読みかえてね。サーバーによっては、一部の機能がオフになっていたり、デフォルトが変わっていたりすることもあるよ。

## まずはここから { #get-started }

**`/island`** って打つだけ！

- まだ島がないなら、島のタイプを選んで（選択肢があるときだけ）、そのまま島へテレポートするよ。
- もう島があるなら、`/island`でいつでもホームに戻れるよ。

これだけでOK！あとはお好みでどうぞ。

## 移動する { #getting-around }

| コマンド | できること |
|---|---|
| `/island` または `/island go` | 自分の島へテレポート |
| `/island sethome` | いま立っている場所をホームにする |
| `/island sethome <name>` | 名前つきのホームを追加する（サーバーで複数ホームがOKなとき） |
| `/island go <name>` | 名前つきのホームへテレポート |
| `/island homes` | ホームの一覧を見る |
| `/island spawn` | ゲームモードのスポーン地点へテレポート |
| `/island info` | いま立っている島の情報を見る |
| `/island near` | 近くにある島の名前を見る |

## フレンドと遊ぶ { #playing-with-friends }

フレンドに島を手伝ってもらう方法は2つあるよ。

**チームに入ってもらう。** チームメンバーとは、ずっと島を共有することになるよ。

1. `/island team invite <name>`で招待する。相手はオンラインじゃないとダメだよ。
2. 相手が`/island team accept`で承認する（ポップアップが出たら**承認**をクリックすればOK）。

やっぱりやめたい？`/island team uninvite <name>`で招待を取り消せるよ。返事がない招待は自動で期限切れになるよ。たいていのサーバーでは1日で切れるよ。

!!! warning "ほかの人の島に入るときは注意！"
    チームの招待を受けると、ふつうは**自分の島がなくなっちゃう**よ。先に確認が出るから安心してね。サーバーの設定によっては、インベントリが空になることもあるよ。

**チームに入らずに手伝ってもらう。** この場合、相手は自分の島をそのまま持っていられるよ。

- `/island team trust <name>`：`/island team untrust <name>`で外すまで、ずっと手伝ってもらえる。
- `/island team coop <name>`：チームのみんながいったんログアウトするまで手伝ってもらえる。

**`/island team`** を開けば、メニューからチームを見たり、プレイヤーを招待したり、ランクを管理したりできるよ。

| コマンド | できること |
|---|---|
| `/island team leave` | チームを抜ける。オーナーは先に島をだれかに譲らないと抜けられないよ |
| `/island team kick <name>` | メンバーを追い出す |
| `/island team promote <name>` | メンバーの権限を上げる |
| `/island team demote <name>` | メンバーの権限を下げる |
| `/island team setowner <name>` | チームのほかのメンバーに島を譲る |

## 島を守る { #keeping-your-island-safe }

島は最初から保護されているよ。遊びに来た人は見て回れるけど、許可しないかぎり、ブロックを壊したり、チェストを開けたり、動物を攻撃したりはできないよ。

**`/island settings`** を開くと、訪問者・coopプレイヤー・信頼したプレイヤー・チームメンバーがそれぞれ何をできるか決められるよ。設定をクリックするたびに、許可するランクが切り替わるよ。

| コマンド | できること |
|---|---|
| `/island settings` | ランクごとにできることを決める |
| `/island lock` | 島をロックして訪問者を入れなくする（もう一回打つとロック解除） |
| `/island expel <name>` | 訪問者を島から追い出す |
| `/island ban <name>` | プレイヤーを島からBANする |
| `/island unban <name>` | BANを解除する |
| `/island banlist` | BANしたプレイヤーの一覧を見る |

なにかができなくて理由がわからないときは、たいていメッセージに何がダメなのか出ているよ。島のオーナーに聞いてみるか、`/island settings`をチェックしてみてね。

## 自分の島 { #your-island }

| コマンド | できること |
|---|---|
| `/island setname <name>` | 島に名前をつける |
| `/island resetname` | 島の名前を消す |
| `/island language` | BentoBoxのメッセージの言語を変える |
| `/island reset` | 新しい島でイチからやり直す。**今の島は消えちゃうよ！** リセットできる回数に制限があるサーバーもあるよ |

## サーバーによってはこんな機能も { #extras-your-server-may-have }

サーバーはアドオンで機能を追加できるよ。よくあるものをいくつか紹介するね。

| コマンド | アドオン | できること |
|---|---|---|
| `/island level` | [Level](../addons/Level/index.md) | 島レベルを計算する |
| `/island top` | [Level](../addons/Level/index.md) | 島ランキングを見る |
| `/island challenges` | [Challenges](../addons/Challenges/index.md) | チャレンジのメニューを開く |
| `/island warps` | [Warps](../addons/Warps/index.md) | プレイヤーのワープ一覧を見る。看板の1行目に`[Welcome]`と書けば自分のワープを追加できるよ |
| `/island bank` | [Bank](../addons/Bank/index.md) | 島のみんなで使える共有の銀行 |
| `/island fly` | [IslandFly](../addons/IslandFly/index.md) | 島の上で空を飛ぶ |

全部のコマンドを見たいときは、`/island help`って打ってみてね。

## 配信・動画について { #streaming }

!!! tip "配信者さん、大歓迎！"
    BentoBoxのゲームモードで遊んでいるところを、どんどん配信してね！配信や動画のリンクを[BentoBoxのDiscord](https://discord.bentobox.world)でシェアしてくれたら、BentoBoxチームが紹介するよ。

**配信ガイドライン**

- 個人でも企業でもOK。事務所所属のVTuberさんも気にせずどうぞ
- 収益化・アーカイブ・切り抜きもOK
- 概要欄に[docs.bentobox.world](https://docs.bentobox.world)へのリンクを入れてくれるとうれしいな

Minecraft自体の配信ルールは[Mojangの利用ガイドライン](https://www.minecraft.net/usage-guidelines)に従ってね。サーバーで遊ぶときは、そのサーバーのルールもチェックしておこう。
