# こども部屋 みまもり

家の中の離れた部屋のようすを、手持ちの端末どうしでつないで見るための道具です。
アプリの追加は不要で、ブラウザで開くだけで使えます。

https://meymao.github.io/mimamori/

## できること

- こども部屋に置いた端末のカメラの映像と音を、大人の端末で見る・聞く
- 必要なときだけ、大人の端末の映像や声をこども部屋に届ける（ボタン、または声で操作）

## 使うのに必要なこと

- 2台とも同じ Wi-Fi につなぐ（家の外や、ゲスト用の Wi-Fi からはつながりません）
- ブラウザで直接ひらく（ほかのアプリの中で開いたページでは使えません）

## おすすめの環境

- ブラウザは Safari（iPad と Mac の Safari で動作を確認しています。Chrome は追加の許可が必要で、つながらないことがあります）
- VPN のアプリは2台ともオフにする（オンだと、同じ Wi-Fi でもつながらないことがあります）
- こども部屋の端末は充電したまま、画面の自動ロックを「なし」にする

## つながらない時

ふだんから設定をさわっている人ほど当てはまりやすい原因が2つあります。

- **Chrome で開いている**：Chrome は、家の中の端末と直接通信するのに追加の許可が必要です。Safari で開くのが確実です
- **VPN のアプリがオンになっている**：端末が家の Wi-Fi の住所ではなく VPN の住所を相手に伝えてしまい、つながりません。2台ともオフにして、ページを再読み込みしてください

ほかの原因と直し方は、ツールの中の「つかい方・よくある質問」にあります。

## よくある疑問

### ログインや会員登録は必要ですか

いりません。アカウントも、メールアドレスも、名前の入力もありません。
最初の端末で「鍵」が自動的に作られ、その鍵を QR コードで渡した端末どうしだけがつながります。

### 映像や音は、だれが見られますか

次の2つを両方みたす端末だけです。

- 家の鍵を登録している
- こども部屋の端末で「許可する」を押してもらった（初めてつなぐ端末は、押されるまで映像が届きません）

こども部屋の端末には、いま何台が見ているかが常に表示されます。

### 作った人や、サービスを運営する会社には見えませんか

見えません。映像と音は端末から端末へ直接送られ、作者や第三者のサーバーを通りません。
このツールには、映像を受け取るサーバーそのものがありません。

### 映像や音は保存されますか

保存されません。録画・録音の機能はなく、サーバーにも端末にも映像や音は残りません。
見る側の端末で、利用者自身が画面を録画することまでは防げません。

### どんな技術で、どう安全なのですか

ビデオ通話で広く使われている、ブラウザ標準のしくみ（WebRTC）を使っています。

- **端末どうしの直接通信（P2P）**：映像と音は、こども部屋の端末と大人の端末のあいだを直接流れます
- **常に暗号化**：通信は必ず暗号化されます。同じ Wi-Fi にいる人が電波を傍受しても、中身は見えません
- **家のネットワークの中だけ**：家の外へ中継するサーバーは使いません。家のネットワークの中の住所どうしでしか、映像は通りません。
  VPN がよく使う形の住所も通しません。ただし、家の Wi-Fi と同じ形の住所を使う VPN は見分けられないので、
  VPN で外から家のネットワークに入れる設定にしている場合は、外からもつながることがあります
- **鍵は通信に流さない**：鍵そのものは送らず、毎回ちがう問いに鍵で答える方法で、端末どうしが確かめ合います
- **割り込みの検出**：確かめ合いに、その通信の暗号化の「指紋」を混ぜています。途中にだれかが割り込むと、つながりません
- **端末ごとの鍵の組**：許可した端末は、端末ごとの鍵の組で見分けます。番号を知られただけでは、なりすませません

### 外部のサービスには、何が伝わりますか

映像と音は伝わりません。伝わるのは次のものです。

- **端末どうしを引き合わせるサービス（PeerJS の公開サーバー）**：端末の IP アドレス、つないだ時刻、
  こども部屋の端末の呼び出し番号（鍵から一方向に作った値で、鍵は逆算できません）
- **このページの配信元（GitHub）**：ページを開いたときの IP アドレスと時刻。ふつうの Web サイトを見るときと同じです
- **ブラウザの提供元（Apple や Google など）**：「声で操作」をオンにしている間だけ、大人の端末のマイクの音が
  音声認識のために送られます。オフにしていれば送られません

広告、アクセス解析、追跡のためのしくみは入れていません。

### 端末の中には何が残りますか

ブラウザの保存領域に、次のものだけが残ります。ブラウザの「Web サイトのデータを消去」で消せます。

- 家の鍵
- 許可した端末の一覧（こども部屋の端末）と、端末ごとの鍵の組（大人の端末）
- 「声で操作」のオン・オフ

