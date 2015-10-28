==============================================================================

# ssbpLib v1.1.1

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
SpriteStudio5.5ではエフェクト機能の追加に伴いアニメーションファイルのフォーマットが変更となりました。  
ssbpLib、v1.1.0ではSSDK v1.5.x系に含まれるエフェクト機能に対応したssbpファイルを使用します。  
v1.0.x系とsspbファイルの互換性がありません。プロジェクトの都合などでssbpファイルのフォーマットを変更できない場合はSSDK v1.4.5とssbpLib v1.0.1を継続して使用する事を検討してください。  

## ssbpLib Ver1.1.0の変更点
- SS5.5に搭載されたエフェクト機能に対応しました。  
 エフェクトのパラメータを動的に加算して動作する性質上、順再生中のみ正しく再生されます。  
  
- 参照セルの動的差し替え機能が付きました  
 setPartCell関数によってゲーム側から特定パーツのセルをssceに登録されている別のセルに差し替える事ができます。  

- 頂点バッファの情報を見直し、3D描画との相性を高めました。
 state.quadに格納されている頂点情報を3D描画時の頂点情報に利用する事ができます。  

## ssbpLib Ver1.0.x系からVer1.1.x系に移行する場合の注意点  
- DXライブラリの3Dを利用したスプライト描画を行ったため画面上の原点位置が変更となりました。   
 左下が原点となり上方向が正方向となります。(0,0)にプレイヤーを配置すると左下に表示されます。  
 左上を原点とする場合はつぎの方法があります。  
  - SS5Player.hに定義された#define UP_MINUSを有効にする。  
    - サンプルではDXライブラリの2Dスプライト機能を使用して描画するので再現度が落ちます。（DXライブラリ固有の仕様によるものです）
    - 定義を有効にした上で画面の高さから引いた値に描画座標を変換する事で3D機能を使用して描画を行うことができると思います。  
  - setPosition内で高さから設定座標を引いた値を設定する。  
    - プレイヤーには画面のサイズは保持していないため、ゲーム側から画面のサイズを保持させる等の改造が必要になります。  

- ソースファイルの構成が変更になりました。  
1.0.x系ではcommonフォルダに含まれていたssplayer_matrix.cpp、ssplayer_matrix.hがcommon\Animator\に移動となりました。
単純に上書きしてしまうとssplayer_matrixのソースファイルやリンクが残りビルドが出来なくなります。  
プロジェクトの構成を再設定してください。  

- 一部インタフェースが変更になりました。  
pauseがanimePauseに変更になりました。  
resumeがanimeResumeに変更になりました。  

