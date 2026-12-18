---
title: アプリを作成
description: Web サイトから、または独自のリポジトリをCloud Managerに追加して、PlaygroundでAdobe LLM アプリを作成します。
source-git-commit: 62aaf04d1baea91a6df4cf052a05831007a739e0
workflow-type: tm+mt
source-wordcount: '2546'
ht-degree: 1%
---

# アプリを作成 {#create-first-app}

>[!IMPORTANT]
>
>LLM Appsは、AEM Sites Cloud Serviceのすべてのユーザーが独自のアプリケーションを開発および管理できます。 メーター設定が開始されると、各アプリ呼び出しは、お客様のAEM Sites コンテンツリクエストにカウントされます。 Adobeは、計量が有効になる前に、計量レートと開始日を発表します。

LLM アプリには、アクションハンドラーとウィジェット用の2つのリポジトリと、それらを実行するサービスが必要です。 [概要](/help/overview/overview.md#key-concepts)で説明しているように、**アクションハンドラー**&#x200B;は製品の検索などのタスクを実行し、**ウィジェット**&#x200B;は会話のインタラクティブなエクスペリエンスとして結果を表示します。 [!DNL Adobe I/O Runtime]はデプロイされたハンドラーを実行し、[!DNL Edge Delivery Services]はウィジェットを提供します。

**このガイドでは、** Playgroundと独自のリポジトリの選択方法、および各オプションを使用してアプリを作成する方法について説明します。 次に、Playground アプリをテストするか、独自のリポジトリを持つアプリの[&#x200B; アクションの作成](/help/guides/creating-actions.md)を続行します。

## アプリの作成方法を選択 {#choose-option}

[Adobe LLM アプリ &#x200B;](https://experience.adobe.com/llm-apps)を開きます。 ウェルカムページには、アプリを作成する2つの方法があります。

![ようこそページ — LLM アプリを作成して遊び場で試す。赤いアウトラインが両方のオプションを示す](/help/assets/guide-infrastructure/create-options.png)

| | **[!UICONTROL 遊び場で試す]** | **[!UICONTROL LLM アプリの作成]** |
|---|---|---|
| 次の目的で使用します | web サイトから構築された、すぐに使えるアプリを利用して、わずか数分でエクスペリエンスを検証できます。 | 所有しているリポジトリでアプリを構築します。 |
| 提供する | アプリ名、web サイトのURL、AEMのプログラムと環境、データリージョン。 | [!DNL Cloud Manager]に2つのリポジトリ、アプリ名、AEM環境、およびデータリージョンが追加されました。 その環境[&#128279;](/help/guides/permissions.md#own-repositories)で権限も必要です。 |
| リポジトリ | Adobeが作成し、[!DNL GitHub]にホストします。 共同作業者を招待することができます。 | [!DNL GitHub]、[!DNL GitHub Enterprise]、[!DNL GitLab]、[!DNL Bitbucket]または[!DNL Azure DevOps]にリポジトリを作成しました。 |
| アクション | Adobeは、web サイトを分析し、アクションを生成してレビューし、通常30 ～ 40分で自動的にステージングにアプリをデプロイします。 | アプリページからアクションの生成を開始するか、自分でアクションを作成してからレビューしてデプロイします。 |

UIは、Playgroundをサンドボックス環境として説明します。実稼動web サイト、アプリケーション、および既存の設定は変更されません。 Playground アプリを自分のリポジトリに移行することは、まだ利用できません。 [自分のリポジトリへの移動](#move-to-your-own-repositories)を参照してください。

## プレイグラウンドアプリを作成 {#playground}

1. ようこそページで、**[!UICONTROL 遊び場で試す]**&#x200B;を選択します。 独自のリポジトリを持つアプリのページの&#x200B;**アプリ**&#x200B;の横にあるメニューから&#x200B;**[!UICONTROL Playground アプリの作成]**&#x200B;を選択することもできます。
1. **[!UICONTROL LLM アプリ名]**&#x200B;を入力します。 ブランドまたはエクスペリエンスを識別する名前（*Frescopa Coffee*&#x200B;など）を使用します。
1. ブランドの製品、サービス、または顧客タスク（例：`https://frescopa.coffee/`）を表す公開web サイトの&#x200B;**[!UICONTROL Web サイト URL]**&#x200B;を入力します。 プラットフォームはこのweb サイトを分析してアプリのアクションを生成します。 分析を許可されたweb サイトを使用します。
1. **[!UICONTROL 誰がこのアプリを管理できますか？]**&#x200B;の下で、アプリが属する&#x200B;**[!UICONTROL AEM プログラム]**&#x200B;と&#x200B;**[!UICONTROL AEM環境]**&#x200B;を選択します。 AEMのプログラムと環境は変更されません。
1. **[!UICONTROL Application Insights データ領域]**&#x200B;で、**[!UICONTROL 米国（米国）]**&#x200B;または&#x200B;**[!UICONTROL 欧州（EU）]**&#x200B;を選択します。
1. 「**[!UICONTROL アプリを作成]**」を選択します。

![LLM アプリを作成する – アプリ名、web サイト URL、選択したAEM プログラムおよびAEM環境（名前がマスクされています）、データリージョンを使用したPlayground アプリの詳細。赤いアウトラインマークこのアプリを管理できるのは誰ですか？](/help/assets/guide-infrastructure/playground-app-details.png)

>[!IMPORTANT]
>
>AEM プログラム、AEM環境、およびApplication Insights データリージョンは、アプリの作成後に変更できません。 この領域によって、アプリのApplication Insights データの保存場所が決まります。

アプリを作成せずに終了するには、「**[!UICONTROL キャンセル]**」、「**[!UICONTROL 破棄]**」の順に選択します。

### 遊び場の準備ができるのを待ちます {#playground-setup}

アプリページには、**[!UICONTROL ワークスペースの設定からアクションの構築、テスト環境の構築まで、現在のステージでプレイグラウンドを設定しています]**&#x200B;と表示されます。 設定には通常30～40分かかります。 ページを離れても構いません。設定はバックグラウンドで続行されます。

セットアップ時に、プラットフォームは次のようになります。

1. アプリのリポジトリを作成し、ウィジェットサイトを接続します。
1. web サイトを分析し、アプリの顧客タスクを特定します。
1. アクション（メタデータ、テストを含むハンドラー、ウィジェット）を生成します。
1. 生成されたアクションを確認し、アプリをステージにデプロイします。

設定が失敗した場合は、**[!UICONTROL 設定が完了しませんでした]**&#x200B;というメッセージを読み、**[!UICONTROL 再試行]**&#x200B;を選択します。 ページで進行状況を確認できない場合は、バックグラウンドで設定を続行します。**[!UICONTROL もう一度チェック]**&#x200B;を選択します。 ページに「**[!UICONTROL アプリがステージ]**&#x200B;にデプロイされませんでした」と表示された場合、[&#x200B; アクションを確認](/help/guides/creating-actions.md#review-generated-actions)し、[&#x200B; アプリを自分でデプロイ &#x200B;](/help/guides/deploy-your-app.md)します。

>[!IMPORTANT]
>
>生成されたハンドラーは、web サイトの代表的なサンプルデータを使用します。 Playgroundは、アプリを実稼動API、ライブ在庫、決済サービス、予約システムに接続しません。

### 遊び場を利用 {#use-the-playground}

設定が完了すると、アプリページに&#x200B;**起動するパス**&#x200B;と&#x200B;**プレイグラウンドの使用方法**&#x200B;が表示されます。

![Playground アプリページ – ローンチのパス、テスト環境リンク、ウィジェットプレビューを使用して生成されたアクション、デプロイ、赤いアウトラインがURLのコピー、アクションの管理、デプロイを示す](/help/assets/guide-infrastructure/playground-home.png)

1. **アプリをテストし、リンクをチームメイトと共有します。** 「**[!UICONTROL URLをコピー]**」を選択して、**[!UICONTROL テスト環境]** リンク、アプリのステージ MCP サーバーURLをコピーします。 [ChatGPT](/help/guides/test-in-chatgpt.md)または[Claude](/help/guides/test-in-claude.md)でアプリをテストし、チームと共有します。 テストのガイダンスについては、**[!UICONTROL ガイドライン]**&#x200B;を参照してください。
1. **作成したアクションとウィジェットを確認します。** 各カードには、アクションとそのウィジェットのプレビューが表示されます。 「**[!UICONTROL アクションの管理]**」を選択して、アクションを開いたり、編集したり、新しいアクションを追加したりします。 [生成されたアクションの確認](/help/guides/creating-actions.md#review-generated-actions)を参照してください。
1. **アプリをカスタマイズして、変更をデプロイします。** ハンドラーリポジトリまたはウィジェットリポジトリのUIでビジネスロジックを変更し、**[!UICONTROL デプロイ]**&#x200B;を選択します。 ヘルプについては、**[!UICONTROL カスタマイズ ガイド]**&#x200B;を選択してください。 [生成ハンドラーのカスタマイズ &#x200B;](/help/guides/customize-handler.md)および[生成ウィジェットのカスタマイズ &#x200B;](/help/guides/widgets.md)を参照してください。

### Playground リポジトリでの作業 {#playground-repository-access}

Adobeは、[!DNL GitHub]でPlayground アプリのリポジトリをホストします。 アプリで作業するには、アプリの&#x200B;**[!UICONTROL 設定]**、次に&#x200B;**[!UICONTROL 一般]**&#x200B;を開きます。 **[!UICONTROL リポジトリアクセス]**&#x200B;の下：

1. **[!UICONTROL GitHub ユーザー名]**&#x200B;を入力します。 共同作業者は組織に属する必要はありません。
1. **[!UICONTROL アクセス]**&#x200B;で、**[!UICONTROL 編集可能]**&#x200B;または&#x200B;**[!UICONTROL 表示可能]**&#x200B;を選択します。
1. **[!UICONTROL 招待]**&#x200B;を選択します。

![&#x200B; アプリ設定 – マスクされたリポジトリ名を持つリポジトリセクション、およびGitHub ユーザー名、アクセス、招待コントロールを使用したリポジトリアクセスの概要](/help/assets/guide-infrastructure/playground-repository-access.png)

各招待では、両方のリポジトリにアクセスできます。 1つのアプリには最大10人の共同作業者を設定できます。 上記の&#x200B;**[!UICONTROL リポジトリ]** セクションには、リポジトリが一覧表示されます。アプリの作成後にリポジトリを変更することはできません。

### 自分のリポジトリに移動 {#move-to-your-own-repositories}

**起動するパス**&#x200B;は、**移行**、**プラットフォームへの送信**、**公開**&#x200B;で続行されます。 Playground アプリを自分のリポジトリに移行することは、まだ利用できません。 現在所有しているリポジトリに移動するには、[独自のリポジトリを使用してアプリを作成します](#your-own-repositories)。プラットフォームは、引き続きweb サイトからアクションを生成します。 また、アプリの移行に関するサポートについては、AEM サポートにお問い合わせください。

## 独自のリポジトリを使用したアプリの作成 {#your-own-repositories}

ようこそページで、**[!UICONTROL LLM アプリの作成]**&#x200B;を選択します。 独自のリポジトリを持つアプリのページの&#x200B;**アプリ**&#x200B;の横にあるメニューから&#x200B;**[!UICONTROL 新しいアプリを作成]**&#x200B;を選択することもできます。 **[!UICONTROL LLM アプリの作成]** ウィザードには、次の3つの手順があります。

**アクション インフラストラクチャの設定→ Widget インフラストラクチャの設定→ アプリの詳細。**

[!DNL LLM Apps]は、Adobe アカウントを使用して[!DNL Cloud Manager]経由でリポジトリに到達します。 [!DNL GitHub] アプリはインストールできません。

### 始める前に {#own-repositories-prerequisites}

- アプリが属するAEM環境でアプリを管理するための権限：その[!DNL Cloud Manager] プログラム、**開発者**&#x200B;の役割、[!DNL App Builder]の使用権限、および環境内の&#x200B;**AEM管理者** メンバーシップへのアクセス。 [&#x200B; アプリの作成と管理の権限](/help/guides/permissions.md)を参照してください。
- 同じ[!DNL Cloud Manager] プログラム内の2つのリポジトリ （アクションハンドラー用とウィジェット用の1つ）。 空のリポジトリは問題ありません。これには、作成されたREADMEとそのGit ホストのみを含むリポジトリが含まれます。
- 両方のリポジトリ [がプライベートリポジトリとしてCloud Manager](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-manager/content/managing-code/external-repositories)に追加され、所有権が検証され、ステータスは&#x200B;**準備完了**&#x200B;です。 [!DNL Cloud Manager]は書き込み可能である必要があります。読み取り専用アクセストークンだけでは不十分です。

自分がホストしているリポジトリのみが一覧表示されます。 [!DNL Cloud Manager]でAdobeによってホストされているリポジトリはサポートされていません。

#### ウィジェットリポジトリはEdge Delivery Services サイトです {#widget-repository-is-an-eds-site}

ウィジェットは[!DNL Edge Delivery Services] （EDS） サイトから提供され、ウィジェット リポジトリはそのサイトのコードを保持します。 ウィジェットリポジトリがEDS サイトに属しているか、またはが属していることを確認します。 1つを設定するには2つの方法があります。

- **任意のGit プロバイダーで、自分のGitを持ち込む。** [!DNL Cloud Manager]でEDS サイトを作成し、**自分のGitを持ち込む**&#x200B;でリポジトリにリンクします。 次に、[!DNL Cloud Manager]はリポジトリのコードをサイトに同期します。 ウィザードを開始する前に、これを行います。 [独自のGitを持ち込む](https://www.aem.live/developer/byo-git)を参照してください。
- **A [!DNL GitHub] リポジトリ、およびAEM Code Sync。** [Edge Delivery Services チュートリアル &#x200B;](https://www.aem.live/developer/tutorial)のように、自分でEDS サイトを設定します。 このウィザードでは、AEM Code Syncのインストールと、リポジトリの検証後のアクセス権の確認について説明します。

ウィジェットステップは、適用されるケースを検出します。 [&#x200B; ウィジェットインフラストラクチャの設定](#set-up-the-widget-infrastructure)を参照してください。

>[!TIP]
>
>会社が既にEDS サイトを持っている場合でも、[!DNL LLM Apps] ウィジェット用に別のEDS サイトを作成します。

>[!NOTE]
>
>空のリポジトリの場合、検証は初期プロジェクトファイルを書き込みます。 **[!UICONTROL リポジトリの検証]**&#x200B;を選択する前に、このアプリ用のリポジトリを選択してください。

### アクションインフラの設定

アクションリポジトリには、LLM プラットフォームがアクションを呼び出したときに実行されるサーバーサイドのハンドラーとテストが含まれます。

1. **[!UICONTROL Cloud Manager プログラム]**&#x200B;で、アクションリポジトリを含むプログラムを選択します。
2. **[!UICONTROL Cloud Manager リポジトリ]**&#x200B;で、アクションリポジトリを選択します。 見つからない場合は、**[!UICONTROL Cloud Manager]**&#x200B;に移動して[!DNL Cloud Manager]に追加し、リストを更新します。
3. 「**[!UICONTROL リポジトリを検証]**」を選択します。 検証により、Adobe LLM Apps ボイラープレートを使用して空のリポジトリが初期化されます。 既存のリポジトリには、互換性のあるアクションプロジェクトが含まれている必要があります。
4. **[!UICONTROL Repository validated]**&#x200B;が表示されたら、**[!UICONTROL 次の手順]**&#x200B;を選択します。

![&#x200B; アクションインフラストラクチャの設定 – Cloud Manager プログラムとリポジトリが選択され、リポジトリが検証されました](/help/assets/guide-infrastructure/action-repository.png)

プラットフォームは、生成されたアクションコードをこのリポジトリのブランチにプッシュします。 **[!UICONTROL レビュー済みとしてマーク]**&#x200B;を選択すると、ブランチが結合されます。 [&#x200B; アクションの作成](/help/guides/creating-actions.md)を参照してください。

### ウィジェットインフラストラクチャの設定 {#set-up-the-widget-infrastructure}

ウィジェットとは、商品カードや予約フォームなどのアクションに添付される、オプションの視覚的な応答です。 Edge Delivery Services（EDS）は、ウィジェットリポジトリを使用するサイトからこれらを提供します。

1. **[!UICONTROL ウィジェットソース]**&#x200B;で、**[!UICONTROL ウィジェットリポジトリを手動で選択]**&#x200B;を選択します。

   ![&#x200B; ウィジェットインフラストラクチャの設定 – ウィジェットリポジトリを手動で選択したウィジェットソース &#x200B;](/help/assets/guide-infrastructure/widget-source.png)

2. **[!UICONTROL Cloud Manager プログラム]**&#x200B;はアクションリポジトリのプログラムなので、変更できません。
3. **[!UICONTROL Edge Delivery Services リポジトリ]**&#x200B;で、ウィジェットリポジトリを選択します。 アクションリポジトリは選択しないでください。
4. 「**[!UICONTROL リポジトリを検証]**」を選択します。 検証を実行すると、AEMのボイラープレートを使用して空のリポジトリが初期化されます。 既存のリポジトリは、互換性のあるEDS プロジェクトである必要があります。

次に何が起こるかは、ウィジェットリポジトリがホストされる場所によって異なります。

#### 別のプロバイダーのウィジェットリポジトリ（独自のGitを取り込む） {#widget-repository-byog}

[!DNL GitLab]、[!DNL Bitbucket]、[!DNL Azure DevOps]または[!DNL GitHub Enterprise]のリポジトリの場合、検証は、[!DNL Cloud Manager]がリポジトリにリンクしているEDS サイトを見つけます。 ウィザードに、**[!UICONTROL Edge Delivery Services サイト]**&#x200B;の下のサイトが表示されます。

![Widget インフラストラクチャのセットアップ – ウィジェットリポジトリが検証され、Cloud Managerが同期するEdge Delivery Services サイト &#x200B;](/help/assets/guide-infrastructure/widget-repository.png)が表示されました

[!DNL Cloud Manager]はリポジトリのコードをそのサイトに同期するので、AEM Code Syncは必要ありません。 **[!UICONTROL 次の手順]**&#x200B;を選択します。

検証でサイトがリンクされていないことが報告された場合は、リポジトリを[!DNL Cloud Manager]のEDS サイトに&#x200B;**自分のGitを取り込む**&#x200B;とリンクしてから、再度検証します。 [独自のGitを持ち込む](https://www.aem.live/developer/byo-git)を参照してください。

#### GitHub上のWidget リポジトリ {#widget-repository-github}

[!DNL GitHub] リポジトリは、AEM Code Syncを使用してコードを公開します。 検証後、ウィザードに&#x200B;**[!UICONTROL AEM Code Syncのインストール]**&#x200B;が表示されます。 [!DNL LLM Apps]、AEM サイト アクセス、およびDA書き込みアクセスに同じAdobe アカウントを使用します。

##### AEM サイトアクセスの設定 {#aem-site-access}

**新規インストール：** **[!UICONTROL AEM Code Sync]**&#x200B;をインストールし、ウィジェットリポジトリへのアクセス権を付与します。 インストール確認ページのセットアップウィザードを完了して、自分をサイト管理者として追加してください。

**既存のEDS サイト：** AEM Code Syncのインストールを維持し、選択したウィジェットリポジトリをカバーしていることを確認します。 既存のサイト管理者に対し、`https://tools.aem.live/tools/user-admin/index.html/?org=<org>&site=<site>`でAEM User Adminを開き、`admin`の役割でAdobe アカウントを追加するように依頼します。 Code Syncを再インストールする必要はありません。

`<org>`と`<site>`をAEMの組織名とサイト名に置き換えます。 サイト管理者は、これらの値を確認できます。

##### DA書き込みアクセス権の付与 {#da-write-access}

新規および既存のサイトの両方について、DA組織管理者に次のことを依頼します。

1. `https://da.live/config#/<org>/`でDA設定を開き、`<org>`をサイトのコンテンツを保存するDA組織に置き換えます。
2. **権限** シートを開きます。 存在しない場合は、**[!UICONTROL シートを追加]**&#x200B;を選択し、`permissions`という名前を付け、列ヘッダー&#x200B;**パス**、**グループ**、**アクション**&#x200B;を追加します。 **コメント**&#x200B;列を追加して、各ルールを説明することもできます。
3. サイト内のすべてのコンテンツに対するAdobe アカウントの書き込みアクセス権を付与する行を追加します。**パス**&#x200B;のサイトのコンテンツパス、**グループ**&#x200B;のAdobe アカウントの電子メール、および&#x200B;**アクション**&#x200B;の`write`を使用します。 設定を保存します。

   ![&#x200B; グループ列にアカウントの例を示すDA権限シートと、アクション列に書き込みアクセス権](/help/assets/guide-infrastructure/da-write-permissions.png)

   このスクリーンショットは架空のアカウントを使用しています。 `widget-author@example.com`をAdobe アカウントの電子メールに置き換え、組織全体の`/ + **`の例ではなく、サイトのコンテンツパスを使用します。 `CONFIG`行は構成管理者用です。コンテンツへのアクセス権を付与するために変更する必要はありません。

AEM サイトの役割は、DA書き込みアクセス権を付与しません。 組織全体の書き込みアクセス権は必要ありません。

DA権限の設定について詳しくは、[権限とセキュリティ &#x200B;](https://www.aem.live/docs/ew/administering/permissions)を参照してください。

##### AEM設定の検証 {#validate-aem-setup}

1. [!DNL LLM Apps]に戻り、**[!UICONTROL AEM設定の検証]**&#x200B;を選択します。
2. **[!UICONTROL AEM設定が確認されました]**&#x200B;が表示されたら、**[!UICONTROL 次の手順]**&#x200B;を選択します。

検証に失敗した場合は、メッセージに従って[AEM サイト アクセス &#x200B;](#aem-site-access)または[DA書き込みアクセス &#x200B;](#da-write-access)を確認し、もう一度検証します。

>[!NOTE]
>
>**[!UICONTROL Cloud Manager Edge Delivery Servicesの使用]**&#x200B;は&#x200B;**[!UICONTROL 近日リリース予定]**&#x200B;とマークされ、選択は許可されません。 manual widget-repository オプションを使用します。

## アプリの詳細を入力 {#app-details}

ウィザードの最後の手順は&#x200B;**[!UICONTROL アプリの詳細]**&#x200B;です。

1. **[!UICONTROL LLM アプリ名]**&#x200B;を入力します。 ブランドまたはエクスペリエンスを識別する名前（*Frescopa Coffee*&#x200B;など）を使用します。
2. **[!UICONTROL このアプリを管理できるのは誰ですか？]**&#x200B;の下の&#x200B;**[!UICONTROL AEM プログラム]**&#x200B;は、アクションリポジトリのプログラムです。 ここで変更することはできません。
3. **[!UICONTROL AEM環境]**&#x200B;で、アプリが属する環境を選択します。 このアプリは、この環境から権限を継承します。ユーザーは、この環境のオーサーまたはパブリッシュの&#x200B;**AEM Administrators** プロファイルの&#x200B;**[!UICONTROL Users]**&#x200B;にリストされている場合にアプリを管理でき、組織内にも&#x200B;**Developer**&#x200B;の役割と[!DNL App Builder]のアクセス権があります。 これらの要件を満たす環境のみが一覧表示されます。 [&#x200B; アプリの作成と管理の権限](/help/guides/permissions.md)を参照してください。
4. **[!UICONTROL Application Insights データ領域]**&#x200B;で、**[!UICONTROL 米国（米国）]**&#x200B;または&#x200B;**[!UICONTROL 欧州（EU）]**&#x200B;を選択します。
5. 「**[!UICONTROL アプリを作成]**」を選択します。

>[!IMPORTANT]
>
>AEM プログラム、AEM環境、およびApplication Insights データリージョンは、アプリの作成後に変更できません。 この領域によって、アプリのApplication Insights データの保存場所が決まります。

アプリをリンクしても、AEM プログラムや環境の内容は変わりません。

利用できるAEM プログラムがない場合は、管理者にアクセス権を依頼します。 プログラムの読み込みに失敗した場合は、「**[!UICONTROL プログラムの読み込みを再試行]**」を選択します。 対象となる環境がない場合は、[&#x200B; アプリの作成と管理の権限](/help/guides/permissions.md#own-repositories)に記載されているアクセス権が欠落していることを管理者に確認してください。

ウィザードは、作成後にアプリページを開きます。 アプリを作成すると、**not**&#x200B;がアクションの生成を開始します。アプリ ページから開始します。

後でリポジトリを確認するには、アプリの&#x200B;**[!UICONTROL 設定]**&#x200B;を開きます。 「**[!UICONTROL リポジトリ]**」セクションには、各リポジトリのプログラムと名前、および「自分のGitを取り込む」を使用するウィジェットリポジトリのEDS サイトとオリジンが表示されます。 アプリの作成後にリポジトリを変更することはできません。

![&#x200B; アプリの設定 – ボイラープレートとEdge Delivery Services リポジトリ（リンクされたサイトとオリジンを含む）を含むリポジトリセクション &#x200B;](/help/assets/guide-infrastructure/settings-repositories.png)

Adobe LLM アプリ [!DNL GitHub] アプリで以前に作成されたアプリは、既存のリポジトリで引き続き使用できます。

## 次の手順

- **遊び場アプリ：** [&#x200B; テストリンクで](#use-the-playground)をテストし、次に[&#x200B; ハンドラー](/help/guides/customize-handler.md)と[&#x200B; ウィジェット &#x200B;](/help/guides/widgets.md)をカスタマイズします。
- 独自のリポジトリを持つ&#x200B;**アプリ：**&#x200B;で[&#x200B; アクションの作成](/help/guides/creating-actions.md)を続行してweb サイトを分析するか、自分でアクションを作成します。

アクションメタデータ、ハンドラー、ウィジェット、およびデプロイされたMCP サーバーの関係については、[&#x200B; アプリケーションの接続方法](/help/guides/app-architecture.md)を参照してください。
