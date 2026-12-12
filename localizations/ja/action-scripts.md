---
title: アクションスクリプト
description: アクションスクリプトでボタンやメニューに動作を設定できます。FancyMenuで使えるすべてのアクションを紹介します。
sourceBlobSha: 24255726eadbcdd8e9426c58a78c97a6f94626ce
---

# アクションスクリプト

アクションスクリプトは、ボタンのクリックやメニューの表示など、何かが起きたときにFancyMenuが実行する処理の一覧です。処理には、メニューを開く、サーバーに参加する、メッセージを表示する、サウンドを再生するなど、さまざまなものがあります。IFやWHILEなどのステートメントを使うと、実行するアクションやその回数を制御できます。

> [!CAUTION]
> アクションスクリプトは、ファイルの変更、サーバーへの接続、リンクの表示、コマンドの実行を行うことがあります。信頼できるレイアウトのスクリプトだけを使用してください。

<img width="800" alt="レイアウトエディターでボタンのアクションスクリプトを作成する様子：Edit Action Script、Show Toastを選択するアクション選択画面、トーストのタイトルとメッセージ" src="https://raw.githubusercontent.com/Keksuccino/docs_fancymenu/refs/heads/wiki-2026/assets/action_script_make.gif?raw=true">

# アクションスクリプトの作成

1. レイアウトエディターでボタンを右クリックし、**Edit Action Script**をクリックします。
2. `A`キーを押してアクション選択画面を開きます。
3. アクションを検索してクリックし、**Next Step**をクリックします。
4. 表示されたウィンドウでアクションを設定し、**Done**をクリックします。設定項目のないアクションは、選択画面で**Done**をクリックするだけです。
5. スクリプトエディターで**Done**をクリックし、レイアウトを保存します。

エディターを閉じた状態では、ボタンをクリックするとスクリプトが実行されます。

<img width="800" alt="タイトル画面でWhat's New?ボタンをクリックすると、アップデートのタイトルとメッセージを含むトーストが表示される" src="https://raw.githubusercontent.com/Keksuccino/docs_fancymenu/refs/heads/wiki-2026/assets/action_script_use.gif?raw=true">

> [!TIP]
> スクリプト領域を右クリックし、**Add Action**を開くと、すべてのアクションが表示されます。一覧内のアクションを右クリックするとお気に入りに登録でき、一覧の上部に表示されます。

# アクションスクリプトを使える場所