## <a name="use">使用手順  
1. Ss5Converterを使ってアニメデータからssbpファイルを作製します。
  Ss5ConverterはSpriteStudio5SDKに含まれています。  
 [こちらを参照してください](https://github.com/SpriteStudio/SpriteStudio5-SDK/wiki/%E3%82%B3%E3%83%B3%E3%83%90%E3%83%BC%E3%82%BF%E3%81%AE%E4%BD%BF%E3%81%84%E6%96%B9)

 ※コンバーターが更新されていると正しく再生されない可能性があります。最新のコンバーターを使用してください。  

2. プロジェクトへファイルを追加します。
  本リポジトリに含まれるSSPlayerフォルダ以下のファイルをプロジェクトへ追加します。
  SSPlayerフォルダに含まれるフォルダ構成のまま追加してください。  
  ゲーム側で#include "SS5Player.h"を行うとプレイヤークラスを使用する事ができます。  


3. プログラム側へ組み込みます。  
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
  ssplayer->setData("character_template1");			// ssbpファイル名（拡張子不要）
  //再生するモーションを設定
  ssplayer->play("character_template_3head/stance");		// アニメーション名を指定(ssae名/アニメーション名)

  //表示位置を設定
  ssplayer->setPosition(1280/2, 720/2);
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
  ssplayer->draw();					//プレイヤーの描画

  //---終了処理で呼び出してください。---
  終了処理で resman、player を delete してください。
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
  サンプルでは左下を原点（座標0,0）として上方向がプラスとなっています。上方向をマイナスとして描画する場合、 
  SS5Player.hに定義されている#define UP_MINUSを有効にしてください。  

- 文字コードについて  
  ソースコードはUTF-8(CRLF)で記述されています。使用する環境に合わせて文字コードを保存しなおして使用してください。  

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
  サンプルではカラーブレンド乗算のみ対応しています。それ以外のカラーブレンド方法を利用する場合は独自のシェーダーを作成しないと実現できないと思います。  
  サンプルではシェーダーの部分はコメントになっているため、作成する場合はssShader_frag.h、CustomSpriteのコメントとなってるシェーダー処理を参考にしてください。  

- XY回転について
  内部的には座標の計算は行っていますが描画に反映させていません。

- Ver.4互換について  
  Ver.4互換設定には対応しておりません。  
  アニメーションのプロジェクトの設定＞互換性にあるVer.4のすべてチェックを外した状態でアニメーションを作成してください。  

- DXライブラリでの色合いについて
  不透明度が設定されたパーツの色合いがSpeiteStudio上と異なります。  
  適用している不透明度の値は同じようなので、色合いの違いについてはDXライブラリ特有の仕様となります。  

## <a name="download">ダウンロード
Players フォルダの ssbpLib フォルダの中にソースファイルとヘッダファイルがあります。  
任意のプロジェクトに追加して使用してください。  
[master 版](https://github.com/SpriteStudio/ssbpLib/tree/master/Players/)  
[develop 版](https://github.com/SpriteStudio/ssbpLib/tree/develop/Players/)  

## <a name="inquiry">お問い合わせ

### <a href="https://github.com/SpriteStudio/ssbpLib/issues" target="_blank">まずこちらのリンクからIssuesページを開き過去に投稿されたFAQをご確認ください。</a>
<a href="https://github.com/SpriteStudio/ssbpLib/labels/question" target="_blank">Issuesページの質問だけ表示する場合はこちら</a>  
<a href="https://github.com/SpriteStudio/ssbpLib/labels/bug" target="_blank">Issuesページの不具合だけ表示する場合はこちら</a>  
<a href="https://github.com/SpriteStudio/ssbpLib/labels/request" target="_blank">Issuesページの要望だけ表示する場合はこちら</a>  

### 問い合わせを投稿する
- 投稿前にお読みください
  - (重要)投稿した内容について**  
投稿した内容は全て一版に公開されますので個人情報や機密情報を記載しないようにご注意ください。  
各プレイヤー、各ツールにはそれぞれのIssueへ投稿してください。
  - 質問をIssueへの書き込むにはGitHubのアカウントが必要です。  
アカウントをお持ちでない場合、[こちらのGitHubチュートリアル](https://git-scm.com/book/ja/v2/GitHub-%E3%82%A2%E3%82%AB%E3%82%A6%E3%83%B3%E3%83%88%E3%81%AE%E6%BA%96%E5%82%99%E3%81%A8%E8%A8%AD%E5%AE%9A)を参考にアカウントを作成してください。

- 投稿する
先頭にバージョン番号をvX.X.Xとつけて概要を Title に記入し、詳細を Leave a comment に記入します。  
[Submit new issue] を押して完了です。  
  - <a href="https://github.com/SpriteStudio/ssbpLib/issues/" target="_blank">Issuesページ</a>を開き緑の[New Issue]ボタンを押して投稿フォームを開きます。  
  - <a href="https://github.com/SpriteStudio/ssbpLib/issues/new" target="_blank">Issuesページの投稿フォームはこちらも開けます。</a>  

- 再現データの添付が必要な場合  
  - メール添付にて送付してください。  
  - 宛て先はウェブテクノロジの専用アドレス `github-spritestudio@webtech.co.jp` になります。  
 - <a href="mailto:github-spritestudio@webtech.co.jp?subject=[ssbpLib]Inquiry&body=Issue%20のURL:%0d%0a※issue投稿後のURLをコピーペーストして下さい。">クリックするとメーラーが起動します。</a>  
 - **※送信する前に宛先が上記アドレスと相違ないかご確認ください。**
 - **※重要なデータを含んでいる場合は、.zip を暗号化し、パスワードは別途お知らせください。**





### <a name="report_issue_bug">不具合を報告する
1. <a href="https://github.com/SpriteStudio/ssbpLib/labels/bug" target="_blank">こちら</a>で既に同じ内容の不具合が無いかご確認ください。  

1. 同じ内容の報告があった場合
 - 何か追加情報がある場合はコメントに書いて下さい。

1. 同じ内容の報告がない場合
 - [New Issue]ボタンを押して新規作成します。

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