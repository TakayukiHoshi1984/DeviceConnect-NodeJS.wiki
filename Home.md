## 目次
* [1\.　はじめに](#section1)
* [2\.　動作環境](#section2)
* [3\.　準備](#section3)
* [3\.1\.　nodebrewのインストール](#section3-1)
* [3\.2\.　USBマイクの設定](#section3-2)
* [3\.3\.　カメラの有効化](#section3-3)
* [3\.4\.　mjpg_streamerのインストール](#section3-4)
* [3\.5\.　DeviceConnect-NodeJSのチェックアウト](#section3-5)
* [3\.6\.　Device Connect Managerのインストール](#section3-6)
* [3\.7\.　Hostデバイスプラグインのインストール](#section3-7)
* [4\.　DeviceConnectの起動](#section4)


## <a name="section1">1. はじめに</a>
本ドキュメントは、DeviceConnect-NodeJSを動作させるためのRaspberry Piの環境設定について解説します。<br>
OSのインストール・Firmwareのアップデート・WiFi接続・HDの容量拡張などは、基本的な部分であるため、説明を省きます。

## <a name="section2">2. 動作環境</a>
・Hardware: Raspberry Pi2 Model B Board<br>

・OS: Raspbian<br>
No LSB modules are available.<br>
Distributor ID:	Raspbian<br>
Description:	Raspbian GNU/Linux 8.0 (jessie)<br>
Release:	8.0<br>
Codename:	jessie<br>
<br>
・Node.js<br>
v5.1.0

## <a name="section3">3. 準備</a>

### <a name="section3-1">3.1. nodebrewのインストール
NodeJSを管理するソフトとして、nodebrewを使用します。
nodebrewのインストールは以下のようにしてください。

```
$ curl -L git.io/nodebrew | perl - setup
```

.bashrcなどに、以下のように環境変数の設定をしてください。

```
export PATH=$HOME/.nodebrew/current/bin:$PATH
```

NodeJSのインストールをします。
バージョンは、5.1.0にしています。

```
$ nodebrew install-binary 5.1.0
fetch: http://nodejs.org/dist/v5.1.0/node-v5.1.0-linux-arm-pi.tar.gz
######################################################################## 100.0%
Install successful
$ nodebrew use 5.1.0
use v5.1.0
$ node -v
v5.1.0
```

### <a name="section3-2">3.2. USBマイクの設定</a>
USBマイクをRaspberryPiに接続します。
その後、以下のファイルを編集します。

```
$ sudo nano /lib/modprobe.d/aliases.conf 
```

以下のように、snd-usb-audioを-2から0に変更します。

```
options snd-usb-audio index=-2
↓ 
options snd-usb-audio index=0
```

次に、以下の文字列を追加します。

```
options snd-usb-audio nrpacks=1
```

その後rebootし、再起動する。

以下のコマンドを実行することで/dev/dspが認識されます。

```
$ sudo modprobe snd_pcm_oss
```

以下のコマンドにより、USBに切り替わっているかを確認してください。
一番上に、snd-usb-audioが来ていれば成功です。

```
$ cat /proc/asound/modules
```

### <a name="section3-3">3.3. カメラの有効化
RaspberryPiでカメラを有効化してください。

```
$ sudo raspi-config
```
すると、設定画面が起動するので、「Enable Camera」を有効にし、Raspberry Piを再起動してください。
設定画面を終了することでRaspberryPiが再起動します。


### <a name="section3-4">3.4. mjpg_streamerのインストール</a>
NodeJS版HostのPreviewの動作をmjpg_streamerに行わせます。
そのために<a href="https://github.com/jacksonliam/mjpg-streamer">mjpg_streamer</a>のインストールを行ってください。


まず、必要なライブラリのインストールを行います。

```
$ sudo apt-get install git cmake
```

mjpg_streamerを以下のようにダウンロードしてから、ビルドを行ってください。<br>
そして、どこのディレクトリにいてもmjpg_streamerコマンドが使用できる状態にしておいてください。

```
$ git clone https://github.com/jacksonliam/mjpg-streamer.git
$ cd mjpg-streamer/mjpg-streamer-experimental
$ mkdir _build
$ cd _build
$ cmake ..
$ make
$ sudo make install
```

### <a name="section3-5">3.5. DeviceConnect-NodeJSのチェックアウト</a>

Raspberry Pi上の任意の場所にDeviceConnect-NodeJSをチェックアウトします。
```
$ git clone https://github.com/DeviceConnect/DeviceConnect-NodeJS
```

以下、チェックアウト先のパスを &lt;DeviceConnect-NodeJS&gt; と表記します。

### <a name="section3-6">3.6. Device Connect Managerのインストール</a>

下記のコマンドを実行し、Device Connect Managerの依存関係を解決してください。

```
$ cd <DeviceConnect-NodeJS>/packages/deviceconnect-manager
$ npm install
```

### <a name="section3-7">3.7. Hostデバイスプラグインのインストール</a>

下記のコマンドを実行し、Hostデバイスプラグインの依存関係を解決してください。

```
$ cd <DeviceConnect-NodeJS>/packages/deviceconnect-plugin-host
$ npm install
```

次に、下記のコマンドを実行し、音声取得用Addonをビルドしてください。

```
$ npm install -g node-gyp
$ cd profile
$ node-gyp configure
$ node-gyp build
```

## <a name="section4">4. DeviceConnectの起動確認</a>

```
$ cd <DeviceConnect-NodeJS>/packages/deviceconnect-manager
$ npm start
```
上記コマンドを実行し、下記のメッセージが出力されていれば起動完了です。

```
Device Connect Manager is running on:
    - http://localhost:4035
```