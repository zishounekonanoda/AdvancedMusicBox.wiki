# インストール
AdvancedMusicBox を導入するには、まず以下のリンクから NoteBlockAPI をダウンロードし、plugins フォルダに配置してください。  
https://www.spigotmc.org/resources/noteblockapi.19287/

次に AdvancedMusicBox.jar を plugins フォルダに入れます。サーバーを初めて起動すると、config.yml と songs フォルダが生成されます。

2オクターブを超える楽曲を正確に再生するには、以下のリソースパック（instruments.zip または instruments.mcpack）をサーバーサイドに必ず導入してください。GeyserMCを使用している場合はmcpack(統合版)のものも必要です。設定方法は各自調べてください。
  
https://github.com/koca2000/NoteBlockAPI  
導入後、config.yml の `enable10octave: true` を有効にしてください。

# 設定
config.yml では、動作や表示に関する幅広い設定を英日併記で調整できます。

主な設定項目：
- lang — サーバー全体の言語（en/ja）
- speakerRadius — スピーカー再生範囲
- jukeboxRadius — ジュークボックス再生範囲
- autoDestroy — 聞き手がいない場合に自動停止
- hearPermissionsCheck — musicbox.hear が必要かどうか
- enable10octave — 拡張オクターブを有効化
- bossbar.* — ボスバー表示設定
- economy.* — ショップ価格設定
- bStats — メトリクス
- printNewInstrument — デバッグ出力

2 オクターブを超える楽曲を正確に再生するには、リソースパックと enable10octave が必須です。未導入の場合、高音・低音がバニラ範囲に丸められ、不自然に聞こえます。

# コマンドと権限
## プレイヤーコマンド
- /musicbox — 再生 GUI を開く  
- /musicbox give — ディスク選択画面を開く

## 管理者コマンド
- /musicbox shop — 設定価格でディスクを購入  
- /musicbox playlist — プレイリストの作成・確認  
- /musicbox play — 指定曲を再生  
- /musicbox reload — 設定ファイルを再読込  
- /musicbox silent — 他プレイヤーの音楽を聞こえなくする  
- /musicbox shutup — 他プレイヤーの音楽をミュート  
- /musicbox give_single — 単一ディスクを入手  
- /musicbox give — ディスクを入手

## 権限一覧
- musicbox.speaker
- musicbox.hear
- musicbox.give
- musicbox.shop
- musicbox.give_single
- musicbox.use
- musicbox.admin
- musicbox.* （全権限）

# 機能と使い方
カスタム NBT ディスクを入手してジュークボックスに挿入すると、設定された範囲内のプレイヤーに音楽を共有できます。  
ジュークボックスの横にチェストを置くと、その中身がプレイリストとして扱われます。再生中に看板を右クリックすると、曲の切り替えや時間スキップを行える GUI が開きます。ジュークボックスにボタンを設置すれば、物理的な曲送りも可能です。

これらの機能は、通常のサバイバルプレイにも自然になじむよう設計されています。

# トラブルシューティング
- 高音・低音がおかしい  
  仕様です。2 オクターブを超える音はバニラの範囲内に丸められます。正しく再生するには NoteblockAPI のリソースパック導入と `enable10octave` を確認してください。

- 音が聞こえない  
  enable10octave が ON で、リソースパック未導入の可能性があります。サーバー側にリソパを導入し、プレイヤーにも適用してください。

- 動作確認バージョン  
  Spigot/Paper 1.21 ～ 1.21.10 で動作確認済みです。
