==============================================================================

# ssbpToXML

  Copyright(C) Web Technology Corp. All rights reserved.

==============================================================================

## 概要
ssbpToXML は Ss5Converter で出力したsspbファイルをC#等で使用しやすいXML形式に変換するコンバータです。
　  
ソースファイルを公開していますので自由にカスタマイズすることが可能です。  
コンバータはVisual Studio Express 2013 for Windows Desktopでビルドする事ができます。  

- 免責事項  
本ソフトウェアは**評価版**であり、動作検証、評価を目的として配布しているため、
何らかの不具合が含まれている可能性があることをご了承いただいた上で、
ご利用いただきますようお願い致します。

## 使用手順
1. Ss5Converterを使ってアニメデータからsspbファイルを作製します。  
  Ss5ConverterはSpriteStudio5SDKに含まれています。  
 [こちらを参照してください](https://github.com/SpriteStudio/SpriteStudio5-SDK/wiki/%E3%82%B3%E3%83%B3%E3%83%90%E3%83%BC%E3%82%BF%E3%81%AE%E4%BD%BF%E3%81%84%E6%96%B9)

 ※コンバーターが更新されていると正しく再生されない可能性があります。最新のコンバーターを使用してください。

2. XMLへのコンバート  
  コマンドプロンプトを起動し、ssbpToXML.exe を実行します。  
  第一引数に ssbp のパスを設定します。  
  例：  
     ssbpToXML.exe C:\xxx\sample.ssbp  
　  
  ssbpファイルのフォルダにsample.xmlファイルが作成されます。  

3. ゲームへの組み込み  
  PlayStationMobile で利用するためのサンプルプログラムを公開しています。  
  [こちらを参照してください。](https://github.com/SpriteStudio/SS5PlayerForPlayStationMobile/wiki)

## XMLファイルのカスタマイズ    
  main.cppファイルのoutputdata関数でXML用のテキストを出力しています。  
  出力するアトリビュート情報を追加したい場合はpartdata[idx]の内容を出力してください。  

## 取得方法  
- Tools\ssbpToXML.zip：コンバータのWindows用実行ファイルです。  
- ssbpToXML：コンバータのソースコードです。  

## ツールのビルド方法
Visual Studio Express 2013 for Windows DesktopでssbpConverter.slnを開きビルドしてください。


==============================================================================

株式会社ウェブテクノロジ  
http://www.webtech.co.jp/  
Copyright(C) Web Technology Corp.  

==============================================================================

* SpriteStudio, Web Technologyは、株式会社ウェブテクノロジの登録商標です。
* その他の商品名は各社の登録商標または商標です。