### カメラを勝手につけられませんか

つけられません。カメラの開始は、こども部屋の端末でタップしたときだけです。離れたところからは始められません。
止めることは、許可済みの大人の端末からもできます。
iPhone や iPad では、撮影中・録音中を示す印が画面の上部に表示されます。

### 鍵（QR コードやリンク）を人に見られたら

それだけでは見られません。家のネットワークに入っていて、さらに、こども部屋の端末で「許可する」を押される必要があります。
心配なときは、こども部屋の端末で「鍵を作り直す」を押すと、古い鍵は使えなくなります。

### インターネットが切れたら使えますか

つながっている映像は、そのまま流れ続けます。新しくつなぐときだけ、引き合わせのためにインターネットが必要です。

### お金はかかりますか

かかりません。無料で、広告もありません。通信は家の Wi-Fi の中なので、携帯のデータ通信量も使いません。

### 中身があとから変わることはありませんか

このページは、開くたびに最新版が読み込まれます。作者が内容を更新すると、次に開いたときから新しい版で動きます。
コードはすべてこのリポジトリで公開していて、だれでも確かめられます。
中身を固定して使いたい場合は、`index.html` を自分の管理する場所に置いて使うこともできます（HTTPS で配信する必要があります）。

## 使うときの約束

- 映る人・声が入る人（家族、来客、シッターなど）には、この道具を使っていることを伝えてください
- 本人の同意なく、人を撮影したり会話を聞いたりする目的では使わないでください。
  国や地域によっては法律で禁じられています
- これは家族のようすを見るための道具で、安全を保証する見守り機器ではありません

## このツールについて

企画と設計は meymao、コードは Anthropic の AI「Claude」との対話で作りました。
専門家によるセキュリティの検査は受けていません。

## ライセンス（使ってよい範囲）

