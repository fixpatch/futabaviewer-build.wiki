# iOS版のインストール

ふたばビューア改の iOS 版は App Store では配布していません。[Releases](https://github.com/fixpatch/futabaviewer-build/releases) にある **未署名の IPA**(`FutabaViewer-iOS-<版>.ipa`)を、自分の Apple アカウントで署名して入れます。

- 対応 OS: **iOS 16.2 以上**
- **Windows の PC が必要**です(最初のインストールに使います)
- 使うもの: iLoader(PC)、LiveContainer・SideStore(Nightly 版)・LocalDevVPN(iPhone)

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

### 4. iPhone を PC に繋ぐ

1. iPhone を USB で PC に繋ぎ、iPhone に「このコンピュータを信頼しますか？」と出たら **信頼** を選びます。
2. iPhone で **設定 → プライバシーとセキュリティ → デベロッパモード** をオンにします(オンにすると再起動します)。
   - 項目が見当たらない場合は、iLoader でインストールしたあとにもう一度確認してください。

### 5. iLoader にサインインする

1. iLoader を起動し、**1.** で用意した Apple アカウントでサインインします。
2. **Anisette Server** を選ぶ欄では、**一番上の「SideStore (.io)」は選ばないでください。** 利用者が多く満員で、認証が通らないことがあります。リストの **2番目以降** のサーバーを選びます。
   - 認証が通らないときは、別のサーバーに変えて試してください。

---

## A. LiveContainer + SideStore(無制限・おすすめ)

### A-1. LiveContainer と SideStore を入れる

1. iLoader で **「LiveContainer + SideStore (Nightly)」** を選んでインストールします。
   - **(Stable) もありますが、Nightly を選んでください。** Stable だと、あとで My Apps の Refresh(期限の延長)ができません(Anisette Server のエラーになります)。
2. インストールが終わったら、iPhone のホーム画面に LiveContainer が出てきます。
   - 初めて開くときに「信頼されていないデベロッパ」と出たら、**設定 → 一般 → VPNとデバイス管理** で、**1.** のアカウントを **信頼** してください。

### A-2. SideStore にサインインして設定を変える

SideStore を開き、**1.** の Apple アカウントでサインインします。続けて SideStore の設定を2か所変えます。

1. **Settings → User Customizations → On-Device Anisette** をオンにする
   - これをしないと、Refresh のときに Anisette Server のエラーが出ます。
   - **User Customizations の項目は Nightly 版にしかありません。** 見当たらないときは Stable を入れていないか確認してください。
2. **Settings → Connection Config → Tunnel IP** を **`10.7.0.0/32`** に変える
   - 既定のままだと Refresh が通りません(Health Check の **Ping** で止まります)。

### A-3. LocalDevVPN を入れる

**LocalDevVPN を入れて Connect しておかないと、7日ごとの Refresh ができません。**

1. iPhone に LocalDevVPN を入れます(App Store で「LocalDevVPN」を検索)。
2. 開いて **Connect** します(VPN 構成の追加を求められたら許可します)。

### A-4. ふたばビューア改を入れる

LiveContainer を開き、左上の **＋** から入れます。次のどちらかの方法で入れられます。
(**ソースを登録して入れると、次の版からの更新が楽になります。** [[自動アップデート]] を参照)

- **IPA ファイルから**: iPhone で [Releases](https://github.com/fixpatch/futabaviewer-build/releases) から最新の `FutabaViewer-iOS-….ipa` をダウンロードし(「ファイル」アプリに保存されます)、＋ からそのファイルを選ぶ
- **URL から**: Releases ページで最新の `.ipa` のリンクを長押ししてコピーし、＋ の「URL からインストール」に貼り付ける

入ったら LiveContainer の一覧からふたばビューア改を起動します。

### A-5. 期限の延長(7日ごと)

LiveContainer と SideStore 自体は、無料アカウントの署名なので **7日** で期限が切れます。切れる前に iPhone だけで延長します(PC は不要)。

1. LocalDevVPN を開いて **Connect** します。
2. SideStore を開き、**My Apps** で **Refresh** を押します。

ふたばビューア改は LiveContainer の中で動くので、ふたばビューア改ごとに入れ直す必要はありません。

> **Refresh が通らないとき**: Connect するタイミングをずらすと通ることがあります。例えば **SideStore を開いたあと、SideStore を閉じずに LocalDevVPN へ切り替えて Connect し、SideStore に戻ってから Refresh** すると通ったことがあります。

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
| iLoader のサインインで認証が通らない | Anisette Server が一番上の **SideStore (.io)** になっている → 2番目以降のサーバーに変える(準備 5) |
| SideStore に User Customizations が無い | SideStore が Stable 版 → iLoader で **LiveContainer + SideStore (Nightly)** を入れ直す(A-1) |
| SideStore の Refresh で Anisette Server のエラー | SideStore が Nightly 版でない、または **On-Device Anisette** がオフ(A-1・A-2) |
| SideStore の Refresh が Health Check の Ping で止まる | **Tunnel IP** が `10.7.0.0/32` になっていない(A-2) |
| SideStore の Refresh が通らない | **LocalDevVPN** を Connect していない。Connect のタイミングをずらして試す(A-3・A-5) |
| 「信頼されていないデベロッパ」と出て開けない | 設定 → 一般 → VPNとデバイス管理 で信頼する |
| App ID の上限と言われる | 無料アカウントの上限。ふたばビューア改は2個使う。日を空けるか、A の方法にする |

---

※ iLoader・SideStore・LiveContainer・LocalDevVPN はふたばビューア改とは別の配布物で、画面やメニューの名前は版によって変わることがあります。
