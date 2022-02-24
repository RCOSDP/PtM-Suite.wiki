**最新のマニュアルは[こちら](https://docs.cccties.org/chilospeech/)**


***


# GakuNinLMS-LTI-MC対応 音声合成ビデオ作成システム

このマニュアルは，[GakuNinLMS-LTI-MC](https://github.com/RCOSDP/GakuNinLMS-LTI-MC)（学認LMS-LTI対応マイクロコンテンツ，以下「CHiBi-CHiLO」）に対応した[音声合成ビデオ作成システム](https://github.com/RCOSDP/GakuNinLMS-M-CMS)（以下「本システム」）の利用法について記載したものです．

本システムでは，Microsoft PowerPoint（以下，パワーポイント）にナレーション原稿を記載すると，合成音声付きビデオ教材を作成することができます．

**本システムを使うためには，以下のものを準備して下さい．**

1. CHiBi-CHiLOに接続するLMSのアカウント（[[詳細はこちら|0.-作業環境の準備#0-1-lmsのアカウントの準備]]）&#x20;
2. GitHubのアカウント（[[詳細はこちら|0.-作業環境の準備#0-2-githubアカウントの準備]]）&#x20;
3. マイクロソフトパワーポイント（デスクトップ版，Web版）（[[詳細はこちら|0.-作業環境の準備#0-3-パワーポイントの準備]]）

**本システムを利用したビデオ教材作成の手順は次の通りとなります．**

**Step1．** [パワーポイントにナレーションを記述する](https://github.com/RCOSDP/GakuNinLMS-M-CMS/wiki/1.-STEP1%EF%BC%9A%E3%83%8A%E3%83%AC%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%82%92%E8%A8%98%E8%BF%B0)．&#x20;

**Step2．** [パワーポイントをGithubにアップロードし音声合成ビデオに変換する](https://github.com/RCOSDP/GakuNinLMS-M-CMS/wiki/2.-STEP2%EF%BC%9A%E3%83%93%E3%83%87%E3%82%AA%E3%81%AB%E5%A4%89%E6%8F%9B)．&#x20;

**Step3．** [CHiBi-CHiLOに登録する](https://github.com/RCOSDP/GakuNinLMS-M-CMS/wiki/3.-STEP3%EF%BC%9ACHiBi-CHiLO%E3%81%AB%E7%99%BB%E9%8C%B2)．

以下に，その概要を説明します．

### （1）本システムのビデオ教材 <a href="surusuraidobideo" id="surusuraidobideo"></a>

本システムは，合成音声のナレーションでスライドを解説するCHiBi-CHiLO対応ビデオ教材を作成します．

CHiBi-CHiLOでは，ビデオ教材全体を **「ブック」** ，スライド毎のビデオを **「トピック」** と呼んでいます．ブックとトピックの詳細については，以下をご確認下さい．

CHiBi-CHiLOマニュアル：[基礎知識：ブックとトピック](https://docs.cccties.org/chibichilo/chibi-chilodeworu/topikkutobukku)（外部サイトに移動）

![image](https://user-images.githubusercontent.com/8965947/138624624-b15e55ed-a8ea-4623-b7f9-8d338bc4d53b.png)

### （2）ビデオ教材作成の手順

作成の手順は次に通りとなっています．

![image](https://user-images.githubusercontent.com/8965947/138624668-a769c449-2375-4f81-a5c2-92d7ab0a1c52.png)

### （3）本システムの構成

本システムは，❶中継サーバー，❷Amazon Pollly，❸GitHubレポジトリ，❹CHiBi-CHiLOに接続するLMSで構成されています．

**❶ 中継サーバー**

確認用アドインとAmazon pollyを中継するサーバーです．&#x20;

**❷ Amazon Polly**

スクリプトを合成音声に変換する，TTS（Text-to-Speech）エンジンのクラウドサービスです．&#x20;

**❸ GitHub専用レポジトリ**

作成したパワーポイントをアップロードすると，CHiBi-CHiLO登録用のZipファイルに変換されます．

**❹ CHiBi-CHiLOに接続するLMS**

GitHub専用レポジトリからダウンロードしたZipファイルをCHiBi-CHiLOに登録すると，ビデオ教材として，LMSで配信できます．

![image](https://user-images.githubusercontent.com/8965947/138624694-ddf9d7e0-f4cf-493f-a564-07a1b4361c72.png)
