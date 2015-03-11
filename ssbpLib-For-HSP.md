==============================================================================

# ssbpLib For HSP　v1.0.0

  Copyright(C) Web Technology Corp. All rights reserved.

==============================================================================

## 概要

OPTPiX SpriteStudio 5 で作成したアニメーションをHSP（http://hsp.tv/
）で再生するサンプルプログラムです。

SpriteStudio5-SDK(https://github.com/SpriteStudio/SpriteStudio5-SDK
)に含まれるSs5Converterを使用してsspjからsspbを作成します。

 [Ss5Converterの使い方はこちらを参照してください](https://github.com/SpriteStudio/SpriteStudio5-SDK/wiki/%E3%82%B3%E3%83%B3%E3%83%90%E3%83%BC%E3%82%BF%E3%81%AE%E4%BD%BF%E3%81%84%E6%96%B9)  
 ※コンバーターが更新されていると正しく再生されない可能性があります。最新のコンバーターを使用してください。

	
作成したssbpと画像ファイルをゲームのリソースフォルダに置きSS5PlayerDllを使用して読み込みます。
SS5PlayerDllからアニメーションのステータスを取得してHSP側で表示を行います。
	
DLL内部には32個のアニメプレイヤーを持っており、プレイヤー番号を指定して各プレイヤーを操作します。
プレイヤー数を増やす場合はSS5PlayerDll.cppに定義されているSSPLAYER_MAXを変更してください。
	
※サンプルプログラムの制限
未対応アトリビュート

　X回転、Y回転、カラーブレンド、頂点変形、Xサイズ(出力しているがサンプルプログラムが未対応)、Yサイズ(出力しているがサンプルプログラムが未対応)
　UXX移動、UVY移動、UV回転、UXXスケール、UVYスケール、ユーザーデータ、インスタンスアニメ

サンプルではパーツのブレンド方法には対応していません。
データは出力しているので、必要であれば各自対応してください。

サンプルでは32bitのpngを使用していますが、16bit等の画像を使用しHSPの標準命令で表示すれば動作速度は格段に早くなると思います。
必要に応じてステータスから表示部を作成してください。

pngの表示にArtlet2Dを使用しています。

SS5PlayerDll.dllはVisual Studio 2013 Express for Windows Desktopで作成されています。
必要に合わせてDLL側に関数を追加してください。


## ご注意

本ソフトウェアは**評価版**であり、動作検証、評価を目的として配布しているため、
何らかの不具合が含まれている可能性があることをご了承いただいた上で、
ご利用いただきますようお願い致します。

## 取得方法
SpriteStudio5-SDK\samples\hspフォルダに格納されています。

- SS5Player：アニメを再生するためのHSPのサンプルプログラムです。
- SS5PlayerDll：HSPから利用するDLLのソース一式です。

## DLLビルド方法
SS5PlayerDllに含まれるSS5PlayerDll.slnをVisual Studio 2013 Express for Windows Desktopで開きビルドしてください。


## [既知の不具合](https://github.com/SpriteStudio/SpriteStudio5-SDK/issues?labels=bug%2CCocos2d-x&page=1&state=open)

## [未対応の課題](https://github.com/SpriteStudio/SpriteStudio5-SDK/issues?labels=Cocos2d-x&page=1&state=open)


## リファレンス
SS5Playerフォルダにあるreadme.txtを参照してください。