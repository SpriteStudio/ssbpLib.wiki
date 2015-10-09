==============================================================================

# ssbpLib v1.1.0

  Copyright(C) Web Technology Corp. All rights reserved.

==============================================================================

## <a name="abut">概要
OPTPiX SpriteStudio 5 で制作したアニメーションデータを再生するための汎用C++ライブラリです。  
C++で作られたゲームやアプリに使用する事ができます。  

ssbpLib自体はファイルの読み込み、描画の機能を持っていません。  
ssbpのバイナリデータからアニメーション情報を解析しゲーム側の描画へリクエストを行う部分を担当します。  

ssbpファイルの読み込み部分、パーツステータスをもとに描画する部分を環境に合わせて作成していただくことで、プラットフォームに依存せずにOPTPiX SpriteStudio 5 で作成したアニメーションを表示させる事ができます。  

- 免責事項  
本ソフトウェアは**評価版**であり、動作検証、評価を目的として配布しているため、  
何らかの不具合が含まれている可能性があることをご了承いただいた上で、  
ご利用いただきますようお願い致します。  

## <a name="taiou">対応バージョン
過去バージョンについては[対応バージョン一覧](https://github.com/SpriteStudio/ssbpLib/wiki/%E5%AF%BE%E5%BF%9C%E3%83%90%E3%83%BC%E3%82%B8%E3%83%A7%E3%83%B3%E4%B8%80%E8%A6%A7
)を参照してください。  
- 対応するSpriteStudio 5 SDKのバージョン  
OPTPiX SpriteStudio 5 SDK v1.5.0に含まれるSs5Converterで動作確認をしています。  

## （重要）SpriteStudio5.5の対応について
SpriteStudio5.5では機能追加に伴いアニメーションファイルのフォーマットが変更（新機能分の情報が追加）となります。  
  
SSDK v1.4.5では新機能エフェクト機能を使用したアニメーションを使用した場合に、Ss5Converterからssbpファイルを作成するとワーニングの表示を行い、NULLパーツへ変換し出力する事でssbpの互換性を維持します。  
事故を防ぐためにもOPTPiX SpriteStudio 5 SDK v1.4.5に付属されているSs5Converterへ更新していただきますようにお願いいたします。
  
SpriteStudio5.5の新機能に対応したSSDKをv1.5.0、ssbpLibをv1.1.0として、sspbファイルの互換性のない形で作成する予定です。  
プロジェクトの都合などでssbpファイルのフォーマットを変更できない場合はSSDK v1.4.5とssbpLib v1.0.1を継続して使用する事を検討してください。  

