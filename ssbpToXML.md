==============================================================================

# ssbpToXML

  Copyright(C) Web Technology Corp. All rights reserved.

==============================================================================

## 概要

ssbpToXML は Ss5Converter で出力したsspbファイルをPlayStationMobile SDK等で使用しやすいXML形式に変換するコンバータです。 

ソースファイルを公開していますので自由にカスタマイズすることが可能です。  
コンバータはVisual Studio Express 2013 for Windows Desktopでビルドする事ができます。

- Tools\ssbpToXML.zip：コンバータのWindows用実行ファイルです。
- Build\ssbpToXML：コンバータのソースコードです。
- Players\PlayStationMobile\ssbxforPSM：コンバートしたXMLを使用してアニメを再生するPSM用のサンプルプログラムです。

## ご注意

本ソフトウェアは**評価版**であり、動作検証、評価を目的として配布しているため、
何らかの不具合が含まれている可能性があることをご了承いただいた上で、
ご利用いただきますようお願い致します。

## 使用手順

  - Sprite Studio 5のプロジェクトファイルsspjからSs5Converterを使用してssbpを作成します。

  - XMLへのコンバート

  コマンドプロンプトを起動し、ssbpToXML.exe を実行します。
  第一引数に ssbp のパスを設定します。
  同じフォルダにxmlファイルが作成されます。

  - ゲームへの組み込み

  Players\PlayStationMobile に PlayStationMobile で利用するためのサンプルプログラムが含まれています。

## ツールのビルド方法
Visual Studio Express 2013 for Windows DesktopでssbpConverter.slnを開きビルドしてください。

## [既知の不具合](https://github.com/SpriteStudio/SpriteStudio5-SDK/issues?labels=Converter%2Cbug&page=1&state=open)

## [未対応の課題](https://github.com/SpriteStudio/SpriteStudio5-SDK/issues?labels=Converter&page=1&state=open)

==============================================================================

株式会社ウェブテクノロジ  
http://www.webtech.co.jp/  
Copyright(C) Web Technology Corp.  

==============================================================================

* SpriteStudio, Web Technologyは、株式会社ウェブテクノロジの登録商標です。
* その他の商品名は各社の登録商標または商標です。