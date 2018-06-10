## 目次
1. [SCRUMを利用した開発の流れ](#SCRUMを利用した開発の流れ)
1. [プロダクトバックログ](#プロダクトバックログ)
1. [スプリントバックログ](#スプリントバックログ)
1. [バーンダウンチャート](#バーンダウンチャート)
1. [参考書籍](#参考書籍)

## SCRUMを利用した開発の流れ
* 大きくは次のような流れになります。
    1. 最初に行うこと
        1. ロール(役割)を決定
        1. プロダクトバックログ(実現したい内容のリスト)の作成
        1. スプリントバックログ(スプリント毎に開発するリスト)の作成
        1. GitHubのIssueへタスクを登録する
    1. 毎日行うこと
        1. 本日行うタスクの確認
        1. GitHubのIssueへ作業内容の反映
            * 各人が登録する
            * **スクラムマスター** は登録状況を見て、全員登録を行っているか、遅延や異常(誰かが何かで困っているなども含む)が無いかを毎回確認してくください。
    1. スプリントの最後に行うこと
         1. レビュー
             * 成果物が計画通りに出来ているかを確認する
             * **プロダクトオーナー** は意図した物に仕上がっているか判断してください。
         1. 反省会（レトロスペクティブ）
             * 次回のスプリントで改善した方が良い点を各自あげてください。

* 詳細は以下の図を参照してください。
![](https://github.com/katsube/neec2018A/wiki/image/scrum/2_overview.png)  
※「[SCRUM BOOT CAMP THE BOOK](https://www.amazon.co.jp/SCRUM-BOOT-CAMP-BOOK-%E8%A5%BF%E6%9D%91/dp/4798129712/ref=as_li_ss_tl?s=books&ie=UTF8&qid=1493877713&sr=1-1&keywords=scrum+boot+camp+the+book&linkCode=ll1&tag=ichikorocom-22&linkId=91b41089f1ec8b9870b7029b3bed7a63)」より引用

## プロダクトバックログ
* プロダクトバックログは簡単に言うと「やりたいこと」「実現したいこと」をリストアップした物です。
    * なぜ必要？
        * 例えば「RPGを作る」となってもどういった機能を盛り込むのか、各人の認識の相違を無くし、どの程度の工数(開発期間)がかかるかを見積もるといった目的があります。
        * また機能毎に優先順位をつけるためにも必要です。時間は有限ですのですべての機能を実装できるとは限りません。開発中にはトラブルも起こります。実際に時間が足りないとなった場合にはプロダクトバックログの優先順位を見てどの実装を行うべきかを検討するのです。
    * 書式は？
        * 特に決まった書式はありません。EXCELや[Googleスプレッドシート](https://www.google.com/intl/ja_jp/sheets/about/)、もしくはWikiなどで表を作ります。
        * 盛り込む内容としては、以下のような物があげられます。
            1. 機能
            1. 目的
            1. 詳細
* 詳細は以下の図を参照してください。
![](https://github.com/katsube/neec2018A/wiki/image/scrum/4_backlog2.png)  
![](https://github.com/katsube/neec2018A/wiki/image/scrum/3_backlog1.png)  
※「[SCRUM BOOT CAMP THE BOOK](https://www.amazon.co.jp/SCRUM-BOOT-CAMP-BOOK-%E8%A5%BF%E6%9D%91/dp/4798129712/ref=as_li_ss_tl?s=books&ie=UTF8&qid=1493877713&sr=1-1&keywords=scrum+boot+camp+the+book&linkCode=ll1&tag=ichikorocom-22&linkId=91b41089f1ec8b9870b7029b3bed7a63)」より引用

## スプリントバックログ
* SCRUMでは開発期間を1週間、1ヶ月など一定の日数で分割します(分割する日数はプロジェクトにより異なります)。その単位を「**スプリント**」と呼びます。
* 各スプリントの中で何を開発するのかまとめた物を「スプリントバックログ」と呼び、「プロダクトバックログ」から取捨選択します。
* 特にゲームは作ってみないと面白いかの判断がつかないため、最初は「**インゲーム**」の部分を集中的に開発するのがおすすめです。
![](https://github.com/katsube/neec2018A/wiki/image/scrum/5_sprint.png)  
![](https://github.com/katsube/neec2018A/wiki/image/scrum/6_sprintbacklog.png)  
※「[SCRUM BOOT CAMP THE BOOK](https://www.amazon.co.jp/SCRUM-BOOT-CAMP-BOOK-%E8%A5%BF%E6%9D%91/dp/4798129712/ref=as_li_ss_tl?s=books&ie=UTF8&qid=1493877713&sr=1-1&keywords=scrum+boot+camp+the+book&linkCode=ll1&tag=ichikorocom-22&linkId=91b41089f1ec8b9870b7029b3bed7a63)」より引用

## バーンダウンチャート
* X軸は日付、Y軸はタスク数をグラフにしたもの。
* 理想的には開発開始日に最もタスクが多く、終了日にゼロになるため、以下の図のように直線が引けます。もちろん実際の開発でこのような美しいグラフになることはそうそうありませんが、プロジェクトの現状を確認するツールの一つとして使用されます。
![](https://github.com/katsube/neec2018A/wiki/image/scrum/7_burndown.png)  
※「[SCRUM BOOT CAMP THE BOOK](https://www.amazon.co.jp/SCRUM-BOOT-CAMP-BOOK-%E8%A5%BF%E6%9D%91/dp/4798129712/ref=as_li_ss_tl?s=books&ie=UTF8&qid=1493877713&sr=1-1&keywords=scrum+boot+camp+the+book&linkCode=ll1&tag=ichikorocom-22&linkId=91b41089f1ec8b9870b7029b3bed7a63)」より引用


## 参考書籍
<a href="https://www.amazon.co.jp/SCRUM-BOOT-CAMP-BOOK-%E8%A5%BF%E6%9D%91/dp/4798129712/ref=as_li_ss_tl?s=books&ie=UTF8&qid=1493877713&sr=1-1&keywords=scrum+boot+camp+the+book&linkCode=ll1&tag=ichikorocom-22&linkId=91b41089f1ec8b9870b7029b3bed7a63"><img src="https://raw.githubusercontent.com/wiki/katsube/neec2017A/image/book2.jpg"></a>  
[SCRUM BOOT CAMP THE BOOK](https://www.amazon.co.jp/SCRUM-BOOT-CAMP-BOOK-%E8%A5%BF%E6%9D%91/dp/4798129712/ref=as_li_ss_tl?s=books&ie=UTF8&qid=1493877713&sr=1-1&keywords=scrum+boot+camp+the+book&linkCode=ll1&tag=ichikorocom-22&linkId=91b41089f1ec8b9870b7029b3bed7a63)  
