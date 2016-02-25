# About waifu2x

Welcome to the waifu2x-c-c-with-bat wiki!

ここでは、waifu2xの使用上気になったことや忘れそうになったことをつらつら書いていきます。

batchファイルの使い方が書いてあるわけではありません・・・というか最新版のReadmeを見たらわかるんじゃないかと思います。

#### 参考:私の環境

第二世代なCorei5

Windows10Homeにした。結構快適

Qosmioの画面一体型PC

よって追加GPU なし

***

- superノイズ除去
 - nagadomi氏がTwitterに書かれておりましたが、v0.9のモデルを利用しています。
 - batchではわけあって"super\animeなんとか"ではなく"super-animeなんとか"という指定方法になっています。

***

- converterとcaffeの違い
 - converterはconvertしかできませんが、その代わり(私の環境では)めちゃくちゃ速いです。**_だから、batch処理で多くのことを可能にしたかったのです。_**
   - つまり、このbatはconverterのために作られたのかも。
   - でも、caffeもファイル/フォルダ混合入力が使えるようになります。
 - converterの威力を知っているとcaffeがめちゃくちゃ遅く感じます。ただ、caffeはNvidia gpuでは速いと聞くのでそうなのかもしれませんが、私は**CPUでのみの変換であればconverterを使うことをお勧めします**。
   - caffeの分割を適正なものにしてあげればさらにスピードアップは望めると思いますが・・・。でも、tankamura氏は分割についてよく研究されているらしいので、やっぱりconverterを使うのがいいかなと。

***

- 入力できる画像の種類(converterの場合)

> OpenCVのimreadが読めるフォーマット(png,bmp,jpeg,tiff等)なら読める。

> imreadはシグネチャで判定してるので拡張子は見てない。

> https://twitter.com/tanakmura/status/686974441184571392

> 2016, 1月 12

とのこと。つまり

> Windows bitmaps - *.bmp, *.dib （常にサポートされます）

> JPEG files - *.jpeg, *.jpg, *.jpe （ 注意2 を参照してください）

> JPEG 2000 files - *.jp2 （ 注意2 を参照してください）

> Portable Network Graphics - *.png （ 注意2 を参照してください）

> Portable image format - *.pbm, *.pgm, *.ppm （常にサポートされます）

> Sun rasters - *.sr, *.ras （常にサポートされます）

> TIFF files - *.tiff, *.tif （ 注意2 を参照してください）

> 注意2はmac用なので必要ない(ひどい)

> http://opencv.jp/opencv-2svn/cpp/reading_and_writing_images_and_video.html

が入出力できるらしい。

- caffeの場合
  - わかりませんでした。でも無難なのを投入すればいいんじゃないでしょうか。

***

- cmykのjpegを突っ込んだ場合
 - 二つとも正しく動いてくれました。

***

- 新版と旧版[super]、animeスタイルアートモデルとphotoモデルってどう違うの？
 - githubの仕様に便乗して、https://github.com/tamaina/waifu2x/commits/11fcce0e9c56a033bccb20075641c532ce8d7dbc/images/hikaku/lena_waifu2x.png をご用意しました。Swipe機能で各自でご確認ください。