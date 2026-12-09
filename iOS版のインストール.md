# iOS版のインストール

ふたばビューア改の iOS 版は App Store では配布していません。[Releases](https://github.com/fixpatch/futabaviewer-build/releases) にある **未署名の IPA**(`FutabaViewer-iOS-<版>.ipa`)を、自分の Apple アカウントで署名して入れます。

- 対応 OS: **iOS 16.2 以上**
- **Windows の PC が必要**です(最初のインストールに使います)
- 使うもの: iLoader(PC、**2.4.3 以上**)、LiveContainer・SideStore(Nightly 版)・LocalDevVPN(iPhone)

> **2026年11月20日ごろから、以前の手順では入れられなくなっています。** Apple のサインイン用のサーバーが、iLoader・SideStore からのサインインに **503**(`503 Service Temporarily Unavailable` / `Invalid server response: unparseable format`)を返すようになったためです。また `sidestore.io` 系の Anisette サーバーが重く、Refresh が通らないことがあります。
> このページはこれを避ける今の手順に書き直しています(参考: SideStore の issue [#1745](https://github.com/SideStore/SideStore/issues/1745)・[#1790](https://github.com/SideStore/SideStore/issues/1790))。

## 2つの入れ方

| | A. LiveContainer + SideStore(おすすめ) | B. Import IPA で直接入れる |
|---|---|---|
| 期限 | **無制限**(ふたばビューア改を LiveContainer の中で動かす。LiveContainer / SideStore は iPhone だけで7日ごとに延長) | **7日**ごとに PC で入れ直しが必要 |
| PC | 最初だけ | 期限が切れるたびに必要 |
| 使う App ID | LiveContainer / SideStore のぶん | ふたばビューア改で **2個**(本体と共有シート) |

> **App ID について**: 無料の Apple アカウントで作れる App ID には数の上限があります。ふたばビューア改は本体(`jp.andosan.futabaviewer.kai`)と共有シート(`jp.andosan.futabaviewer.kai.share`)で **2個** 使います。B の方法で入れ直しを繰り返したり、他のアプリも入れていると上限に当たることがあります。

---

## 準備(A・B 共通)

### 1. 署名用の Apple アカウントを用意する

- iLoader と SideStore へのサインインには、**普段使っている Apple アカウントとは別に作った専用のアカウント**を使うのがおすすめです。万一アカウントが停止(BAN)されても、普段のアカウントに影響が出ないようにするためです。
- ただし **名前・電話番号などの登録情報は本当のものを入れてください**(嘘の情報は避けてください)。
- このアカウントで **iPhone 本体にサインインする必要はありません**。iLoader と SideStore でだけ使います。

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

SideStore を開き、**Settings → Connection Config → Tunnel IP** を **`10.7.0.0/32`** に変えます。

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

### A-5. ふたばビューア改を入れる

LiveContainer を開き、左上の **＋** から入れます。次のどちらかの方法で入れられます。
(**ソースを登録して入れると、次の版からの更新が楽になります。** [[自動アップデート]] を参照)

- **IPA ファイルから**: iPhone で [Releases](https://github.com/fixpatch/futabaviewer-build/releases) から最新の `FutabaViewer-iOS-….ipa` をダウンロードし(「ファイル」アプリに保存されます)、＋ からそのファイルを選ぶ
- **URL から**: Releases ページで最新の `.ipa` のリンクを長押ししてコピーし、＋ の「URL からインストール」に貼り付ける

入ったら LiveContainer の一覧からふたばビューア改を起動します。

### A-6. 期限の延長(7日ごと)

LiveContainer と SideStore 自体は、無料アカウントの署名なので **7日** で期限が切れます。切れる前に iPhone だけで延長します(PC は不要)。

1. LocalDevVPN を開いて **Connect** します。
2. SideStore を開き、**My Apps** で **Refresh** を押します。

ふたばビューア改は LiveContainer の中で動くので、ふたばビューア改ごとに入れ直す必要はありません。

> **Refresh が通らないとき**: まず **A-4** の手順を最初からやり直してください。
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
| SideStore の Refresh が通らない | **A-4** の手順をやり直す。**LocalDevVPN** を Connect していない。Connect のタイミングをずらして試す(A-2・A-4・A-6) |
| 「信頼されていないデベロッパ」と出て開けない | 設定 → 一般 → VPNとデバイス管理 で信頼する |
| App ID の上限と言われる | 無料アカウントの上限。ふたばビューア改は2個使う。日を空けるか、A の方法にする |

---

※ iLoader・SideStore・LiveContainer・LocalDevVPN はふたばビューア改とは別の配布物で、画面やメニューの名前は版によって変わることがあります。
