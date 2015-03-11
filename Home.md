# ssbpLib v1.0

## 概要

OPTPiX SpriteStudio 5 で制作したアニメーションデータを再生するための情報を作成するアニメータです。
C++で作られたゲームやアプリに使用する事ができます。


ssbpLib自体はファイルの読み込み、描画の機能を持っていません。
ssbpのバイナリデータからアニメーション情報を解析しゲーム側の描画へリクエストを行う部分を担当します。


ssbpファイルの読み込み部分、パーツステータスをもとに描画する部分を環境に合わせて作成していただくことで、プラットフォームに依存せずにOPTPiX SpriteStudio 5 で作成したアニメーションを表示させる事ができます。


## ご注意

本ソフトウェアは**評価版**であり、動作検証、評価を目的として配布しているため、
何らかの不具合が含まれている可能性があることをご了承いただいた上で、
ご利用いただきますようお願い致します。

## サンプルプログラム

DXライブラリでアニメーションを再生するサンプルプログラムを付属していますので移植する際の参考にしてください。
VisualStadioでDXライブラリの設定を行い、sssample.cppファイルと、SSPlayerフォルダをプロジェクトに追加してください。
Resourcesフォルダの中身を実行ファイルと同じ場所か、デバッグ＞作業ディレクトリに設定したフォルダにコピーしてください。


Visual Studio Express 2013 for Windows Desktop、DXライブラリで動作を確認しています。
ssbpとpngがあれば再生する事ができますが、Resourcesフォルダにsspjも含まれています。


SpriteStudio5-SDK\samples\ssbpLib\basic

## 使用手順

1. Ss5Converterを使って再生するデータを変換します。

 [Ss5Converterの使い方はこちらを参照してください](https://github.com/SpriteStudio/SpriteStudio5-SDK/wiki/%E3%82%B3%E3%83%B3%E3%83%90%E3%83%BC%E3%82%BF%E3%81%AE%E4%BD%BF%E3%81%84%E6%96%B9)

 ※コンバーターが更新されていると正しく再生されない可能性があります。最新のコンバーターを使用してください。

1. プログラム側へ組み込みます。

  例として sample.sspj を変換して作られた sample.ssbp に含まれるアニメーションを再生する場合は以下の様になります。
  ```
  #include "SS5Player.h"
  
  // SS5プレイヤーの宣言
  ss::Player *ssplayer;
  ss::ResourceManager *resman;


  //リソースマネージャの作成
  resman = ss::ResourceManager::getInstance();
  //プレイヤーの作成
  ssplayer = ss::Player::create();

  //アニメデータをリソースに追加
  //それぞれのプラットフォームに合わせたパスへ変更してください。
  resman->addData("character_template_comipo\\character_template1.ssbp");
  //プレイヤーにリソースを割り当て
  ssplayer->setData("character_template1");					// ssbpファイル名（拡張子不要）
  //再生するモーションを設定
  ssplayer->play("character_template_3head/stance");		// アニメーション名を指定(ssae名/アニメーション名も可能、詳しくは後述)


  //表示位置を設定
  ssplayer->setPosition(1280/2, 720);
  //スケール設定
  ssplayer->setScale(0.5f, 0.5f);
  //回転を設定
  ssplayer->setRotation(0.0f, 0.0f, 0.0f);
  //透明度を設定
  ssplayer->setAlpha(255);
  //反転を設定
  ssplayer->setFlip(false, false);


  //メインループで呼び出してください。
  ssplayer->update(dt);					//プレイヤーの更新
  ssplayer->draw();						//プレイヤーの描画


  終了処理で resman、player を delete してください。
  //テクスチャの解放
  resman->releseTexture("character_template1");
  //SS5Playerの削除
  delete (ssplayer);
  delete (resman);
  ```

  その他の再生、制御方法についてはサンプルプログラムや SS5Player.hのPlayer クラスのコメントをご覧ください。

## プラットフォーム対応

ssbpLibに含まれる、SS5PlayerPlatform.cpp　には環境に合わせて処理を作成する必要のある関数がまとめられています。
  
- sspjファイルの読み込み 
- テクスチャの作成、解放 
- パーツの表示

を作成環境に合わせてカスタマイズしてください。

## 制限される機能

- カラーブレンドについて
  
  カラーブレンドは独自のシェーダーを作成しないと実現できないと思います。
  サンプルではシェーダーの部分はコメントになっているため、作成する場合はssShader_frag.h、CustomSpriteのコメントとなってるシェーダー処理を参考にしてください。

- Ver.4互換について
  
  Ver.4互換設定には対応しておりません。
  アニメーションのプロジェクトの設定＞互換性にあるVer.4のすべてチェックを外した状態でアニメーションを作成してください。


## [既知の不具合](https://github.com/SpriteStudio/SpriteStudio5-SDK/issues?labels=bug%2CCocos2d-x&page=1&state=open)

## [未対応の課題](https://github.com/SpriteStudio/SpriteStudio5-SDK/issues?labels=Cocos2d-x&page=1&state=open)


## [リファレンス](http://spritestudio.github.io/SpriteStudio5-SDK/ssbpLib/index.html)
