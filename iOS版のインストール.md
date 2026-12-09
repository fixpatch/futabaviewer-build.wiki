# iOS版のインストール

ふたばビューア改の iOS 版は App Store では配布していません。[Releases](https://github.com/fixpatch/futabaviewer-build/releases) にある **未署名の IPA**(`FutabaViewer-iOS-<版>.ipa`)を、自分の Apple アカウントで署名して入れます。

- 対応 OS: **iOS 16.2 以上**
- **A・B は Windows の PC が必要**です(最初のインストールに使います)。**C は PC 不要**ですが **iOS 27 以上** が必要です
- 使うもの:
  - A・B: iLoader(PC、**2.4.3 以上**)、LiveContainer・SideStore(Nightly 版)・LocalDevVPN(iPhone)
  - C: SideInstaller・a-Shell mini・LocalDevVPN(iPhone)、LiveContainer・SideStore(SideInstaller が入れる)

> **2026年11月20日ごろから、以前の手順では入れられなくなっています。** Apple のサインイン用のサーバーが、iLoader・SideStore からのサインインに **503**(`503 Service Temporarily Unavailable` / `Invalid server response: unparseable format`)を返すようになったためです。また `sidestore.io` 系の Anisette サーバーが重く、Refresh が通らないことがあります。
> このページはこれを避ける今の手順に書き直しています(参考: SideStore の issue [#1745](https://github.com/SideStore/SideStore/issues/1745)・[#1790](https://github.com/SideStore/SideStore/issues/1790))。

## 3つの入れ方

| | A. LiveContainer + SideStore(おすすめ) | B. Import IPA で直接入れる | C. SideInstaller で iPhone だけで入れる(いちばん簡単) |
|---|---|---|---|
| 期限 | **無制限**(ふたばビューア改を LiveContainer の中で動かす。LiveContainer / SideStore は iPhone だけで7日ごとに延長) | **7日**ごとに PC で入れ直しが必要 | **無制限**(A と同じく LiveContainer の中で動かす) |
| PC | 最初だけ | 期限が切れるたびに必要 | **不要** |
| 対応 OS | iOS 16.2 以上 | iOS 16.2 以上 | **iOS 27 以上**(iOS 17.4〜26.x は PC で作るペアリングファイルが要るので、A のほうが簡単) |
| 使う App ID | LiveContainer / SideStore のぶん | ふたばビューア改で **2個**(本体と共有シート) | SideInstaller と LiveContainer / SideStore のぶん |

> **App ID について**: 無料の Apple アカウントで作れる App ID には数の上限があります。ふたばビューア改は本体(`jp.andosan.futabaviewer.kai`)と共有シート(`jp.andosan.futabaviewer.kai.share`)で **2個** 使います。B の方法で入れ直しを繰り返したり、他のアプリも入れていると上限に当たることがあります。

---

## 準備(A・B 共通。C は 1. だけ)

### 1. 署名用の Apple アカウントを用意する

- iLoader・SideInstaller と SideStore へのサインインには、**普段使っている Apple アカウントとは別に作った専用のアカウント**を使うのがおすすめです。万一アカウントが停止(BAN)されても、普段のアカウントに影響が出ないようにするためです。
- ただし **名前・電話番号などの登録情報は本当のものを入れてください**(嘘の情報は避けてください)。
- このアカウントで **iPhone 本体にサインインする必要はありません**。iLoader・SideInstaller と SideStore でだけ使います。

### 2. iTunes を入れる(Microsoft Store 版は不可)

iLoader が iPhone と通信するには、iTunes に含まれる接続用のドライバーが必要です。

- ❌ **Microsoft Store 版の iTunes は入れないでください。** これだと iLoader が iPhone に繋がりません。
- ⭕ Apple の iTunes のページ(https://www.apple.com/jp/itunes/)の **「ほかのバージョンをお探しですか？」→ Windows** から、**「今すぐWindows用のiTunesをダウンロード(64ビット版)」** を選んでインストールします。

すでに Microsoft Store 版を入れている場合は、アンインストールしてから上の方法で入れ直してください。

### 3. iLoader を入れる

PC に iLoader をインストールします。入手先: https://github.com/nab138/iloader (Releases から)

- **2.4.3 以上を使ってください。** 2.4.3 で 503 の対策が入っています。古い版を入れている場合は更新してください。

### 4. iPhone を PC に繋ぐ

1. iPhone を USB で PC に繋ぎ、iPhone に「このコンピュータを信頼しますか？」と出たら **信頼** を選びます。
2. iPhone で **設定 → プライバシーとセキュリティ → デベロッパモード** をオンにします(オンにすると再起動します)。
   - 項目が見当たらない場合は、iLoader でインストールしたあとにもう一度確認してください。

### 5. iLoader にサインインする

1. iLoader を起動し、**Settings → Reset Anisette State** を押します。
   - 2.4.3 で 503 の対策が入ったときに、サインインの前にこれを押すよう案内されています。
2. **1.** で用意した Apple アカウントでサインインします。
3. **Anisette Server** は **Jkcoxson (Mac)**(`mac-ani.jkcoxson.com`)を選びます。
   - **`sidestore.io` 系のサーバーは選ばないでください。** 重くて認証が通らないことがあります。
   - 認証が通らないときは、iLoader を完全に終了して起動し直し、もう一度 Reset Anisette State からやり直してください。

---

## A. LiveContainer + SideStore(無制限・おすすめ)

### A-1. LiveContainer と SideStore を入れる

1. iLoader で **「LiveContainer + SideStore (Nightly)」** を選んでインストールします。
   - **(Stable) もありますが、Nightly を選んでください。** Stable だと、あとで My Apps の Refresh(期限の延長)ができません(Anisette Server のエラーになります)。
2. インストールが終わったら、iPhone のホーム画面に LiveContainer が出てきます。
   - 初めて開くときに「信頼されていないデベロッパ」と出たら、**設定 → 一般 → VPNとデバイス管理** で、**1.** のアカウントを **信頼** してください。

### A-2. LocalDevVPN を入れる

**LocalDevVPN を入れて Connect しておかないと、7日ごとの Refresh ができません。**

1. iPhone に LocalDevVPN を入れます(App Store で「LocalDevVPN」を検索)。
2. 開いて **Connect** します(VPN 構成の追加を求められたら許可します)。

### A-3. SideStore の接続設定を変える

LiveContainer を開き、**Apps** ページ左上の **SideStore** ボタンから SideStore を開きます。**Settings → Connection Config → Tunnel IP** を **`10.7.0.0/32`** に変えます。

- 既定のままだと Refresh が通りません(Health Check の **Ping** で止まります)。

サインインはまだしません(そのままだと 503 で失敗します)。次の A-4 の最後で行います。

### A-4. Anisette を設定してサインインする

Apple のサーバーが返す 503 と、`sidestore.io` 系のサーバーの重さを避けるための設定です。**最初のサインインのときと、Refresh が通らなくなったとき** に、**上から順番に** 行います。

1. LocalDevVPN を **オフ**(Disconnect)にする
2. SideStore → **Settings → User Customizations** を開く
   - **User Customizations の項目は Nightly 版にしかありません。** 見当たらないときは Stable を入れていないか確認してください。
3. **On-Device Anisette** を **オフ** にする
4. SideStore を再起動する
5. **Settings → Anisette Servers** で **`mac-ani.jkcoxson.com`** を選ぶ
6. **Anisette Servers** の **Enable Auto-Rotation** を **オフ** にする
7. **User Customizations → Anisette Client Configuration** を開く
8. **Remote Server Sync** の **Fetch** を押す
9. **Save as Overrides** → **Save Overrides** を押す
10. **User Customizations** の **Reset adi.pb** を実行する
    - **Keep header customizations** にチェックが入ったまま実行してください。外すと 9. で保存した設定が消え、503 に戻ります。
11. SideStore を完全に終了して(App スイッチャーで上にスワイプ)、起動し直す
12. **1.** の Apple アカウントでサインインし直す
    - **Resign SideStore** と出たら **Keep App Extensions (Use Main Profile)** を選ぶと、App ID を余分に使いません。
13. LocalDevVPN を **オン**(Connect)にして、**My Apps** で **Refresh** する

この手順で通ったことがありますが、必ず通るとは限りません。

> **それでも 503 が出るとき**: **Anisette Client Configuration** の **Client Info** に `macOS;` が残っていないか確認してください。残っていれば `Mac OS X;` に書き換えて **Save Overrides** を押し、SideStore を完全に終了して起動し直します。例(SideStore の issue で通ったと報告されている値):
>
> ```
> <MacBookPro13,3> <Mac OS X;26.6;25F84> <com.apple.AuthKit/1 (com.apple.akd/1.0)>
> ```
>
> - Anisette Client Configuration の **Reset to Defaults** は押さないでください。`macOS;` に戻って 503 になります。
> - サインインの失敗を何度も繰り返さないでください。失敗するたびに Apple へリクエストが送られます。

### A-5. 証明書を LiveContainer に取り込む

**このステップを行わないと JIT-Less が動かず、LiveContainer に入れたアプリ(ふたばビューア改)が起動できません。** A-4 の Refresh が通ったあとに行います。

1. SideStore を終了して LiveContainer に戻ります(SideStore の Apps ページにある終了アイコンを押すか、App スイッチャーで終了して LiveContainer を開き直す)。
2. LiveContainer の **Settings** で **Import Certificate from SideStore** を押し、**OK** を押します。
3. ボタンが **Remove Certificate** に変われば取り込めています。**JIT-Less Mode Diagnose** で、設定が正しいか確かめられます。

- **A-4 をやり直して Apple アカウントにサインインし直したとき** は、証明書が変わることがあります。そのときはもう一度ここで取り込んでください。

> **「Certificate not found, did you log into built-in SideStore?」と出るとき**(LiveContainer の[公式の説明](https://livecontainer.github.io/docs/installation/lc_sidestore)より):
>
> 1. SideStore の **Settings** を下までスクロールし、**Export Signing Certificate...** を押す
> 2. パスワードを決めて、証明書を iPhone に保存する
> 3. SideStore を終了して LiveContainer を開き、**Settings → Import Certificate** を押して **OK** を押す
> 4. 2. で保存した証明書を選び、決めたパスワードを入れる

### A-6. ふたばビューア改を入れる

LiveContainer を開き、左上の **＋** から入れます。次のどちらかの方法で入れられます。
(**ソースを登録して入れると、次の版からの更新が楽になります。** [[自動アップデート]] を参照)

- **IPA ファイルから**: iPhone で [Releases](https://github.com/fixpatch/futabaviewer-build/releases) から最新の `FutabaViewer-iOS-….ipa` をダウンロードし(「ファイル」アプリに保存されます)、＋ からそのファイルを選ぶ
- **URL から**: Releases ページで最新の `.ipa` のリンクを長押ししてコピーし、＋ の「URL からインストール」に貼り付ける

入ったら LiveContainer の一覧からふたばビューア改を起動します。

### A-7. 期限の延長(7日ごと)

LiveContainer と SideStore 自体は、無料アカウントの署名なので **7日** で期限が切れます。切れる前に iPhone だけで延長します(PC は不要)。

1. LocalDevVPN を開いて **Connect** します。
2. SideStore を開き、**My Apps** で **Refresh** を押します。

ふたばビューア改は LiveContainer の中で動くので、ふたばビューア改ごとに入れ直す必要はありません。

手で延長するのを忘れないように、**ショートカットで毎日自動で Refresh** させることもできます(下の「インストール後: ショートカットで毎日自動リフレッシュする」)。

> **Refresh が通らないとき**: まず **A-4** の手順を最初からやり直してください(サインインし直したら **A-5** の証明書の取り込みも)。
> LocalDevVPN の Connect のタイミングをずらすと通ることもあります。例えば **SideStore を開いたあと、SideStore を閉じずに LocalDevVPN へ切り替えて Connect し、SideStore に戻ってから Refresh** すると通ったことがあります。

---

## B. Import IPA で直接入れる(7日制限)

PC がいつでも使える人向けの簡単な方法です。**7日ごと**に PC で入れ直す必要があります。

1. PC で [Releases](https://github.com/fixpatch/futabaviewer-build/releases) から最新の `FutabaViewer-iOS-….ipa` をダウンロードします。
2. iPhone を PC に繋ぎ、iLoader の **Import IPA** から、ダウンロードした IPA を選んでインストールします。
3. 初めて開くときに「信頼されていないデベロッパ」と出たら、**設定 → 一般 → VPNとデバイス管理** で、使ったアカウントを **信頼** してください。
4. **7日** で起動できなくなるので、その前に同じ手順で入れ直します。

> 本体と共有シートで App ID を **2個** 使います。入れ直しを繰り返すと無料アカウントの上限に当たることがあります。

---

## C. SideInstaller で iPhone だけで入れる(iOS 27 以上・いちばん簡単)

[SideInstaller](https://github.com/FrizzleM/SideInstaller) は、PC の代わりに iPhone の中でペアリング・署名・インストールを行い、LiveContainer + SideStore を入れてくれるアプリです。入ったあとは A と同じ使い方になります。

- **iOS 27 以上** と **Wi-Fi**(最初だけ)が必要です。
- 準備は **1.**(署名用の Apple アカウント)だけです。準備 2〜5 は要りません。

> **SideInstaller は公式の配布元以外から入れないでください。** 配布元は https://sideinstaller.net/ と https://github.com/FrizzleM/SideInstaller だけです。偽物は Apple アカウントのパスワードを盗む作りにできます。**「sideinstaller.com」は偽のサイトです。**

### C-1. アプリを入れる

App Store で次の2つを入れます(どちらも無料)。

- [LocalDevVPN](https://apps.apple.com/app/id6755608044)
- [a-Shell mini](https://apps.apple.com/app/id1543537943)(うまく動かないときは [a-Shell](https://apps.apple.com/app/id1473805438))

### C-2. デベロッパモードをオンにする

**設定 → プライバシーとセキュリティ → デベロッパモード** をオンにします(オンにすると再起動します)。

- 項目が見当たらない場合は、C-3 でペアリングを待っているときに出てくるので、そのときにオンにしてください。

### C-3. siboot で SideInstaller を入れる

1. LocalDevVPN を開いて **Connect** します。
2. a-Shell mini を開き、次の1行を貼り付けて Return を押します。

   ```sh
   curl -fsSL https://raw.githubusercontent.com/FrizzleM/siboot/main/ashell/install.sh | sh
   ```

3. ローカルネットワークへのアクセスを求められたら **許可** します。siboot の画面が開きます。
4. **Install** タブで **SideInstaller** を選び、**Install** を押します。
5. 初めてのときは、iPhone を iPhone 自身とペアリングします。
   1. **Start pairing** を押します(ピクチャインピクチャに6桁のコードが出ます)。
   2. **設定 → プライバシーとセキュリティ → デベロッパモード** を開き、一番下の **Pair with siboot** を押します。
   3. iPhone のパスコードと、6桁のコードを入れます。
   4. 設定にペアリングできたと出たら、a-Shell mini に戻ります。
6. **準備 1.** の Apple アカウントのメールアドレス・パスワード・確認コードを入れます。
7. 初めて開くときに「信頼されていないデベロッパ」と出たら、**設定 → 一般 → VPNとデバイス管理** で、そのアカウントを **信頼** してください。

- siboot が動いている間は、a-Shell mini を開いたままにしてください。

### C-4. SideInstaller で LiveContainer + SideStore を入れる

1. LocalDevVPN を **Connect** したまま SideInstaller を開きます。
2. **準備 1.** の Apple アカウントでサインインします。
3. **Install SideStore + LiveContainer** を押します。Stable と Nightly を選べるときは **Nightly** を選んでください(A-1 と同じ理由です)。

### C-5. このあと

ここから先は A と同じです。**A-3** から順に進めてください(SideStore の接続設定 → Anisette の設定とサインイン → 証明書の取り込み → ふたばビューア改を入れる → 期限の延長)。

- SideInstaller は、SideStore を入れるときに 503 にならない Client Info を設定してくれます。それでもサインインで 503 などが出るときは、**A-4** の手順を行ってください。

> sideinstaller.net には企業向け証明書で SideInstaller を入れる方法(Legacy)も載っていますが、2026年12月時点で使える証明書がありません。上の siboot の方法を使ってください。

---

## インストール後: ショートカットで毎日自動リフレッシュする

A・C で入れた LiveContainer + SideStore の **7日の期限の延長(A-7)** を、iPhone の **ショートカット** アプリで毎日決まった時刻に自動で行います。手で Refresh するのを忘れて期限が切れる、ということがなくなります。

- **A-7 の手での Refresh が一度通ってから** 設定してください。手で通らない状態では、自動でも通りません。
- 自動で行うのは Refresh だけです。Apple アカウントのサインインが切れたときや 503 が出たときは自動では直らないので、**A-4** の手順を行ってください。

### 1. ショートカットを作る

ショートカットアプリの **ショートカット** タブで **＋** を押し、次のアクションを上から順に追加します。名前は「SideStore Refresh」など、わかりやすいものにします。

| # | アクション | 設定 |
|---|---|---|
| 1 | **VPN を設定**(Set VPN) | **LocalDevVPN** を **接続** |
| 2 | **待機**(Wait) | **3秒** |
| 3 | **Refresh All Apps**(**LiveContainer** のアクション) | 矢印を開いて **実行時に表示**(Show When Run)を **オフ** |
| 4 | **待機**(Wait) | **30秒** |

- 3. は、アクションの検索で「LiveContainer」を探して、**LiveContainer の Refresh All Apps** を選んでください。LiveContainer + SideStore では、SideStore の同じ名前のアクションではなく **LiveContainer のほう** を使います(LiveContainer の公式の説明より)。
- **実行時に表示** がオンのままだと、そこで止まって入力待ちになります。
- 4. の待機は、Refresh が終わる前にショートカットが終わらないようにするためです。アプリが多くて終わらないときは 60〜90秒に延ばしてください。
- 最後に LocalDevVPN を切断したい場合は、もう一度 **VPN を設定** を追加して **切断** にします(切断されないことがあると報告されています)。

作ったら、**一度手で実行** して、VPN の接続などの許可を済ませておきます。

### 2. 毎日決まった時刻に動かす(オートメーション)

1. ショートカットアプリの **オートメーション** タブを開き、**＋**(または **新規オートメーション**)を押します。
2. **時刻** を選び、時刻を決めて、繰り返しを **毎日** にします。
   - 寝ている間など、**iPhone を使っていない時刻**(例: 朝5時)がおすすめです。使っている最中だと Refresh が途中で止まることがあります。
3. **すぐに実行** を選びます(**確認後に実行** のままだと、毎回通知を押す必要があります)。
4. **1.** で作ったショートカットを選びます。

- 実行する時刻に、iPhone の電源が入っていて **Wi-Fi に繋がっている** 必要があります。
- 1日1回動けば、7日の期限が切れることはありません。

### 3. 動いているか確かめる

最初の数日は、SideStore の **My Apps** を開いて、期限が **7 DAYS**(または 6 DAYS)に戻っているか確かめてください。オートメーションが動いていても、Refresh が通っていないことがあります。

### うまくいかないとき(ショートカット)

| 症状 | 対処 |
|---|---|
| Refresh All Apps が「不明なアクション」「利用できない」になる | 人からもらったショートカットを使っている。そのアクションを削除して、自分の iPhone の **LiveContainer の Refresh All Apps** を追加し直す |
| ショートカットは最後まで動くが、期限が延びていない | 4. の待機を延ばす。それでもだめなら、2. と 3. の間に **App を開く**(LiveContainer)→ **待機** 4秒 → **URL を開く**(`sidestore://`)→ **待機** 6秒 を入れる(SideStore を開いてから Refresh するようにする) |
| 手で実行すると通るが、時刻のオートメーションだと通らない | iPhone をロックしたままだとタイムアウトすることがある。SideStore が起動時に固まることが原因のこともある。時刻を変える、上の **App を開く** の手順を足す |
| 「You are not signed in」と出る | SideStore のサインインが切れている → **A-4** の手順を行う |

**C(SideInstaller)で入れた場合**: SideInstaller にも、SideInstaller で入れたアプリを延長する **Refresh All Apps** のアクションがあります(LocalDevVPN の接続が必要)。LiveContainer のアクションで通らないときは、こちらを使う方法もあります。

---

## うまくいかないとき

| 症状 | 原因と対処 |
|---|---|
| iLoader が iPhone を見つけない | Microsoft Store 版の iTunes を入れている → アンインストールして、Apple のページから **64ビット版** を入れ直す(準備 2) |
| iLoader のサインインで認証が通らない | iLoader が 2.4.3 より古い、または Anisette Server が `sidestore.io` 系になっている → iLoader を更新し、**Reset Anisette State** をしてから **Jkcoxson (Mac)** でサインインする(準備 3・5) |
| SideStore のサインインで **503** / `unparseable format` と出る | Apple のサーバー側の変更による。**A-4** の手順を上から順番に行う。それでも出るときは Client Info の `macOS;` を `Mac OS X;` に書き換える(A-4) |
| SideStore に User Customizations が無い | SideStore が Stable 版 → iLoader で **LiveContainer + SideStore (Nightly)** を入れ直す(A-1) |
| SideStore の Refresh で Anisette Server のエラー | SideStore が Nightly 版でない、または Anisette の設定をしていない(A-1・A-4) |
| サインインの直後に **Device Registration Error**(`DeviceEndpointNotInitialized`)と出る | LocalDevVPN がオフのまま。**Cancel を押さずに** LocalDevVPN を Connect し、SideStore に戻って **Retry** する |
| SideStore の Refresh が Health Check の Ping で止まる | **Tunnel IP** が `10.7.0.0/32` になっていない(A-3) |
| SideStore の Refresh が通らない | **A-4** の手順をやり直す。**LocalDevVPN** を Connect していない。Connect のタイミングをずらして試す(A-2・A-4・A-7)。自動リフレッシュがうまくいかないときは「ショートカットで毎日自動リフレッシュする」の表を見る |
| LiveContainer の中のふたばビューア改が起動できない | 証明書を LiveContainer に取り込んでいない(JIT-Less が動いていない)。サインインし直したあとは取り込み直しが必要(A-5) |
| 「Certificate not found, did you log into built-in SideStore?」と出る | SideStore から証明書を書き出して LiveContainer で取り込む(A-5) |
| C で siboot が進まない・ペアリングできない | LocalDevVPN を Connect していない、Wi-Fi に繋がっていない、a-Shell mini のローカルネットワークを許可していない、デベロッパモードがオフ。a-Shell mini で動かないときは a-Shell で試す(C-1〜C-3) |
| C で SideInstaller が入らない | iOS が 27 より古い → A の方法にする |
| 「信頼されていないデベロッパ」と出て開けない | 設定 → 一般 → VPNとデバイス管理 で信頼する |
| App ID の上限と言われる | 無料アカウントの上限。ふたばビューア改は2個使う。日を空けるか、A の方法にする |

---

※ iLoader・SideInstaller・siboot・a-Shell・SideStore・LiveContainer・LocalDevVPN はふたばビューア改とは別の配布物で、画面やメニューの名前は版によって変わることがあります。
