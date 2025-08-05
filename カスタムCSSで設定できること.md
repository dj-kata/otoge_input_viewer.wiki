本ツールでは同梱のhtmlをOBS上で表示することを想定していますが、
主要なパーツのデザインをカスタムCSSから変更することができます。  
ブラウザソースをダブルクリックしてプロパティ画面を表示し、カスタムCSSの部分に設定したいパラメータを書き込むことで設定できます。
![image](https://github.com/user-attachments/assets/11875260-4973-4641-98e7-209ffa61e7b8)

変更可能な設定は以下の通り。
```css
.background{
    /* 背景画像を設定する場合は以下から */
    background-color: rgba(0,0,0,0.8); /* デフォルトでは背景を少し暗くしている。完全に透明にしたいなら0.8→0.0にするとよい */
    background-image: url("htmlフォルダ内に置いたファイル名やインターネット上のURL");
}
:root{
    /* 鍵盤やスクラッチなどで使う共通の枠線 */
    --border-common: #ccc solid 4px;
    /* 鍵盤ごとリリース速度表示のon/off (0:off, 1:on) */
    --disp-release-eachkey:1;
    /* リリース速度表示(鍵盤ごと)の色 */
    --color-release-eachkey: #aaa;
    /* リリース速度表示(total)の色 */
    --color-release-total: #dff;
    /* 密度表示の色 */
    --color-density: #dff;
    /* ノーツ数表示の色 */
    --color-notes: #fee;
    /* リリース速度表示(鍵盤ごと)のフォントサイズ */
    --font-size-release-eachkey: 32px;
    /* リリース速度表示(total)のフォントサイズ */
    --font-size-release-total: 32px;
    /* 密度表示のフォントサイズ */
    --font-size-density: 32px;
    /* ノーツ数表示のフォントサイズ */
    --font-size-notes: 32px;
    /* 鍵盤を押していないときの背景色 */
    --bg-keys-off: rgba(0,0,0, 0.98);
    /* スクラッチを回していないときの背景色 */
    --bg-scratch-off: rgba(0,0,0, 0.98);
    /* 皿外側領域の色0 */
    --bg-outer-scratch0: rgba(112,112,112, 0.98);
    /* 皿外側領域の色1 */
    --bg-outer-scratch1: rgba(160,160,160, 0.98);
    /* 鍵盤を押した時のエフェクトで使う内側の色 */
    --bg-on-inner: rgba(255,255,255, 0.98);
    /* 鍵盤を押した時のエフェクトで使うメインの色 */
    --bg-on-main: rgba(170, 221, 255, 0.98);
    /* 鍵盤を押した時のエフェクトで使うサブの色(SDVXのFXとか右つまみとかで使用) */
    --bg-on-sub: rgba(255,34,120,0.98);
    /* 1なら左皿をLR2モードにする */
    --scratch-left-lr2-mode: 0;
    /* 1なら右皿をLR2モードにする */
    --scratch-right-lr2-mode: 0;
    /* 鍵盤に表示するリリース値を整数に丸める */
    --release-eachkey-int: 0;

    /* ***鍵盤ごとの個別リリース関連設定*** */
    /* リリース値小～中の境界値 */
    --threshold-release-low: 65.0;
    /* リリース値中～大の境界値 */
    --threshold-release-high: 80.0;
    /* 鍵盤の枠線の幅(0なら非表示) */
    --outline-release-width: 0px;
    /* 鍵盤の枠線のオフセット(widthと同じ幅で負の値にするとよい) */
    --outline-release-offset: -8px;
    /* リリース値小の場合の色 */
    --outline-release-low: #5fa solid var(--outline-release-width); /*アウトラインの色*/
    --color-release-eachkey-low: #aaa; /*文字色*/
    /* リリース値中の場合の色 */
    --outline-release-mid: #ffa solid var(--outline-release-width); /*アウトラインの色*/
    --color-release-eachkey-mid: #aaa; /*文字色*/
    /* リリース値大の場合の色 */
    --outline-release-high: #f22 solid var(--outline-release-width); /*アウトラインの色*/
    --color-release-eachkey-high: #aaa; /*文字色*/
}
```

# ユースケース
カスタマイズ項目が多すぎるので、よく使いそうなケースのみ記載します。
余白を調整する際には、以下のどちらかで行ってください。(READMEにはデフォルト設定時の推奨サイズを記載していますが、カスタマイズすると変わる場合がある)

- ブラウザソースの幅・高さによる調整(ちょうどよくなる数字を探して設定)
- Alt+マウスクリックによるトリミング

## デフォルト設定
<img width="627" height="328" alt="image" src="https://github.com/user-attachments/assets/7f39929e-7d47-43a2-b30d-bc040ddca74e" />

```css
body { background-color: rgba(0, 0, 0, 0); margin: 0px auto; overflow: hidden; }
```

## リリース表示周りをカスタマイズした設定
<img width="605" height="321" alt="image" src="https://github.com/user-attachments/assets/6eda066d-e75e-4f1d-80ab-8e899bfec2a6" />

鍵盤ごとリリース表示に対する色付け(枠線・数値)、鍵盤ごとリリース表示の整数部分のみ化をしています。
枠線(outline)についてはデフォルトで太さ0としており、1以上の値を設定することで有効化されます。8pxがおすすめ。
リリース表示の色付けについては小・中・大の3領域で分けていますが、各境界の値も変更できます。(デフォルト:65.0、80.0)

```css
body { background-color: rgba(0, 0, 0, 0); margin: 0px auto; overflow: hidden; }
.background{ /* 背景画像 */
    background-image: linear-gradient(rgba(0,0,0,0.65),rgba(0,0,0,0.65)),url(naoki.jpg); 
}
:root {
    /* 鍵盤を押していないときの背景色 */
    --bg-off: rgba(0,0,0, 0.35);
    /* 鍵盤を押した時のエフェクトで使う内側の色 */
    --bg-on-inner: rgba(255,255,255, 0.55);
    /* 鍵盤を押した時のエフェクトで使うメインの色 */
    --bg-on-main: rgba(170, 221, 255, 0.95);
    /* 鍵盤を押した時のエフェクトで使うサブの色(SDVXのFXとか右つまみとかで使用) */
    --bg-on-sub: rgba(255,34,120,0.55);

    /* ***鍵盤ごとの個別リリース関連設定*** */
    /* リリース値小～中の境界値 */
    --threshold-release-low: 65.0;
    /* リリース値中～大の境界値 */
    --threshold-release-high: 80.0;

    --outline-release-width: 8px;
    --color-release-eachkey-low: #2a7;
    --color-release-eachkey-mid: #aa7;
    --color-release-eachkey-high: #a22;
    /* 鍵盤ごとのリリース値を整数部のみにする */
    --release-eachkey-int: 1;
}
```

## リリースの色付けをしつつスリムなレイアウトにする
<img width="256" height="161" alt="image" src="https://github.com/user-attachments/assets/8f2eddc6-7a08-40dd-bb56-519d7fa551c2" />

上の設定に加えて、下記を変更することで、小さくしても文字が見やすいようにしたレイアウトです。

- ノーツ数を大きくする
- 鍵盤を少し小さくする
- 統計情報のフォントを変更する(DSEG14 classic Regular)
- 基本の枠線を少し赤くする(#ffeeee)

このレイアウトの場合、幅600，高さ370で余白がちょうどよくなります。

```css
body { background-color: rgba(0, 0, 0, 0); margin: 0px auto; overflow: hidden; }
.background{
    background-image: linear-gradient(rgba(0,0,0,0.65),rgba(0,0,0,0.65)),url(naoki.jpg); 
}
table.info{
    padding-top: 40px;
}
.btn{
    width: 50px;
    height: 85px;
}
:root {
    --font-size-notes: 45px;
    --scratch-right-lr2-mode:0;
    /* 鍵盤やスクラッチなどで使う共通の枠線 */
    --border-common: #fee solid 5px;
    /* 鍵盤ごとリリース速度表示のon/off */
    --disp-release-each-key:1;
    /* 鍵盤を押していないときの背景色 */
    --bg-off: rgba(0,0,0, 0.35);
    /* 鍵盤を押した時のエフェクトで使う内側の色 */
    --bg-on-inner: rgba(255,255,255, 0.55);
    /* 鍵盤を押した時のエフェクトで使うメインの色 */
    --bg-on-main: rgba(170, 221, 255, 0.95);
    /* 鍵盤を押した時のエフェクトで使うサブの色(SDVXのFXとか右つまみとかで使用) */
    --bg-on-sub: rgba(255,34,120,0.55);

    /* ***鍵盤ごとの個別リリース関連設定*** */
    /* リリース値小～中の境界値 */
    --threshold-release-low: 65.0;
    /* リリース値中～大の境界値 */
    --threshold-release-high: 80.0;
    --outline-release-width: 8px;
    --color-release-eachkey-low: #2a7;
    --color-release-eachkey-mid: #aa7;
    --color-release-eachkey-high: #a22;
    --release-eachkey-int: 1;
    /* ノーツ数の色を変更 */
    --color-notes: #ff0
}
/* 統計情報のフォントを変更 */
release{
    font-family: "DSEG14 classic Regular";
}
notes{
    font-family: "DSEG14 classic Regular";
}
density{
    font-family: "DSEG14 classic Regular";
}
```

## 背景画像を設定する
以下のように背景画像を設定することができます。  
<img src="https://github.com/user-attachments/assets/90ca18f6-c383-4c9c-98ec-b0709ff94226" width=500px>  

以下の手順で設定できます。
1. ```html```フォルダ内に背景画像を置く。(ここでは、ファイル名を```bg.png```とします。)
2. ディスプレイ表示用のブラウザソースをダブルクリックし、カスタムCSSに以下を追加してOKをクリック。

```css
.background{
    background-image: url("./bg.png");
}
```
ちなみに、背景画像を少し暗くしたい場合は以下にするとできます。
rgba(0,0,0,0.65)の4つ目が不透明度で、この値が大きいほど暗くなります。適宜調整してください。
```css
.background{
    background-image: linear-gradient(rgba(0,0,0,0.65),rgba(0,0,0,0.65)),url(bg.png);
}
```
![image](https://github.com/user-attachments/assets/96d26157-6f8f-4046-9c75-170737ac9876)

## 鍵盤ごとのリリース時間表示を消す
以下だけで可能です。
```css
:root{
    --disp-release-each-key:0;
}
```

## PHOENIX WANの皿をLR2モードで使う
PHOENIX WANのLR2モード(E1+E2+5鍵で切り替え)にも対応しています。
以下のカスタムCSSを設定してください。
```css
:root{
    /* 1なら左皿(1P側)をLR2モードにする */
    --scratch-left-lr2-mode: 1;
    /* 1なら右皿(2P側)をLR2モードにする */
    --scratch-right-lr2-mode: 1;
}
```