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
- こども部屋の端末は充電したまま、画面の自動ロックを「なし」にする

## 安全のためのしくみ

- 鍵は最初の端末で自動的に作られ、登録した端末どうしだけがつながります
- 鍵そのものは通信に流しません。毎回ちがう問いに鍵で答える方法で、端末どうしが確かめ合います
- 許可した端末は、端末ごとの鍵の組で見分けます。番号を知られただけでは、許可済みの端末になりすませません
- 映像と音は、家のネットワークの中の住所どうしでしか通りません。ふつうは家の外からつながりませんが、
  VPN などで外から家のネットワークに入れる設定にしている場合は、外からもつながります
- 初めてつなぐ端末は、こども部屋の端末で「許可する」を押すまで映像を見られません
- こども部屋の端末には、いま何台が見ているかが表示されます
- 録画・録音の機能はありません。映像や音は端末どうしで直接やりとりし、保存しません

## 外に伝わる情報

- 端末どうしを引き合わせるために、外部のサービス（PeerJS の公開サーバー）を使っています。
  そこには端末の IP アドレスと、つないだ時刻が伝わります。映像と音は通りません
- こども部屋の端末の呼び出し番号（鍵から一方向に作った固定の値）も、同じサービスに伝わります。
  この番号から鍵を逆算することは、現実的にはできません
- 「声で操作」をオンにしている間は、大人の端末のマイクの音が、ブラウザの提供元（Apple や Google など）の
  音声認識に送られます。オフにしていれば送られません

## 使うときの約束

- 映る人・声が入る人（家族、来客、シッターなど）には、この道具を使っていることを伝えてください
- 本人の同意なく、人を撮影したり会話を聞いたりする目的では使わないでください。
  国や地域によっては法律で禁じられています
- これは家族のようすを見るための道具で、安全を保証する見守り機器ではありません

## このツールについて

企画と設計は meymao、コードは Anthropic の AI「Claude」との対話で作りました。
専門家によるセキュリティの検査は受けていません。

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
- Keep the kids' room device plugged in, with auto-lock turned off

### Safety design

- A key is generated on the first device, and only devices registered with that key can connect
- The key itself is never sent. The devices verify each other by answering a fresh challenge with the key each time
- Approved devices are told apart by a per-device key pair. Knowing a device's number is not enough to pose as it
- Video and sound travel only between addresses inside the home network. Normally this means it cannot be reached
  from outside, but if you have set up a VPN into your home network, it can be reached through that
- A device connecting for the first time cannot see anything until someone taps "Allow" on the kids' room device
- The kids' room device always shows how many devices are watching
- There is no recording. Video and sound go directly between the devices and are not stored

### What leaves your home

- A third-party service (the public PeerJS server) is used to introduce the devices to each other.
  It sees the devices' IP addresses and the times they connect. Video and sound do not pass through it
- The call number of the kids' room device (a fixed value derived one-way from the key) is also sent to that service.
  Working the key back out of it is not practical
- While voice control is turned on, the microphone sound of the parent's device is sent to the browser vendor's
  speech recognition (Apple, Google and others). Nothing is sent while it is off

### Rules for use

- Tell the people who may be seen or heard (family, visitors, babysitters) that this tool is in use
- Do not use it to film or listen to anyone without their consent. This is illegal in some countries and regions
- This is a tool for checking on your family. It is not a safety device and does not guarantee anyone's safety

### About this tool

Planning and design are by meymao. The code was written in conversation with Claude, an AI made by Anthropic.
It has not been reviewed by a security professional.

### Software used

`index.html` embeds PeerJS (which itself includes webrtc-adapter and a few other libraries) and qrcode-generator. Their licenses are in `THIRD-PARTY-LICENSES.txt`.
The public PeerJS server is used to introduce the devices to each other.
