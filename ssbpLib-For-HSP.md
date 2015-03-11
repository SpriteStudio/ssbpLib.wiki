==============================================================================

# ssbpLib For HSP　v1.0.0

  Copyright(C) Web Technology Corp. All rights reserved.

==============================================================================

## 概要
OPTPiX SpriteStudio 5 で作成したアニメーションを[HSP](http://hsp.tv/)で再生するための拡張ランタイムライブラリです。  
HSP用Dllを作成するソースとHSPで利用するためのサンプルプログラムが含まれています。  

## 使い方
1. Ss5Converterを使ってアニメデータからsspbファイルを作製します。
  Ss5ConverterはSpriteStudio5SDKに含まれています。  
 [こちらを参照してください](https://github.com/SpriteStudio/SpriteStudio5-SDK/wiki/%E3%82%B3%E3%83%B3%E3%83%90%E3%83%BC%E3%82%BF%E3%81%AE%E4%BD%BF%E3%81%84%E6%96%B9)

 ※コンバーターが更新されていると正しく再生されない可能性があります。最新のコンバーターを使用してください。

2. 作成したssbpと画像ファイルをゲームのリソースフォルダに置きSS5PlayerDllを使用して読み込みます。  
SS5PlayerDllからアニメーションのステータスを取得してHSP側で表示を行います。  
　  
DLL内部には32個のアニメプレイヤーを持っており、プレイヤー番号を指定して各プレイヤーを操作します。  
プレイヤー数を増やす場合はSS5PlayerDll.cppに定義されているSSPLAYER_MAXを変更してDLLを作成してください。  
	
## サンプルプログラムの制限
  - 未対応アトリビュート
X回転、Y回転、カラーブレンド、頂点変形、Xサイズ(出力しているがサンプルプログラムが未対応)、Yサイズ(出力しているがサンプルプログラムが未対応)  
　UXX移動、UVY移動、UV回転、UXXスケール、UVYスケール、ユーザーデータ、インスタンスアニメ  

  - ブレンド
サンプルではパーツのブレンド方法には対応していません。
データは出力しているので、必要であれば各自対応してください。

  - 画像フォーマット
  サンプルでは32bitのpngを使用していますが、16bit等の画像を使用しHSPの標準命令で表示すれば動作速度は格段に早くなると思います。  

  - 使用ライブラリ
pngの表示に[Artlet2D](http://sprocket.babyblue.jp/html/hsp_artlet2d.htm)を使用しています。

## DLLのビルド環境
SS5PlayerDll.dllはVisual Studio 2013 Express for Windows Desktopで作成されています。
必要に合わせてDLL側に関数を追加してください。

## ご注意

本ソフトウェアは**評価版**であり、動作検証、評価を目的として配布しているため、
何らかの不具合が含まれている可能性があることをご了承いただいた上で、
ご利用いただきますようお願い致します。

## 取得方法
\samples\hspフォルダに格納されています。

- samples/HSP/SS5Player：アニメを再生するためのHSPのサンプルプログラムです。
- Players/ssbpLibForHSP/SS5PlayerDll：HSPから利用するランタイムDLLのソース一式です。

## DLLビルド方法
SS5PlayerDllに含まれるSS5PlayerDll.slnをVisual Studio 2013 Express for Windows Desktopで開きビルドしてください。


## DLLリファレンス
samples/HSP/SS5Player/SS5Playerフォルダにある[readme.txt](https://github.com/SpriteStudio/sspbLib/blob/master/samples/HSP/SS5Player/readme.txt)を参照してください。