Required Notice: Copyright 2026 meymao (https://github.com/meymao/mimamori)

このツールは [PolyForm Noncommercial License 1.0.0](LICENSE.md) で公開しています。正式な条件は英語のライセンス文で、下はその要約です。

- 商用でない目的なら、自由に使えます。家庭での利用のほか、学校や行政機関、慈善団体などでの利用も含みます
- 商用でない目的なら、改変したり、改変したものを配ったりできます
- 配るときは、ライセンス文（またはその URL）と、上の「Required Notice:」の行を必ず一緒に渡してください
- 商用の目的では使えません。商用で使いたい場合は、下の連絡先から相談してください
- 無保証です。使ったことで生じた損害について、作者は責任を負いません

埋め込んでいる部品（PeerJS など）には、それぞれ元のライセンスが適用されます。

## 連絡先

不具合の報告、質問、商用での利用の相談は、[Issues](https://github.com/meymao/mimamori/issues) に書いてください。
Issues はだれでも読める場所です。鍵、登録用のリンク、QR コード、家の中が映った画像は載せないでください。

## 使っているソフトウェア

`index.html` には PeerJS（webrtc-adapter などの部品を含みます）と qrcode-generator を埋め込んでいます。
ライセンスは `THIRD-PARTY-LICENSES.txt` にあります。
端末どうしを引き合わせる処理には、PeerJS の公開サーバーを使っています。

---

## English

# Kodomo-beya Mimamori (Kids' Room Monitor)

A small tool for checking on a room elsewhere in your home, using devices you already own.
There is nothing to install. It runs in the browser.

https://meymao.github.io/mimamori/

The screens and the voice commands are in Japanese only.

### What it does

- Shows and plays the camera video and sound from a device left in the kids' room on a parent's device
- Sends the parent's video or voice to the kids' room only when wanted, by button or by voice command

### Requirements

- Both devices must be on the same Wi-Fi. It does not connect from outside the home or from a guest network
- Open the page directly in a browser. Pages opened inside another app cannot use the camera

### Recommended setup

- Use Safari. It has been checked with Safari on iPad and Mac. Chrome needs extra permissions and may fail to connect
- Turn off VPN apps on both devices. With a VPN on, they may fail to connect even on the same Wi-Fi
- Keep the kids' room device plugged in, with auto-lock turned off

### If it does not connect

Two causes are especially common for people who customize their devices.

- **You opened it in Chrome**: Chrome needs extra permission to talk directly to devices in your home. Safari is the reliable choice
- **A VPN app is on**: the device tells the other one its VPN address and not its home Wi-Fi address, so they cannot connect. Turn the VPN off on both devices and reload the page

Other causes and fixes are in the tool's own help page (in Japanese).

### Common questions

#### Do I need to log in or sign up?

No. There are no accounts, and you are never asked for an email address or a name.
A key is generated on the first device, and only devices that received that key by QR code can connect.

#### Who can see the video and hear the sound?

Only a device that meets both of these:

- it has the home key registered
- someone tapped "Allow" for it on the kids' room device (a device connecting for the first time receives nothing until then)

The kids' room device always shows how many devices are watching.

#### Can the author, or a company running a service, see it?

No. Video and sound go straight from one device to the other and never pass through a server run by the author or anyone else.
This tool has no server that could receive the video.

#### Is the video or sound stored?

No. There is no recording feature, and nothing is kept on a server or on the devices.
The tool cannot stop a viewer from recording their own screen.

#### What technology does it use, and how is it secured?

It uses WebRTC, the browser standard behind most video calls.

- **Direct, peer-to-peer**: video and sound flow directly between the kids' room device and the parent's device
- **Always encrypted**: the connection is always encrypted, so someone listening in on the same Wi-Fi cannot see the content
- **Home network only**: no relay server is used. Video only travels between addresses inside the home network.
  Address ranges commonly used by VPNs are rejected as well. A VPN that uses the same kind of addresses as home Wi-Fi cannot be told apart,
  so if you have set up a VPN into your home network, it may be reachable through that
- **The key is never sent**: the devices verify each other by answering a fresh challenge with the key each time
- **Interception is detected**: the check includes the encryption fingerprint of that connection, so a party sitting in the middle cannot connect
- **Per-device key pairs**: approved devices are told apart by their own key pair. Knowing a device's number is not enough to pose as it

#### What is sent to outside services?

Never the video or sound. What is sent:

- **The service that introduces the devices to each other (the public PeerJS server)**: the devices' IP addresses, the times they connect,
  and the call number of the kids' room device (derived one-way from the key; the key cannot be worked back out)
- **The host of this page (GitHub)**: your IP address and the time when you open the page, as with any website
- **Your browser vendor (Apple, Google and others)**: only while voice control is on, the microphone sound of the parent's device
  is sent for speech recognition. Nothing is sent while it is off

There are no ads, no analytics and no tracking.

#### What is kept on the devices?

Only the following, in the browser's storage. Clearing website data in the browser removes it.

- the home key
- the list of approved devices (kids' room device) and the per-device key pair (parent's device)
- whether voice control is on

#### Can the camera be turned on without anyone knowing?

No. The camera only starts when someone taps on the kids' room device. It cannot be started from elsewhere.
An approved parent's device can stop it.
On iPhone and iPad, the system shows an indicator at the top of the screen while the camera or microphone is in use.

#### What if someone sees the key (QR code or link)?

That alone is not enough. They would also need to be on the home network and have "Allow" tapped for them on the kids' room device.
If you are worried, tap "鍵を作り直す" (make a new key) on the kids' room device and the old key stops working.

#### Does it work if the internet goes down?

Video that is already connected keeps playing. The internet is only needed for the introduction when a new connection is made.

#### Does it cost anything?

No. It is free and has no ads. Traffic stays on the home Wi-Fi, so it uses no mobile data.

#### Can the page change later?

The page loads the latest version each time it is opened, so an update by the author takes effect the next time you open it.
All the code is public in this repository and anyone can inspect it.
To pin the contents, you can host `index.html` somewhere you control (it must be served over HTTPS).

### Rules for use

- Tell the people who may be seen or heard (family, visitors, babysitters) that this tool is in use
- Do not use it to film or listen to anyone without their consent. This is illegal in some countries and regions
- This is a tool for checking on your family. It is not a safety device and does not guarantee anyone's safety

### About this tool

Planning and design are by meymao. The code was written in conversation with Claude, an AI made by Anthropic.
It has not been reviewed by a security professional.

### License

Required Notice: Copyright 2026 meymao (https://github.com/meymao/mimamori)

This tool is released under the [PolyForm Noncommercial License 1.0.0](LICENSE.md). The license text is the binding version. In short:

- You may use it for any noncommercial purpose. This covers home use, and use by schools, government bodies, charities and similar organizations
- You may change it and share your changed version, for noncommercial purposes
- When you share it, pass on the license text (or its URL) and the "Required Notice:" line above
- Commercial use is not permitted. To ask about commercial use, see Contact below
- It comes with no warranty, and the author is not liable for damages arising from its use

The embedded libraries (PeerJS and others) remain under their own licenses.

### Contact

For bug reports, questions, or to ask about commercial use, please open an [issue](https://github.com/meymao/mimamori/issues).
Issues are public. Do not post your key, pairing link, QR code, or images that show the inside of your home.

### Software used

`index.html` embeds PeerJS (which itself includes webrtc-adapter and a few other libraries) and qrcode-generator. Their licenses are in `THIRD-PARTY-LICENSES.txt`.
The public PeerJS server is used to introduce the devices to each other.
