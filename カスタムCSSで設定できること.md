本ツールでは同梱のhtmlをOBS上で表示することを想定していますが、
主要なパーツのデザインをカスタムCSSから変更することができます。
ブラウザソースをダブルクリックしてプロパティ画面を表示し、カスタムCSSの部分に設定したいパラメータを書き込むことで設定できます。
![image](https://github.com/user-attachments/assets/11875260-4973-4641-98e7-209ffa61e7b8)

:contents:

変更可能な設定は以下の通り。
```css
.background{
    /* 背景画像を設定する場合は以下から */
    background-image: url("htmlフォルダ内に置いたファイル名やインターネット上のURL");
}
:root{
    /* 鍵盤やスクラッチなどで使う共通の枠線 */
    --border-common: #ccc solid 4px;
    /* 鍵盤ごとリリース速度表示のon/off (0:off, 1:on)*/
    --disp-release-each-key:1;
    /* 鍵盤ごとリリース速度表示の色 */
    --color-release-eachkey: #aaa;
    /* 鍵盤ごとリリース速度表示の色 */
    --color-release-total: #dff;
    /* 密度表示の色 */
    --color-density: #dff;
    /* ノーツ数表示の色 */
    --color-notes: #fee;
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
}
```

# ユースケース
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