| 場所 | 実行されるタイミング | 編集場所 |
|---|---|---|
| [ボタン](/elements#button) | ボタンがクリックされたとき。 | ボタンを右クリック -> **Edit Action Script** |
| [スライダー](/elements#slider) | スライダーの値が変わったとき。`$$value`には新しい値が入ります。 | スライダーを右クリック -> **Edit Action Script** |
| [チェックボックス](/elements#checkbox) | チェックボックスがオンまたはオフになったとき。`$$value`には新しい状態（`true`または`false`）が入ります。 | チェックボックスを右クリック -> **Edit Action Script** |
| [ティッカー](/elements#ticker) | **Tick Mode**の設定に応じて、繰り返し、ゲームセッションごとに一度、またはメニューの読み込み時に一度実行されます。 | ティッカーを右クリック -> **Edit Action Script** |
| メニューを開くとき | レイアウトのメニューが開いたとき。 | エディターの背景を右クリック -> **Edit 'Open Screen' Action Script** |
| メニューを閉じるとき | レイアウトのメニューが閉じたとき。 | エディターの背景を右クリック -> **Edit 'Close Screen' Action Script** |
| [リスナー](/listeners) | キー入力やチャットメッセージなど、イベントが発生したとき。 | **メニューバー -> Customization -> Manage Listeners** |
| [スケジューラー](/schedulers) | タイマーに従って、メニューが開いていないときも実行されます。 | **メニューバー -> Customization -> Manage Schedulers** |

メニューを開くときと閉じるときのスクリプトは、エディターの**Layout -> Layout Properties**メニューからも編集できます。

# スクリプトエディター

- アクションは上から下へ順に実行されます。ステートメントやフォルダーの中の項目は、その下にインデントされて表示されます。
- 新しい項目は選択中の項目の下に追加されます。ステートメントやフォルダーを選択している場合は、その先頭に追加されます。
- 値をダブルクリックすると、一覧上で直接編集できます。短い概要が表示されている値は、ダブルクリックすると設定ウィンドウが開きます。
- 項目をドラッグして移動できます。IFチェーン、ループ、フォルダーは、前にある小さな切り替えボタンで折りたためます。折りたたみは表示だけを変更します。
- 右側のバーはスクリプト全体のマップです。クリックすると、その場所に移動できます。
- スクリプト領域を右クリックすると、ステートメントの追加や**Export Action Script for AI**など、その他の操作を行えます（[AI向けのエクスポート](/export-for-ai)を参照）。
- **Cancel**をクリックするかウィンドウを閉じると、変更は破棄されます。変更がある場合は、確認メッセージが表示されます。

## ショートカット

macOSでは`Ctrl`の代わりに`Cmd`を使います。

| ショートカット | 動作 |
|---|---|
| `A` | アクション選択画面を開きます。 |
| `Enter` | 選択中の項目を編集します。 |
| `Delete` | 選択中の項目を削除します。 |
| `Up` / `Down` | 1つ上または下の項目を選択します。 |
| `Shift + Up` / `Shift + Down` | 選択中の項目を上または下に移動します。 |
| `Ctrl + C` / `Ctrl + V` | アクションをコピーして貼り付けます。ステートメントやブロックはコピーできません。 |
| `Ctrl + Z` | 操作を元に戻します。 |
| `Ctrl + Y`または`Ctrl + Shift + Z` | 操作をやり直します。 |
| `Ctrl + S` | **Done**と同様にスクリプトを保存し、エディターを閉じます。 |

# ステートメント

ステートメントを使うと、実行するアクションやその回数を制御できます。スクリプト領域を右クリックして追加します。

## If、Else-If、Else

**Add IF Statement**では[条件](/conditions)を指定します。IFの中にあるアクションは、条件を満たした場合にのみ実行されます。

IFを右クリックすると、チェーンに追加できます。

- **Append ELSE-IF Statement**：直前のIFが実行されなかった場合に、独自の条件を確認します。
- **Append ELSE Statement**：チェーン内のそれより前にあるものがどれも実行されなかった場合に実行します。

たとえば、**Is Layout Enabled**を条件にしたIFを使うと、冬のレイアウトが有効な間だけトーストを表示し、そうでない場合はELSEでサウンドを再生できます。

## Whileループ

**Add WHILE Loop**は、[条件](/conditions)を満たしている間、ループ内のアクションを繰り返し実行します。

実行は3秒後に必ず停止するため、無限ループでゲームがフリーズすることはありません。タイマーとしては使えません。後で処理を実行したり、繰り返したりする場合は、[Execute Later](#execute-later)、[ティッカー](/elements#ticker)、または[スケジューラー](/schedulers)を使用してください。

## For Eachループ

**Add FOR EACH Loop**は、[リスト変数](/variables#text-and-list-variables)の各項目について、先頭から末尾まで一度ずつアクションを実行します。

- `$$list_entry`には現在の項目が、`$$list_index`にはそのインデックスが入ります。先頭の項目のインデックスは0です。
- どちらも、ループ内のアクションの値や条件で使用できます。
- リスト名は`$$`を付けずに、`quest_log`のように入力します。名前にはプレースホルダーも使えます。
- ループ開始時にリストを読み込むため、ループ内のアクションでリストを安全に変更できます。
- WHILEループと同様に、実行は3秒後に停止します。

例については、[リストの走査](/variables#going-through-a-list)を参照してください。

# ブロック

ブロックを使うと、アクションを実行するタイミングを変えたり、スクリプトを整理したりできます。スクリプト領域を右クリックして追加します。

## Delay Gate

**Add DELAY GATE Block**は、アクションの実行を指定した時間（ミリ秒単位）だけ遅らせます（`1000`は1秒です）。

- スクリプトが初めてゲートに到達すると、タイマーが開始され、ゲート内のアクションはスキップされます。スクリプトの残りの部分はすぐに実行されます。
- 指定時間が経過する前にスクリプトが再びゲートに到達した場合も、アクションはスキップされます。
- その後は、スクリプトがゲートに到達するたびにアクションが実行されます。
- 要素のスクリプトでは、メニューを再度開いたとき、またはサイズを変更したときにタイマーがリセットされます。

メニューを開いてから数秒後に何かを表示するなど、[ティッカー](/elements#ticker)で使うのに便利です。単独でアクションを実行することはありません。そうしたい場合はExecute Laterを使ってください。

## Execute Later

**Add EXECUTE LATER Block**は、指定した時間（ミリ秒単位）が経過した後に、ブロック内のアクションを一度実行します。スクリプトの残りの部分はすぐに実行されます。

ブロックに到達するたびに、新しいカウントダウンが始まります。ボタンのクリックやメニューの表示など、一度だけ実行されるスクリプトに適しています。

## フォルダー

**Add Folder**は、アクションを名前付きのグループにまとめます。フォルダー内のすべてのアクションを実行します。長いスクリプトを整理するための機能です。名前をダブルクリックすると変更できます。

## コメント

**Add Comment**は、自分用のメモを追加します。実行される処理はありません。ダブルクリックすると編集できます。

# スクリプトの実行方法

- アクションは上から下へ順に実行されます。アクションが失敗するとゲームログにエラーが記録されますが、スクリプトの残りの部分は引き続き実行されます。
- 値のプレースホルダーは、アクションの実行時点での値に置き換えられます。そのため、アクションは、それ以前のアクションによる変更を反映した値を参照します。
- ダウンロード、ZIPファイルの展開、ウェブリクエストはバックグラウンドで完了します。次のアクションは完了を待ちません。完了後にアクションを実行するには、リスナー[**On File Downloaded via Action**](/listeners#on-file-downloaded-via-action)や[**On ZIP Extracted via Action**](/listeners#on-zip-extracted-via-action)、または[**Send HTTP Request**](#send-http-request)のレスポンス変数を使用してください。

# アクションの値

ほとんどのアクションには、サーバーアドレスなどの値が必要です。単純な値はテキストで入力します。設定項目が多いアクションには、専用のウィンドウがあります。

## プレースホルダー

値には、プレイヤー名などの[プレースホルダー](/placeholders)を含められます。アクションの実行時に置き換えられます。

```
/say おかえりなさい、{"placeholder":"playername"}！
```

## $$変数

`$$`に続けて変数名を入力すると、アクションや条件でその変数の値を使えます。変数名の大文字と小文字は区別されます。`$$`で使える変数は2種類あります。

### 独自に作成した変数

**メニューバー -> Customization -> Manage Variables**で作成した変数はすべて、`$$`と変数名を使って参照できます。たとえば、`coins`という変数は、すべてのスクリプトで`$$coins`として使えます。以下の値を指定した**Display In Chat [Client-Side]**アクションでは、プレイヤーの所持コイン数を表示できます。

```
&6コインを$$coins枚持っています！
```

変数の作成や変更については、[変数](/variables)を参照してください。

### スクリプト変数

機能によっては、そのスクリプトで使える独自の変数が用意されています。

- [スライダー](/elements#slider)では、新しい値を表す`$$value`を使えます。
- [チェックボックス](/elements#checkbox)では、新しい状態（`true`または`false`）を表す`$$value`を使えます。
- [For Eachループ](#for-each-loop)では、`$$list_entry`と`$$list_index`を使えます。
- 各[リスナー](/listeners#listener-variables)の説明には、押されたキーなど、そのリスナーが提供する変数が記載されています。

これらの変数は、スクリプトの実行中のみ有効です。スクリプト変数と独自の変数が同じ名前の場合、`$$name`はスクリプト変数を指します。

# すべてのアクション

FancyMenuで使えるすべてのアクションを、機能別に紹介します。

## 画面とメニュー

### 画面またはカスタムGUIを開く

**Identifier:** `opengui`

ゲームやMODのメニュー、または[カスタムGUI](/custom-guis)を開きます。

**値：**`options_screen`のような[画面識別子](/screen-identifiers)

大文字と小文字は区別されます。一部のMODのメニューはこの方法では開けません。その場合は、メニューを開くボタンに[**Mimic Vanilla/Mod Button**](#mimic-vanillamod-button)を設定してください。

### 画面を閉じる

**Identifier:** `closegui`

開いているメニューを閉じます。ワールドに入っていない場合は、タイトル画面が開きます。

**値：**なし

### 画面を更新

**Identifier:** `update_screen`

ウィンドウのサイズ変更と同様に、開いているメニューを再構築します。GUIスケールやその他のオプションを変更した後などに便利です。

**値：**なし

### 前の画面に戻る

**Identifier:** `back_to_last_screen`

直前に開いていたメニューに戻ります。[カスタムGUI](/custom-guis)の場合は、そのGUIを開く前に表示されていたメニューに戻ります。

**値：**なし

### トーストを表示

**Identifier:** `show_toast`

設定ウィンドウで指定したトースト通知を、画面右上に表示します。

- **Toast Width**：120～320ピクセルの幅。
- **Duration (ms)**：表示時間。1秒（`1000`）から10分まで指定できます。
- **Title**と**Message**：[書式コード](/text-formatting#minecraft-text-formatting)を含むテキスト、またはMinecraftのテキストコンポーネントJSONを指定します。
- **Icon Texture Source**と**Background Texture Source**：任意の[画像](/resources)を指定します。アイコンは20x20ピクセル、背景は高さ32ピクセルでトーストと同じ幅にすると見栄えがよくなります。

### Vanilla/MODのボタンを再現

**Identifier:** `mimicbutton`

プレイヤーがクリックした場合と同じように、ゲームまたはMODのボタンをクリックします。

**値：**`title_screen:mc_titlescreen_options_button`のようなボタンの[ウィジェットロケーター](/widget-locators)

取得するには、エディターでボタンを右クリックし、**Copy Widget Locator**をクリックします。

## レイアウトと要素

### レイアウトの切り替え

**Identifier:** `toggle_layout`

レイアウトが有効なら無効に、無効なら有効にします。

**値：**`winter_title_screen`のような、`.txt`を除いたレイアウト名

### レイアウトを有効にする

**Identifier:** `enable_layout`

レイアウトを有効にします。

**値：**`.txt`を除いたレイアウト名

### レイアウトを無効にする

**Identifier:** `disable_layout`

レイアウトを無効にします。

**値：**`.txt`を除いたレイアウト名

3つのレイアウトアクションはすべて、変更を保存し、開いているメニューをすぐに更新します。レイアウト名の大文字と小文字は区別されます。

### 要素アニメーターの切り替え

**Identifier:** `toggle_element_animator`

[Element Animator](/element-animator)がオフならオンに、オンならオフにします。アニメーションは最初から再生されます。状態は保存されます。

**値：**Element Animatorの識別子

### 要素アニメーターを有効にする

**Identifier:** `enable_element_animator`

[Element Animator](/element-animator)を有効にします。オフだった場合、アニメーションは最初から再生されます。

**値：**Element Animatorの識別子

### 要素アニメーターを無効にする

**Identifier:** `disable_element_animator`

[Element Animator](/element-animator)を無効にし、アニメーションをリセットします。

**値：**Element Animatorの識別子

### 要素アニメーターをリセット

**Identifier:** `reset_element_animator`

[Element Animator](/element-animator)のオン／オフ状態を変更せずに、アニメーションを最初から再生します。

**値：**Element Animatorの識別子

### テキスト入力欄の値を設定

**Identifier:** `set_text_input_field_value`

FancyMenuまたはゲームの[テキスト入力欄](/elements#text-input-field)にテキストを設定します。

**値：**`element_identifier|||text|||force`

`force`を`true`にすると、入力欄がオフ（非アクティブ）の場合もテキストが変更されます。

### 要素をスクロール

**Identifier:** `scroll_scroll_area`

設定ウィンドウで指定した[スクロール可能領域](/scrollable-areas)または[テキスト](/elements#text)要素をスクロールします。

- **Identifier of the Element to Scroll**：スクロールする領域またはテキストの識別子。
- **Scroll To**：
  - **Start**または**End**：先頭または末尾。
  - **Position**：ピクセル単位の**Horizontal Position**と**Vertical Position**。値を空欄にすると、その方向の位置は変わりません。
  - **Element**（領域のみ）：**Identifier of the Element to Scroll To**で指定した要素が先頭に来るまでスクロールします。
  - **Line Number**（テキストのみ）：最初の行は`1`です。
  - **Line with Text**（テキストのみ）：**Text in the Line**を含む最初の行に移動します。大文字と小文字は区別されません。
- **Glide There**：ジャンプせずに滑らかにスクロールします。要素のスムーズスクロールを有効にする必要があります。

指定した要素がない場合は何も起こりません。

## オーディオとビデオ

### 次のトラック

**Identifier:** `audio_next_track`

[Audio要素](/elements#audio)の次のトラックに移動します。

**値：**`menu_music`のようなAudio要素の識別子

### 前のトラック

**Identifier:** `audio_previous_track`

[Audio要素](/elements#audio)の前のトラックに戻ります。

**値：**Audio要素の識別子

### トラックの音量を設定

**Identifier:** `set_audio_element_volume`

[Audio要素](/elements#audio)の音量を、`0.0`（0%）から`1.0`（100%）の範囲で設定します。

**値：**`element_identifier:volume`。例：`menu_music:0.5`

### トラックの再生／一時停止を切り替え

**Identifier:** `audio_toggle_play`

再生中の[Audio要素](/elements#audio)を一時停止し、一時停止中なら再生します。

**値：**Audio要素の識別子

### オーディオを再生

**Identifier:** `play_audio`

設定ウィンドウで指定したオーディオファイルを一度再生します。**Audio Source**、**Sound Channel**、**Base Volume**（最大100%）を設定します。

- FancyMenuは、オーディオの読み込みを最大10秒間待ちます。
- バックグラウンドで実行される（非同期の）[ティッカー](/elements#ticker)では動作しません。その場合、FancyMenuはエラーを表示します。

このアクションで再生したオーディオは、[**Stop All Action Audios**](#stop-all-action-audios)で停止できます。

### アクションで再生したすべてのオーディオを停止

**Identifier:** `stop_all_action_audios`

[**Play Audio**](#play-audio)で再生したオーディオをすべて停止します。Audio要素、メニューサウンド、ボタンサウンドの再生は続きます。

**値：**なし

### ビデオ要素の音量を設定

**Identifier:** `set_video_element_volume`

[Video要素](/video)の音量を、`0.0`（0%）から`1.0`（100%）の範囲で設定します。

**値：**`video_element_identifier:volume`

### ビデオ要素の再生位置を設定

**Identifier:** `set_video_element_play_time`

[Video要素](/video)の再生位置をミリ秒単位で指定して移動します。

**値：**`video_element_identifier:time_in_ms`。例：`intro_video:30000`

### ビデオ要素の一時停止を切り替え

**Identifier:** `toggle_video_element_pause_state`

再生中の[Video要素](/video)を一時停止し、一時停止中なら再生します。

**値：**Video要素の識別子

### ビデオ背景の音量を設定

**Identifier:** `set_video_menu_background_volume`

[ビデオメニュー背景](/video)の音量を、`0.0`（0%）から`1.0`（100%）の範囲で設定します。

**値：**`background_identifier:volume`

> [!NOTE]
> メニュー背景の識別子を取得するには、エディターの背景を右クリックし、**Copy Background Identifier**をクリックします。

### ビデオ背景の再生位置を設定

**Identifier:** `set_video_menu_background_play_time`

[ビデオメニュー背景](/video)の再生位置をミリ秒単位で指定して移動します。

**値：**`background_identifier:time_in_ms`

### ビデオ背景の一時停止を切り替え

**Identifier:** `toggle_video_menu_background_pause_state`

再生中の[ビデオメニュー背景](/video)を一時停止し、一時停止中なら再生します。

**値：**メニュー背景の識別子

## ワールドとサーバー

### サーバーに参加

**Identifier:** `joinserver`

Minecraftサーバーに接続します。

**値：**`play.example.net`のような`address`または`address:port`

ポートを指定しない場合は`25565`が使われます。ワールドまたはサーバーに接続中はエラーが表示されます。サーバーリストにないサーバーはリストに追加されます。

### ワールドに入る

**Identifier:** `loadworld`

シングルプレイヤーのワールドを読み込みます。

**値：**`saves`内のワールドフォルダー名。例：`Survival Island`

指定したワールドがない場合は何も起こりません。ワールドまたはサーバーに接続中はエラーが表示されます。

### 最後にプレイしたワールド／サーバーに入る

**Identifier:** `join_last_world`

プレイヤーが最後にプレイしたワールドを読み込むか、最後に接続したサーバーに参加します。

**値：**なし

ワールドまたはサーバーに接続中はエラーが表示されます。サーバーリストにないサーバーはリストに追加されます。

### ワールドまたはサーバーから退出

**Identifier:** `disconnect_server_or_world`

ワールドまたはサーバーから退出し、メニューを開きます。

**値：**`title_screen`のような、開くメニューの[画面識別子](/screen-identifiers)

ワールドに入っているときのみ動作します。[カスタムGUI](/custom-guis)も使えます。指定したメニューを開けない場合は、タイトル画面が開きます。

## チャットとコマンド

### チャットメッセージ／コマンドを送信

**Identifier:** `sendmessage`

プレイヤーが入力した場合と同じように、チャットメッセージを送信するかコマンドを実行します。

**値：**メッセージ、または`/spawn`のように`/`で始まるコマンド

### 統合サーバーとしてコマンドを実行

**Identifier:** `execute_command_as_integrated_server`

シングルプレイヤーで、プレイヤーの権限やチート設定に関係なく、サーバーとしてコマンドを実行します。

**値：**`/give @p minecraft:diamond 1`のようなコマンド

> [!WARNING]
> ワールドをLANに公開していないシングルプレイヤーでのみ動作します。それ以外では何も起こりません。

### チャットに貼り付け

**Identifier:** `paste_to_chat`

ワールドに入っているとき、チャット入力欄にテキストを入力します。チャットが開いていなければ、テキストを入力した状態で開きます。

**値：**`true:text`は入力済みのテキストに追加し、`false:text`は置き換えます。

### チャットに表示［クライアント側］

**Identifier:** `display_in_chat_client_side`

このプレイヤーにだけ見えるチャットメッセージを表示します。サーバーには送信されません。

**値：**`&aWelcome back!`のような、[書式コード](/text-formatting#minecraft-text-formatting)を含むテキスト、またはMinecraftのテキストコンポーネントJSON

ワールドに入っていない場合は何も起こりません。

## 変数とリスト

### 変数の値を設定（FM Variable）

**Identifier:** `set_variable`

[変数](/variables)の値を設定します。

**値：**`variable_name:value`。例：`coins:100`

- 名前と値を区切るのは、最初の`:`だけです。
- [リスト変数](/variables#text-and-list-variables)はリストとして保持されます。`["a","b"]`のようなJSON配列は各項目に変換され、それ以外のテキストは1つの項目になり、空のテキストを設定するとリストは空になります。

### 変数を削除（FM Variable）

**Identifier:** `delete_variable`

[変数](/variables)を完全に削除します。他の変数には影響しません。値を空にするだけなら、[**変数の値を設定（FM Variable）**](#変数の値を設定-fm-variable)を使ってください。

**値：**変数名

### すべての変数を消去（FM Variable）

**Identifier:** `clear_variables`

テキスト変数とリスト変数を含む、すべての[変数](/variables)を削除します。

**値：**なし

### リストに追加（FM Variable）

**Identifier:** `add_to_list`

[リスト変数](/variables#list-actions)に項目を追加します。

- **List Variable**：リスト名。同じ名前の変数がまだない場合、アクションがリストを作成します。
- **New Entry**：追加する項目のテキスト。
- **Index (Optional)**：項目を追加する位置。空欄の場合は末尾に追加され、それ以降の項目は1つ後ろに移動します。
- **Skip If Already in List**：同じテキストの項目がすでにリストにある場合は追加しません。**Ignore Case**を有効にすると、`Apple`と`apple`を同じものとして扱います。

### リストの項目を設定（FM Variable）

**Identifier:** `set_list_entry`

[リスト変数](/variables#list-actions)の**Index**で指定した項目を、**New Value**で置き換えます。指定した位置に項目がない場合は何も起こりません。

### リストから削除（FM Variable）

**Identifier:** `remove_from_list`

[リスト変数](/variables#list-actions)から項目を削除します。**Remove**で削除方法を選びます。

- **Entry at Index**：指定したインデックスの項目を削除します。
- **First Match**：**Value to Remove**と完全に一致する最初の項目を削除します。
- **All Matches**：一致する項目をすべて削除します。

**Ignore Case**を有効にすると、`Apple`と`apple`を同じものとして扱います。

### リストを消去（FM Variable）

**Identifier:** `clear_list`

[リスト変数](/variables#list-actions)の項目をすべて削除します。空のリストはそのまま残ります。

### リストを設定（FM Variable）

**Identifier:** `set_list`

[リスト変数](/variables#list-actions)のすべての項目を置き換えます。**Entries From**で項目の取得方法を選びます。

- **Split Text**：**Text to Split**を、`,`などの**Separator**で分割します。区切り文字を空にすると、改行で分割されます。**Trim Entries**は各項目の前後の空白を削除し、**Skip Empty Entries**は空の項目を除外します。
- **JSON Array**：`["Diamonds","Emeralds"]`のような配列の各項目を使います。別のリストをコピーするには`$$other_list`と入力します。それ以外のテキストは1つの項目になり、空のテキストを指定するとリストは空になります。

ウィンドウには項目のプレビューが表示されます。

### リストを並べ替え（FM Variable）

**Identifier:** `arrange_list`

[リスト変数](/variables#list-actions)の項目の順序を変更します。**Arrangement**で操作を選びます。

- **Sort A–Z**と**Sort Z–A**：アルファベット順に並べ替えます。
- **Numbers, Smallest First**と**Numbers, Biggest First**：数値順に並べ替えます。数値以外の項目は末尾に移動します。
- **Reverse Order**：末尾の項目を先頭にします。
- **Shuffle**：ランダムな順序に並べ替えます。
- **Remove Duplicates**：各値のうち最初の項目だけを残します。

すべてのリストアクションでは、先頭の項目のインデックスは`0`で、`-1`は末尾の項目を表します。リスト名にはプレースホルダーを含められます。先頭に`$$`を付けると、その変数の値をリスト名として使用します。値が設定されているテキスト変数はそのまま残り、アクションはゲームログに警告を書き込みます。

## ウェブとネットワーク

### ブラウザーでURLを開く

**Identifier:** `openlink`

確認なしで、既定のブラウザーでウェブサイトを開くか、既定のメールアプリで新規メールを作成します。

**値：**`https://discord.gg/example`のようなリンク

- ウェブサイトのリンクは`https://`または`http://`で始めます。
- メールリンクは`mailto:`で始めます。`to`、`cc`、`bcc`、`subject`、`body`を設定できます。例：`mailto:feedback@example.com?subject=Modpack%20Feedback`。`%20`はスペースを表します。

信頼できるリンクだけを使用してください。

### HTTPリクエストを送信

**Identifier:** `send_http_request`

ウェブリクエストをバックグラウンドで送信します。応答をゲームログに書き込んだり、変数に保存したりできます。

| 設定 | 動作 |
|---|---|
| URL | HTTPまたはHTTPSのアドレス。 |
| Method | `GET`、`POST`、`PUT`、`DELETE`、`PATCH`、`HEAD`、`OPTIONS`のいずれか。 |
| Body | 送信するデータ。`GET`と`HEAD`では送信されません。 |
| Content type | `application/json`のような、本文の`Content-Type`。 |
| Timeout | 接続や応答を待つ時間（秒）。 |
| Log response | 応答をゲームログに書き込みます。 |
| Response variable | 応答が届いたとき、この変数に保存します。 |
| Single-line response | 保存する前に、応答から改行を削除します。 |
| Authentication | 認証なし、Basic、Bearer、APIキーのいずれか。 |
| Headers | 追加のリクエストヘッダー。 |

次のアクションは応答を待ちません。エラー応答もログに記録され、変数に保存されます。アクションにパスワードやアクセストークンを入力しないでください。レイアウトを持っている人なら誰でも確認できます。

### FMデータをサーバーに送信

**Identifier:** `send_fm_data_to_server`

FancyMenuが必要なサーバーに[FM Data](/fm-data)を送信します。

**値：**`data_identifier||data`

### リモートサーバーに接続

**Identifier:** `connect_to_remote_server`

リモートサーバーに接続します。すでに接続が開いている場合は、その接続を使用します。

**値：**`wss://example.com/ws`のようなサーバーアドレス

使用できるアドレスについては、[リモートサーバー通信](/remote-server-communication#url-modes)を参照してください。

### リモートサーバーにデータを送信

**Identifier:** `send_data_to_remote_server`

リモートサーバーにテキストを送信します。必要に応じて、先に接続します。

**値：**`server_address||data`

### リモートサーバー接続を閉じる

**Identifier:** `close_remote_server_connection`

1つのリモートサーバー接続を閉じます。

**値：**接続のリクエストID。通常は[**On Remote Server Connected**](/listeners#on-remote-server-connected)の`$$request_id`を使います。

### すべてのリモートサーバー接続を閉じる

**Identifier:** `close_all_remote_server_connections`

FancyMenuが開いたリモートサーバー接続をすべて閉じます。

**値：**なし

## ファイル

ファイルアクションは、ゲームフォルダー（インスタンスフォルダー）内でのみ動作します。`.minecraft/`で始まるパスは、既定の`.minecraft`フォルダーを使います。これは別のフォルダーの場合があります。

プレイヤーのコンピューターを安全に保つため、次の制限があります。

- ファイルアクションで作成できるのは、設定、画像、オーディオ、テキストなどのデータファイルのみです。
- `mods`フォルダー内では、ファイルアクションでできるのはファイル名の変更だけです。
- ランチャーやMinecraft本体のファイルは読み取れますが、変更できません。
- ランチャーやMODローダーの一部のフォルダーにはアクセスできません。

FancyMenuが何かをブロックすると、ブロックされた操作とその理由がプレイヤーに警告として表示されます。

### ゲームフォルダーにファイルを作成

**Identifier:** `create_file_in_game_dir`

空のファイルを作成します。必要なフォルダーがない場合は、それらも作成されます。既存のファイルは変更されません。

**値：**`config/mymodpack/first_start.txt`のようなファイルのパス

### ゲームフォルダー内のファイル／フォルダーを削除

**Identifier:** `delete_file_in_game_dir`

ファイル、または中身を含めたフォルダーを削除します。

**値：**`config/mymodpack/cache.txt`のようなパス

`config/downloads/*`のように末尾に`*`を付けると、指定フォルダー直下のファイルをすべて削除します。フォルダー自体と、その中にあるフォルダーは残ります。

### ゲームフォルダー内のファイル／フォルダーをコピー

**Identifier:** `copy_file_in_game_dir`

ファイル、または中身を含めたフォルダーをコピーします。

**値：**`source||destination`。例：`config/presets/default.json||config/mymod/settings.json`

- コピー元の末尾に`*`を付けると、`config/presets/*||config/mymod/`のように指定フォルダー直下のファイルをすべてコピーします。フォルダーはコピーされません。この場合、コピー先はフォルダーとなり、必要に応じて作成されます。
- 既存のファイルは上書きされません。コピー先がすでに存在する場合、アクションは失敗します。

### ゲームフォルダー内のファイル／フォルダーを移動

**Identifier:** `move_file_in_game_dir`

ファイル、または中身を含めたフォルダーを移動します。

**値：**`source||destination`

コピー元の末尾に付ける`*`は、[**ゲームフォルダー内のファイル／フォルダーをコピー**](#ゲームフォルダー内のファイルフォルダーをコピー)と同じように動作します。既存のファイルは上書きされません。

### ゲームフォルダー内のファイル／フォルダー名を変更

**Identifier:** `rename_file_in_game_dir`

ファイルまたはフォルダーの名前を変更します。新しい名前がすでに存在する場合は失敗します。

**値：**`path||new_name`。例：`config/mymod/old_name.txt||new_name.txt`

MODを無効にするには、ファイル名の末尾に`.disabled`を追加します。

```
mods/examplemod-1.0.jar||examplemod-1.0.jar.disabled
```

### ゲームフォルダーにファイルをダウンロード

**Identifier:** `download_file_to_game_dir`

ファイルをフォルダーにバックグラウンドでダウンロードします。

**値：**`url||target_folder`。例：`https://example.com/pack.zip||downloads`

- 2つ目の値にはファイル名ではなくフォルダーを指定します。FancyMenuはダウンロード情報またはリンクからファイル名を取得します。
- 同じ名前のファイルがある場合は上書きされます。
- ダウンロードが完了または失敗すると、[**On File Downloaded via Action**](/listeners#on-file-downloaded-via-action)が実行されます。成功した場合、`$$target_file_path`には保存先のファイルパスが入ります。

### ゲームフォルダー内のZIPファイルを展開

**Identifier:** `extract_zip_file_in_game_dir`

ZIPファイルをフォルダーにバックグラウンドで展開します。

**値：**`zip_path||target_folder`。例：`downloads/pack.zip||resourcepacks/MyPack`

同じ名前のファイルは置き換えられます。ZIPファイルと同じ名前の追加フォルダーは作成されません。展開が終わると[**On ZIP Extracted via Action**](/listeners#on-zip-extracted-via-action)が実行されます。信頼できるZIPファイルだけを展開してください。

### ゲームフォルダー内のファイル／フォルダーを開く

**Identifier:** `open_file_folder_in_game_dir`

フォルダーをファイルマネージャーで開くか、ファイルをシステムの既定のアプリで開きます。

**値：**`screenshots`のようなパス

フォルダーのほか、次の種類のファイルを開けます。

| 種類 | 拡張子 |
|---|---|
| 画像 | `png`、`apng`、`jpg`、`jpeg`、`jpe`、`jfif`、`gif`、`bmp`、`webp`、`tif`、`tiff`、`ico`、`avif`、`heic`、`heif`、`tga` |
| オーディオ | `mp3`、`ogg`、`oga`、`opus`、`wav`、`flac`、`m4a`、`aac`、`aif`、`aiff`、`mid`、`midi` |
| ビデオ | `mp4`、`m4v`、`webm`、`mkv`、`mov`、`avi`、`ogv`、`mpg`、`mpeg` |
| テキストと設定ファイル | `txt`、`log`、`json`、`json5`、`jsonc`、`md`、`toml`、`yml`、`yaml`、`properties`、`cfg`、`conf`、`ini`、`mcmeta`、`lang`、`snbt`、`mcfunction`、`fsh`、`vsh`、`glsl` |

ファイルを開いてから10秒間は、ファイルアクションで開いたファイルやそのファイルがあるフォルダーを変更、移動、削除できません。

### ゲームフォルダー内のファイルに書き込む

**Identifier:** `write_file_in_game_dir`

ファイルにテキストを書き込みます。必要に応じてファイルとフォルダーが作成されます。

**値：**`path|||text|||append`。例：`config/mymodpack/log.txt|||サーバーに参加しました\n|||true`

`\n`は改行を表します。`append`を`true`にするとファイル末尾にテキストを追加し、`false`にすると既存の内容を置き換えます。

### システムからファイルを選択

**Identifier:** `select_file_to_game_dir`

システムのファイル選択画面を開き、選択したファイルをゲームフォルダーにコピーします。

**値：**`target_path|||filter_name|||extensions|||overwrite`。例：`config/fancymenu/assets/background.png|||Images|||png;jpg|||true`

- `target_path`は、ファイル名を含むコピー先の完全なパスです。
- 拡張子は`;`または`,`で区切ります。拡張子を指定しない場合は、すべてのファイルを選択できます。
- `overwrite`を`false`にすると、ファイルがすでに存在する場合にアクションは失敗します。

ファイルのコピー、選択画面のキャンセル、またはエラーが発生したときに、[**On File Selected**](/listeners#on-file-selected)が実行されます。

## ゲームとFancyMenu

### Minecraftを終了

**Identifier:** `quitgame`

ゲームを終了します。

**値：**なし

### Minecraftの設定を変更

**Identifier:** `edit_minecraft_option`

描画距離やGUIスケールなど、Minecraftの設定を変更します。

**値：**`option_name:value`。例：`renderDistance:12`

設定名については、[Minecraftのオプション](/minecraft-options)を参照してください。

### キーバインドを再現

**Identifier:** `mimic_keybind`

ジャンプやスニークなどのMinecraftのキーバインドを押します。キーを押し続けることもできます。

**値：**`keybind|||hold|||duration_ms`。例：`key.jump|||false|||1000`

| 項目 | 内容 |
|---|---|
| `keybind` | `key.jump`や`key.sneak`のようなキーバインドID。 |
| `hold` | `true`にするとキーを押し続け、`false`にすると一度だけ押します。 |
| `duration_ms` | キーを押し続ける時間（ミリ秒）。省略時は`1000`です。 |

### リソースパックを管理

**Identifier:** `manage_resource_pack`

設定ウィンドウで指定したリソースパックを有効または無効にします。

- **Target Resource Pack**：リソースパック画面に表示されるパック名。大文字と小文字は区別されません。
- **Action Mode**：**Enable**、**Disable**、**Toggle**のいずれか。
- **Reload Resources**：変更直後にリソースパックを再読み込みします。後で[**Reload Resource Packs**](#リソースパックを再読み込み)などを使って再読み込みする場合は、オフにしてください。

ゲームの動作に必要なパックは無効にできません。

### リソースパックを再読み込み

**Identifier:** `reload_resource_packs`

`F3 + T`と同様にリソースパックを再読み込みします。再読み込み後の5秒間は、連続して再読み込みされないよう、このアクションは何も行いません。

**値：**なし

### FancyMenuを再読み込み

**Identifier:** `reloadmenu`

レイアウト、[カスタムGUI](/custom-guis)、[パノラマ](/panoramas)、[スライドショー](/slideshows)、FancyMenuの設定とファイルを再読み込みします。リソースパックは再読み込みされません。

**値：**なし

> [!WARNING]
> 再読み込みには少し時間がかかります。ボタンで使用し、[ティッカー](/elements#ticker)や頻繁に実行される[リスナー](/listeners)では使用しないでください。

### スケジューラーを開始

**Identifier:** `start_scheduler`

[スケジューラー](/schedulers)を開始します。

**値：**スケジューラーの識別子

### スケジューラーを停止

**Identifier:** `stop_scheduler`

[スケジューラー](/schedulers)を停止します。

**値：**スケジューラーの識別子

### テキストをクリップボードにコピー

**Identifier:** `copytoclipboard`

テキストをクリップボードにコピーします。

**値：**`play.example.net`のようなテキスト

### ゲームログに出力

**Identifier:** `print_to_log`

ゲームログに1行を書き込みます。スクリプトの動作確認に便利です。

**値：**テキスト