## <a name="use">使用手順  
1. Ss5Converterを使ってアニメデータからssbpファイルを作製します。
  Ss5ConverterはSpriteStudio5SDKに含まれています。  
 [こちらを参照してください](https://github.com/SpriteStudio/SpriteStudio5-SDK/wiki/%E3%82%B3%E3%83%B3%E3%83%90%E3%83%BC%E3%82%BF%E3%81%AE%E4%BD%BF%E3%81%84%E6%96%B9)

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

  //---メインループで呼び出してください。---
  ssplayer->update(dt);					//プレイヤーの更新
  ssplayer->draw();						//プレイヤーの描画

  //---終了処理で呼び出してください。---
  終了処理で resman、player を delete してください。
  //テクスチャの解放
  resman->releseTexture("character_template1");
  //SS5Playerの削除
  delete (ssplayer);
  delete (resman);
  ```

  その他の再生、制御方法についてはサンプルプログラムや SS5Player.hのPlayer クラスのコメントをご覧ください。  

## <a name="reference">リファレンス
  再生、制御方法については [SS5Player.h](https://github.com/SpriteStudio/ssbpLib/blob/master/Players/ssbpLib/SS5Player.h) のPlayer クラスのコメントをご覧ください。  

## <a name="sample">サンプルプログラム  
[DXライブラリ](http://homepage2.nifty.com/natupaji/DxLib/)でアニメーションを再生するサンプルプログラムを付属していますので移植する際の参考にしてください。  

VisualStadioでDXライブラリの設定を行い、sssample.cppファイルと、SSPlayerフォルダをプロジェクトに追加してください。  
Resourcesフォルダの中身を実行ファイルと同じ場所か、デバッグ＞作業ディレクトリに設定したフォルダにコピーしてください。  

Visual Studio Express 2013 for Windows Desktop、DXライブラリで動作を確認しています。  
ssbpとpngがあれば再生する事ができますが、Resourcesフォルダにsspjも含まれています。  

samples\DXLibrary\basic  
フォルダにサンプルプログラムが含まれています。  

## <a name="platform">プラットフォーム対応  
ssbpLibに含まれる、SS5PlayerPlatform.cpp　には環境に合わせて処理を作成する必要のある関数がまとめられています。  

- sspjファイルの読み込み 
- テクスチャの作成、解放 
- パーツの表示

を作成環境に合わせてカスタマイズしてください。

- Y座標の原点について
  サンプルでは左上を原点（座標0,0）としていますが、プラットフォームによっては下が原点になる場合があります。  
  SS5Player.cppのvoid Player::setFrame(int frameNo)関数に記述されている次の行を編集してください。  

  ```
float y        = flags & PART_FLAG_POSITION_Y ? (float)-reader.readS16() : (float)-init->positionY;		//上がマイナスなので反転させる
下の様に変更します。
float y        = flags & PART_FLAG_POSITION_Y ? (float)reader.readS16() : (float)init->positionY;
  ```

## <a name="kanren">関連ライブラリ  
- ssbpLib For HSP  
  HSPでssbpを読み込みアニメーションを行うランタイムDLLです。  
  [こちらを参照してください。](https://github.com/SpriteStudio/ssbpLib/wiki/ssbpLibForHSP)  

## <a name="kanren">派生ツール  
- ssbpToXML  
  ssbpをXMLに変換するコンバータです。  
  [こちらを参照してください。](https://github.com/SpriteStudio/ssbpLib/wiki/ssbpToXML)  

## <a name="seigen">制限される機能

- カラーブレンドについて  
  カラーブレンドは独自のシェーダーを作成しないと実現できないと思います。  
  サンプルではシェーダーの部分はコメントになっているため、作成する場合はssShader_frag.h、CustomSpriteのコメントとなってるシェーダー処理を参考にしてください。  

- Ver.4互換について  
  Ver.4互換設定には対応しておりません。  
  アニメーションのプロジェクトの設定＞互換性にあるVer.4のすべてチェックを外した状態でアニメーションを作成してください。  

## <a name="download">ダウンロード
Players フォルダの ssbpLib フォルダの中にソースファイルとヘッダファイルがあります。  
任意のプロジェクトに追加して使用してください。  
[master 版](https://github.com/SpriteStudio/ssbpLib/tree/master/Players/)  
[develop 版](https://github.com/SpriteStudio/ssbpLib/tree/develop/Players/)  

## <a name="inquiry">お問い合わせ

### <a href="https://github.com/SpriteStudio/ssbpLib/labels/question" target="_blank">投稿する前にこちらのFAQをご確認ください。</a>
- (重要)投稿した内容について  
投稿した内容は全て一版に公開されますので個人情報や機密情報を記載しないようにご注意ください。  
各プレイヤー、各ツールにはそれぞれのIssueへ投稿してください。

- 質問をIssueへの書き込むにはGitHubのアカウントが必要です。  
アカウントをお持ちでない場合、[こちら](https://git-scm.com/book/ja/v2/GitHub-%E3%82%A2%E3%82%AB%E3%82%A6%E3%83%B3%E3%83%88%E3%81%AE%E6%BA%96%E5%82%99%E3%81%A8%E8%A8%AD%E5%AE%9A)を参考にアカウントを作成してください。

### <a name="report_issue_bug">不具合を報告する
1. <a href="https://github.com/SpriteStudio/ssbpLib/labels/bug" target="_blank">こちら</a>で既に同じ内容の不具合が無いかご確認ください。  

1. 同じ内容の報告があった場合
 - 何か追加情報がある場合はコメントに書いて下さい。

1. 同じ内容の報告がない場合
 - [New Issue]ボタンを押して新規作成します。
 - 先頭にバージョン番号をvX.X.Xとつけて概要を Title に記入し、
 - 詳細を Leave a comment に記入します。
  - 同じ欄に、ご利用のバージョンを記載
 - [Submit new issue] を押して完了です。

1. 再現データの添付が必要な場合
 - メール添付にて送付してください。
 - 宛て先はウェブテクノロジの専用アドレス `github-spritestudio@webtech.co.jp` になります。
 - <a href="mailto:github-spritestudio@webtech.co.jp?subject=[ssbpLib]Inquiry&body=Issue%20のURL:%0d%0a※issue投稿後のURLをコピーペーストして下さい。">クリックするとメーラーが起動します。</a>
 - **※送信する前に宛先が上記アドレスと相違ないかご確認ください。**
 - **※重要なデータを含んでいる場合は、.zip を暗号化し、パスワードは別途お知らせください。**

### <a name="report_issue_question">質問を投稿する
1. <a href="https://github.com/SpriteStudio/ssbpLib/labels/question" target="_blank">こちら</a>で既に同じ内容の質問が無いかご確認ください。  

1. 同じ内容の質問があった場合
 - 何か追加情報がある場合はコメントに書いて下さい。

1. 同じ内容の質問がない場合
 - [New Issue]ボタンを押して新規作成します。
 - 先頭にバージョン番号をvX.X.Xとつけて概要を Title に記入し、
 - 詳細を Leave a comment に記入して、
 - [Submit new issue] を押して完了です。

### <a name="report_issue_request">要望を投稿する
1. <a href="https://github.com/SpriteStudio/ssbpLib/labels/request" target="_blank">こちら</a>で既に同じ内容の要望が無いかご確認ください。  

1. 同じ内容の要望があった場合
 - 何か追加情報がある場合はコメントに書いて下さい。

1. 同じ内容の要望がない場合
 - [New Issue]ボタンを押して新規作成します。
 - 先頭にバージョン番号をvX.X.Xとつけて概要を Title に記入し、
 - 詳細を Leave a comment に記入して、
 - [Submit new issue] を押して完了です。

### 旧バージョンのドキュメントについて
[SpriteStudioArchiveをご参照ください。](https://github.com/SpriteStudioArchive)  

==============================================================================

株式会社ウェブテクノロジ  
http://www.webtech.co.jp/  
Copyright(C) Web Technology Corp.  

==============================================================================

* SpriteStudio, Web Technologyは、株式会社ウェブテクノロジの登録商標です。
* その他の商品名は各社の登録商標または商標です。