---
title: アクションをゼロから作成
description: Adobe LLM アプリでアクションを定義し、AI コーディングアシスタントまたは手作業でハンドラーとEDS ウィジェットを構築し、テストしてデプロイします。
source-git-commit: 7f5f2947430cd0ae50fe18d827b1fbd7a0efaa84
workflow-type: tm+mt
source-wordcount: '2453'
ht-degree: 0%
---

# アクションをゼロから作成 {#create-action-from-scratch}

>[!IMPORTANT]
>
>LLM Appsは、AEM Sites Cloud Serviceのすべてのユーザーが独自のアプリケーションを開発および管理できます。 メーター設定が開始されると、各アプリ呼び出しは、お客様のAEM Sites コンテンツリクエストにカウントされます。 Adobeは、計量が有効になる前に、計量レートと開始日を発表します。

>[!NOTE]
>
>このガイドでは、Adobe Edge Delivery Services （EDS）に関する基本的な知識を前提としています。 EDSを初めて使用する場合は、最初に[EDS開発者チュートリアル &#x200B;](https://www.aem.live/developer/tutorial)および[&#x200B; ブロックの探索](https://www.aem.live/docs/exploring-blocks)を読んで、ウィジェットを接続する前に、ブロック、`decorate`関数、EDS プロジェクト構造などの基本を学びます。

プラットフォームが作成しなかった機能を追加します。 [!DNL LLM Apps]でアクションを定義してから、そのハンドラーを構築し、アクションが視覚的な結果を示す場合は、そのウィジェットを作成します。

**このガイドでは、** AI コーディング アシスタントを使用して、ハンドラーとウィジェットを作成およびチェックする新しいアクションを構築する方法について説明します。 以降の節では、レビュー用または手作業でアクションを構築するための各部分について詳しく説明します。

最初のアプリの場合は、[&#x200B; アプリを作成](/help/guides/create-app.md)してから[&#x200B; アクションを作成](/help/guides/creating-actions.md)します。 アクションの作成ガイドでは、web サイトからの自動生成と手動での作成について説明します。

## 始める前に

次のものが必要です。

- LLM アプリ。
- アプリのハンドラーとEDS リポジトリへのアクセス。 Playground アプリの場合、[自分を共同作業者として招待](/help/guides/create-app.md#playground-repository-access)。
- 独自のリポジトリを持つアプリの場合、[&#x200B; アプリを変更する権限](/help/guides/permissions.md#own-repositories)。 アプリに&#x200B;**[!UICONTROL 読み取り専用]**&#x200B;と表示されている場合は、[読み取り専用アプリ &#x200B;](/help/guides/permissions.md#read-only)を参照してください。

## アクションの組み合わせ

アクションには、それぞれ異なる場所にある最大4つの部分があります。

| パート | どこに住んでいるか | 動作 |
|---|---|---|
| アクションメタデータ | [!DNL LLM Apps] UI | 名前、コード識別子、説明、入力パラメーター、ウィジェット設定。 LLM プラットフォームは、説明を使用して、アクションを呼び出すタイミングを決定します。 |
| ハンドラー | ハンドラーリポジトリ、`actions/<code-identifier>/index.js` | LLM プラットフォームがアクションを呼び出したときに実行されます。 `content`のテキストと`structuredContent`のウィジェットのデータを返します。 |
| ウィジェットブロック | EDS リポジトリ、`blocks/<code-identifier>/` | ハンドラーの`structuredContent`をLLM プラットフォーム内でレンダリングします。 |
| ウィジェットページ | EDS コンテンツ、公開済み | ブロックを含むページ。 このURLは、アクションの&#x200B;**[!UICONTROL ウィジェット URL]**&#x200B;です。 |

ユーザーのプロンプトがアクションと一致すると、LLM プラットフォームはハンドラーを呼び出します。 次に、ウィジェットページを読み込み、ハンドラーの結果をブロックに渡します。 テキストのみのアクションには、メタデータとハンドラーのみが必要です。

## AI コーディングアシスタントでアクションを構築 {#build-with-ai}

各ハンドラーリポジトリーには、`.claude/skills/`にエージェントスキル `llm-apps-action-author`が含まれています。 エージェントスキルとは、AI コーディングアシスタントが一致するタスクに対して読み込む、一連の指示とスクリプトのことです。 アクションのコード識別子と入力パラメーターを指定すると、スキルはアシスタントに次の操作を行うように指示します。

- ハンドラー、そのテスト、および入力の例を記述します。
- EDS ウィジェット ブロックを書き込み、ハンドラーが返すデータを正確に読み取るようにします。
- テスト、プリント、ハンドラーとブロックの間の契約チェックを実行します。
- [!DNL LLM Apps]の残りの手順と、URLを入力したEDS コンテンツについて説明します。

アシスタントを使用してアクションを作成するには：

1. [&#x200B; アクションメタデータの作成](#create-the-action-metadata)の説明に従って、[!DNL LLM Apps]でアクションを作成します。 **[!UICONTROL コード識別子]**&#x200B;と入力パラメーターに注意してください。 アクションの説明の方法がわからない場合は、保存する前にアシスタントに説明を依頼してください。
1. ハンドラーリポジトリーとEDS リポジトリーを同じ親フォルダーにクローンします。

   ```text
   my-app/        ← handler repository
   my-app-eds/    ← EDS repository
   ```

   スキルは、`-eds`接尾辞を持つハンドラーリポジトリのような名前のEDS リポジトリを見つけます。 それ以外の場合は、プロンプトにEDS リポジトリパスを含めます。

1. AI コーディングアシスタントでハンドラーリポジトリを開きます。 アシスタントが`.claude/skills/`からスキルを自動的に読み込まない場合は、「`.claude/skills/llm-apps-action-author/SKILL.md`を読んでフォローする」でプロンプトを開始します。
1. コード識別子、入力パラメーター、アクションにウィジェットがあるかどうか、およびアクションの動作を示すプロンプトを入力します。 以下の例を参照してください。
1. 変更点と概要を確認します。 次に、両方のリポジトリをプッシュし、[&#x200B; ウィジェットページを公開し](#publish-the-widget-page)、ウィジェット URLを設定し、[&#x200B; デプロイとテスト &#x200B;](#deploy-and-test)の手順を実行します。

### プロンプト例

APIを呼び出すウィジェットを使用したアクション：

```text
I created the action search-products in LLM Apps. Its parameters are category
(string, optional) and query (string, optional). Implement the handler: call the
product API whose origin is in the PRODUCT_API_ORIGIN app variable and return the
matching products. Create its EDS widget block in ../my-app-eds that shows the
products as cards.
```

プレースホルダーアクションを使用して、最初にエンドツーエンドのフローを試します。

```text
I created the action savings-calculator with no parameters. Write a placeholder
handler and a static EDS widget block for it.
```

テキストのみのアクション：

```text
Implement the text-only action order-status. It takes order_id (string, required)
and returns the order status as text. It has no widget.
```

まだ存在しないアクション：

```text
I want an action that compares two products side by side. Walk me through creating
it in LLM Apps, help me write its description, then implement it.
```

既存のアクションに変更：

```text
I added the parameter max_results (integer, optional) to search-products in
LLM Apps. Update the handler, tests, and widget block.
```

>[!IMPORTANT]
>
>任意の貢献度を確認するように、生成されたコードを結合する前に確認します。 アシスタントは、動作し、テストされた出発点を作成します。APIのエラー処理や最終的なウィジェット設計などの実稼動動作は、お客様の責任です。

このガイドの残りの部分では、各ステップについて詳しく説明します。 アシスタントの作業を確認したり、手作業でアクションを構築したりするのに使用します。

## アクションの計画

ひとつの明確なユーザータスクをもとに、各アクションをデザインします。 UIを開く前に、以下を定義します。

- **インテント** — ユーザーが達成しようとしているもの。
- **説明** — アクションを選択するタイミング。
- **Inputs** — ユーザーに必要な最小情報。
- **結果** — ハンドラーによって返されるテキストおよび構造化データ。
- **ビヘイビアー** — アクションがデータの読み取り、データの変更、または外部システムの呼び出しを行うかどうか。
- **Widget** – 結果に視覚的なインターフェイスが必要かどうか。

例えば、次のプランを&#x200B;**製品を検索** アクションに使用します。

```text
Intent: Find products matching a category or search phrase
Inputs:
  category: optional string
  query: optional string
Result:
  content: text summary
  structuredContent: products and total count
Behavior: read-only, idempotent, open-world
Widget: product cards
```

関連するタスクと異なるタスクの区別。 タスクの情報、リスク、確認要件が異なるため、製品検索と製品購入では個別のアクションを使用します。

## アクションメタデータの作成 {#create-the-action-metadata}

アプリを開いて&#x200B;**[!UICONTROL アクション]**&#x200B;を選択し、**[!UICONTROL アクションの作成]**&#x200B;を選択します。

**[!UICONTROL 新しいアクションの作成]** ダイアログには、4つのタブがあります：**[!UICONTROL アクションの詳細]**、**[!UICONTROL LLM ウィジェットの詳細]**、**[!UICONTROL アプリケーションインサイト]**、および&#x200B;**[!UICONTROL ChatGPT拡張機能]**。 ダイアログが&#x200B;**[!UICONTROL アクションの詳細]**&#x200B;に開きます。 保存済みアクションエディターは、同じタブを使用します。

オプションの&#x200B;**[!UICONTROL ChatGPT Extensions]**&#x200B;設定を使用すると、ユーザーはアプリを直接開いたり、カスタムファイルビューアを使用したり、サポートされているクライアントでコンポーザーでリソースを検索したりできます。 対応するアクションとウィジェットの動作の準備が整った後に、これらの設定を行います。 [ChatGPT拡張機能の設定](/help/guides/chatgpt-extensions.md)を参照してください。

### アクション情報と入力パラメーターを入力します

![新しいアクションの作成 – アクション名、コード ID、説明、および2つの入力パラメーターを含むアクションの詳細](/help/assets/guide-create-action/action-basic-info.png)

**[!UICONTROL アクション情報]**&#x200B;の下に、次のように入力します。

- **[!UICONTROL アクション名]** — *製品の検索*&#x200B;などの短いタスク名。
- **[!UICONTROL 説明]** — アクションを使用するタイミングと返される内容を説明します。

このダイアログでは、名前から&#x200B;**[!UICONTROL コード識別子]**&#x200B;が派生します（例：`search-products`）。 識別子は作成後に修正され、アプリ内で一意である必要があります。 ハンドラーフォルダーに正確な識別子を使用します。

便利な説明は次のとおりです。

```text
Search the product catalog by category or keyword. Returns matching
products with their names, prices, categories, and image URLs.
```

「*製品情報を取得します*」といった曖昧な説明は避けます。 LLM プラットフォームは、説明をもとにアクションを選択します。

**[!UICONTROL 入力パラメーター]**&#x200B;で、ハンドラーが受け入れる値ごとに&#x200B;**[!UICONTROL パラメーター]**&#x200B;を1回追加するを選択します。 各パラメーターに対して、次のように入力します。

- **[!UICONTROL パラメーター名]** — ハンドラーが受け取るキー。
- **[!UICONTROL Type]** – 文字列、数値、整数、ブール値、オブジェクトまたはファイル。
- **[!UICONTROL 必須]** — アクションに値が必要かどうか。
- **[!UICONTROL 説明]** – 値の抽出方法。

**製品を検索**&#x200B;の場合：

```text
category
  Type: String
  Required: No
  Description: Product category used to narrow the catalog.

query
  Type: String
  Required: No
  Description: Product name or search phrase.
```

安定したパラメーター名を使用します。 名前を変更するには、ハンドラーとそのテストも変更する必要があります。

### LLM設定の設定

**[!UICONTROL LLM設定]**&#x200B;を展開します。 セクションはデフォルトで折りたたまれます。

![新しいアクションを作成 – LLM設定に注釈、OpenAI メタデータのステータス テキスト、および表示を追加](/help/assets/guide-create-action/action-llm-settings.png)

「**[!UICONTROL 注釈]**」で、アクションに対してtrueのヒントのみを選択します。

- **[!UICONTROL 破壊的なヒント]** — アクションはデータを削除または完全に変更できます。
- **[!UICONTROL Idempotent （same args = no extra effect）]** – 同じリクエストを繰り返すと、同じ効果が得られます。
- **[!UICONTROL Open world hint]** — アクションは外部システムと通信します。
- **[!UICONTROL 読み取り専用ヒント]** — アクションでデータが変更されることはありません。

たとえば、商品検索は通常、読み取り専用、等価、オープンワールドです。

**[!UICONTROL OpenAI メタデータ]**&#x200B;の下に、アクションの実行中および完了後に表示される短いメッセージを、それぞれ最大64文字まで入力します。

```text
Invoking status text: Searching products...
Invoked status text: Products found
```

**[!UICONTROL 表示]**&#x200B;の下：

- **[!UICONTROL AI モデルに公開]**&#x200B;すると、モデルはアクションを選択できます。
- **[!UICONTROL アプリ サーフェスでウィジェットとして表示]**&#x200B;すると、設定されたウィジェットが表示されます。

ウィジェットの種類は表示によって選択されません。 テキストのみのアクションの場合は、**[!UICONTROL LLM ウィジェットの詳細]** > **[!UICONTROL ウィジェットタイプ]**&#x200B;の下にある&#x200B;**[!UICONTROL インタラクティブ UIなし]**&#x200B;を選択します。

### アプリケーションインサイトの設定 {#configure-analytics}

**[!UICONTROL アプリケーションインサイト]**&#x200B;を開きます。 **[!UICONTROL ユーザーインテントの収集]**&#x200B;がデフォルトで選択されています。LLM プラットフォームは、アクション実行時にユーザーが達成しようとしていたことの短い、匿名化された概要を作成します。

独自の[!DNL Adobe Analytics]または[!DNL Customer Journey Analytics]を設定すると、ユーザーインテントもそこに送信されます。 [Adobe AnalyticsとCustomer Journey Analyticsの設定](/help/guides/analytics-setup.md)を参照してください。

チェックボックスの下にある手順を確認して、概要を確認します。 機密性のない匿名化された意図に限定し、プライバシーポリシーにデータ収集を記載します。 命令は最大2,000文字を受け付けます。 **[!UICONTROL ユーザーインテントを収集]**&#x200B;をクリアして、概要を収集しません。

![新しいアクションの作成 – ユーザーのインテントを収集し、デフォルトの手順を使用したアプリケーションインサイト &#x200B;](/help/assets/guide-create-action/action-analytics-user-intent.png)

完全なフィールド定義については、[&#x200B; アクションとウィジェットフィールド &#x200B;](/help/reference/reference-docs.md)を参照してください。

## ウィジェットの設定

**[!UICONTROL LLM ウィジェットの詳細]**&#x200B;を開きます。 テキストのみのアクションの場合は、**[!UICONTROL ウィジェットタイプ]**&#x200B;の下にある&#x200B;**[!UICONTROL インタラクティブ UIなし]**&#x200B;を選択し、残りのウィジェット設定をスキップします。

![新しいアクションを作成 – Edge Delivery Services ブロックを選択し、テンプレート URLの例を示すLLM Widgetの詳細](/help/assets/guide-create-action/widget-metadata.png)

**[!UICONTROL ウィジェット情報]**&#x200B;で、次の項目を設定します。

- **[!UICONTROL Widget type]** — インタラクティブ ウィジェットの&#x200B;**[!UICONTROL Edge Delivery Services ブロック]**&#x200B;を選択します。
- **[!UICONTROL Widget domain]** — ウィジェットのサンドボックスの生成元。 UIでは、アプリの提出に必要な項目とアプリごとに一意の項目が識別されます。これは、EDS ページのURLと同じではありません。
- **[!UICONTROL ウィジェットの説明]** — ウィジェットのレンダリング後にモデルが表示するのは、最大512文字です。

ウィジェットの説明は、アクションの説明とは異なります。

- **アクションの説明**&#x200B;は、モデルがアクションを呼び出すタイミングを決定するのに役立ちます。
- **ウィジェットの説明**&#x200B;は`_meta["openai/widgetDescription"]`にマッピングされ、レンダリングされたコンポーネントが示す内容を要約して、繰り返しナレーションを減らします。

[!DNL LLM Apps]は、ウィジェットの説明をコンポーネントメタデータとして適用します。 ハンドラーから説明を返さないでください。

**[!UICONTROL テンプレート URL]**&#x200B;を展開し、次を入力します。

- **[!UICONTROL スクリプト URL]** — EDS ウィジェットのエントリポイント。
- **[!UICONTROL ウィジェット URL]** – このアクションの公開済みEDS ページ。

一般的なURLは次のとおりです。

```text
Script URL:
https://main--<repo>--<owner>.aem.live/scripts/aem-embed.js

Widget URL:
https://main--<repo>--<owner>.aem.live/<widget-page>
```

**[!UICONTROL CSP設定]**&#x200B;の下で、ウィジェットがアセットとネットワークリクエストに必要なオリジンのみを追加します。 外部リソースを読み込むウィジェットは、CSPが不完全な場合、レンダリングされない可能性があります。

![新しいアクションの作成 – リソース、接続、フレーム、リダイレクト、およびベース URI ドメイン リストを使用したCSP設定](/help/assets/guide-create-action/widget-csp.png)

ウィジェットページがまだ存在しない場合は、今のところテンプレート URLを空のままにします。 ウィジェットページ [&#128279;](#publish-the-widget-page)を公開した後に完成させます。

## アクションを保存

「**[!UICONTROL 新しいアクションを作成]**」を選択します。 アクションは、**デプロイされていない** バッジを持つアクションページに表示されます。

保存するとメタデータが作成されますが、アクションにはまだハンドラーが必要です。

保存したアクションを再度開くと、エディターに同じタブが表示されます。 後で編集した内容を保存するには、**[!UICONTROL 変更を保存]**&#x200B;を選択します。

## ハンドラーの実装

リンクされたハンドラーリポジトリを複製し、その依存関係をインストールします。

```bash
npm install
```

次のファイルを作成します。

```text
actions/
└── search-products/
    └── index.js
```

フォルダー名は、アクションエディターに表示されるアクションのコード識別子と一致する必要があります。

結果のコントラクトとハンドラーとウィジェットの関係について詳しくは、[生成ハンドラーのカスタマイズ &#x200B;](/help/guides/customize-handler.md)を参照してください。

### ハンドラーコントラクト

1つの非同期関数を書き出します。

```javascript
module.exports = async (args) => {
  return {
    content: [
      { type: 'text', text: 'Response for the LLM platform.' }
    ],
    structuredContent: {
      // Data for the widget.
    }
  };
};
```

ハンドラーは、UIで定義されたパラメーターを受け取ります。

### `content`を返す

LLM プラットフォームは、`content`をテキストフォールバックとして読み取ります。

```javascript
content: [
  { type: 'text', text: 'Found 3 matching products.' }
]
```

アクションにウィジェットがある場合でも、常に便利な`content`を返します。

### `structuredContent`を返す

ウィジェットは`structuredContent`をプレーンオブジェクトとして使用します。

```javascript
structuredContent: {
  products: [
    { id: 'P-100', name: 'Product A', price: '$20' }
  ],
  total: 1
}
```

図形は、`bridge.toolResult`から読み取るEDS ブロックと一致している必要があります。

### APIの接続

サーバーサイドハンドラーでAPI呼び出しを保持します。 この例では、パブリック製品APIを呼び出します。 `PRODUCT_API_ORIGIN`という名前の[&#x200B; アプリ変数](/help/guides/app-variables.md)でAPIのHTTPS オリジンを設定します。 この例では、上記で定義された`query`および`category` パラメーターを受け入れ、少なくとも1つのパラメーターを必要とし、資格情報は必要ありません。

```javascript
const { getVariable } = require('@adobe/llm-apps-runtime');

module.exports = async ({ query = '', category = '' } = {}, extra) => {
  const normalizedQuery = typeof query === 'string' ? query.trim() : '';
  const normalizedCategory = typeof category === 'string' ? category.trim() : '';
  if (typeof query !== 'string' || typeof category !== 'string'
      || (!normalizedQuery && !normalizedCategory)
      || normalizedQuery.length > 200 || normalizedCategory.length > 100) {
    return {
      isError: true,
      content: [{ type: 'text', text: 'Enter a valid product search.' }],
      structuredContent: { products: [], total: 0 }
    };
  }

  const apiOrigin = getVariable(extra, 'PRODUCT_API_ORIGIN');
  if (!apiOrigin) {
    throw new Error('Product API configuration is unavailable.');
  }

  const origin = new URL(apiOrigin);
  if (origin.protocol !== 'https:') {
    throw new Error('Product API configuration must use HTTPS.');
  }

  const url = new URL('/v1/products', origin);
  if (normalizedQuery) {
    url.searchParams.set('query', normalizedQuery);
  }
  if (normalizedCategory) {
    url.searchParams.set('category', normalizedCategory);
  }

  const response = await fetch(url, {
    signal: AbortSignal.timeout(8000)
  });

  if (!response.ok) {
    throw new Error('Product service request failed.');
  }

  const payload = await response.json();
  if (!payload || !Array.isArray(payload.products)
      || !payload.products.every((product) =>
        product
        && typeof product.id === 'string'
        && typeof product.name === 'string'
        && typeof product.price === 'string')) {
    throw new Error('Product service returned an unexpected response.');
  }

  const products = payload.products.map((product) => ({
    id: product.id,
    name: product.name,
    price: product.price
  }));

  return {
    content: [
      { type: 'text', text: `Found ${products.length} matching products.` }
    ],
    structuredContent: {
      products,
      total: products.length
    }
  };
};
```

ソースコード、アクションメタデータ、ウィジェット、JavaScript、ログ、ユーザー向けエラーなどにAPI資格情報を含めないでください。 **[!UICONTROL 変数とシークレット]** UIは、現在、シークレットではなく非機密変数のみをサポートしています。 API トークンを変数に格納しないでください。 アップストリーム APIに資格情報が必要な場合は、接続する前に、承認済みのサーバーサイド資格情報メカニズムを配置します。

実稼動コードの場合は、承認されたフィールドを`structuredContent`にマッピングする前に、アップストリームの完全な応答を検証します。

## ハンドラーテストの追加

一致するテストを作成します。

```text
test/
└── actions/
    └── search-products.test.js
```

少なくともテスト：

- 有効な入力：
- 入力がないか、無効です。
- 結果が空です。
- APIのタイムアウトまたは失敗。
- 形式が正しくないAPI データ。
- ウィジェットで想定される`structuredContent` シェイプ。

実行:

```bash
npm test
```

プロジェクトのレイアウトとローカル MCP テストについては、[&#x200B; ローカルハンドラーの開発とテスト &#x200B;](/help/reference/development.md)を参照してください。

## アクションをローカルでテストする

実行:

```bash
npm run dev:local
```

ローカル `actions.json`がなければ、サーバーは最小限のメタデータと入力スキーマの検証を行わずにハンドラーを検出します。

MCP インスペクターまたは`curl`を使用して、次を行います。

1. 登録したアクションを一覧表示します。
2. 代表引数を使用して新しいアクションを呼び出します。
3. `content`と`structuredContent`を確認します。
4. 無効なリクエストと空のリクエストをテストします。

## ウィジェットブロックの作成 {#build-the-widget-block}

テキストのみのアクションの場合は、このセクションをスキップします。

ウィジェットは、EDS リポジトリ内のEdge Delivery Services ブロックです。 アクションのコード識別子の後にブロックフォルダーに名前を付けます。

```text
blocks/
└── search-products/
    ├── search-products.js
    └── search-products.css
```

ウィジェットページでは、ブロックがこの名前で読み込まれるため、名前は正確に一致する必要があります。

ブロックは、標準のEDS `decorate`関数を書き出します。 LLM プラットフォームでは、ウィジェットスクリプト `aem-embed.js`が2番目の引数としてブリッジを渡し、ブロックは`bridge.toolResult`からハンドラーの結果を読み取ります。

```javascript
// Sample data with the same shape as the handler's structuredContent.
const PREVIEW_RESULT = {
  products: [{ id: 'P-100', name: 'Product A', price: '$20' }],
  total: 1
};

function render(block, data, isError) {
  const products = Array.isArray(data?.products) ? data.products : [];
  if (isError || products.length === 0) {
    const message = document.createElement('p');
    message.textContent = isError ? 'Product search is unavailable.' : 'No matching products were found.';
    block.replaceChildren(message);
    return;
  }
  const list = document.createElement('ul');
  products.forEach((product) => {
    const item = document.createElement('li');
    item.textContent = `${product.name} – ${product.price}`;
    list.append(item);
  });
  block.replaceChildren(list);
}

export default async function decorate(block, bridge) {
  const live = bridge?.isConnected && bridge.hostContext?.preview !== true;
  if (!live) {
    render(block, PREVIEW_RESULT, false);
    return;
  }
  const result = await bridge.toolResult;
  render(block, result?.structuredContent, result?.isError);
  bridge.autoResize(block);
}
```

次のルールに従います。

- ハンドラーが`structuredContent`で返すのと同じプロパティ名を読み取ります。 ここで、ハンドラーは`products`と`total`を返します。
- ハンドラーの実際の結果と同じ形状の`PREVIEW_RESULT`を維持します。 LLM プラットフォームが接続されていない場合、プレビューに表示されます。
- ブリッジを使用する前に`bridge?.isConnected`を確認してください。 直接EDS ページビューには接続されたブリッジがなく、`toolResult`は1つがないと解決されません。
- 空白のウィジェットではなく、空とエラーの状態を表示します。
- `textContent`などの安全なDOM APIを使用して、外部値をレンダリングします。 外部データをHTMLに連結しないでください。
- ブロックのCSSをブロック クラス （例：`.search-products`）にスコープします。

ブロックとそのサンプルデータをプレビューするには、EDS リポジトリでローカル EDS サーバーを起動します。

```bash
npx -y @adobe/aem-cli up
```

次に、`http://localhost:3000/tools/widget-preview.html?block=search-products` を開きます。 生成されたEDS プロジェクトには、このプレビューページが含まれており、コンテンツページは必要ありません。

ホストスタイル、フォローアップメッセージ、別のアクションの呼び出しなど、完全なブリッジ APIについては、[生成されたウィジェットのカスタマイズ &#x200B;](/help/guides/widgets.md)を参照してください。

## ウィジェットページの公開 {#publish-the-widget-page}

テキストのみのアクションの場合は、このセクションをスキップします。

1. ブロックをコミットしてEDS リポジトリにプッシュします。 `main` ブランチにマージすると、ブロックコードが公開されます。
1. EDS コンテンツソースで、ウィジェットのページを作成します。 生成されたアクションは、パス `/eds-widgets/<code-identifier>-demo`を使用します（例：`/eds-widgets/search-products-demo`）。
1. ページにテーブルを1つ追加します。 その単一のヘッダーセルは、コード識別子であるブロック名です。

   | search-products |
   |---|
   |   |

1. ページのプレビューと公開：
1. ページ URLに`.plain.html`を追加すると、ページが返され、`search-products` ブロックが含まれていることを確認します。

次に、[!DNL LLM Apps]でアクションを開き、**[!UICONTROL LLM ウィジェットの詳細]**&#x200B;を選択します。 **[!UICONTROL テンプレート URL]**&#x200B;の下に、次のように入力します。

```text
Script URL:
https://main--<repo>--<owner>.aem.page/scripts/aem-embed.js

Widget URL:
https://main--<repo>--<owner>.aem.page/eds-widgets/search-products-demo
```

EDS サイトがページを提供するオリジンを使用します。 EDS サイト名は、GitHub リポジトリおよび所有者の名前とは異なる場合があります。 そのオリジンを&#x200B;**[!UICONTROL CSP設定]**&#x200B;接続ドメインとリソースドメイン、およびウィジェットが読み込まれるその他のオリジンに追加します。 Select **[!UICONTROL 変更を保存]**。

保存されたウィジェット設定は、次のデプロイメントで有効になります。

## デプロイとテスト {#deploy-and-test}

1. ハンドラーの変更を確定してプッシュします。 ウィジェットアクションの場合、ブロックが結合され、ウィジェットページが公開されていることを確認します。
2. [&#x200B; アプリを](/help/guides/deploy-your-app.md) ステージにデプロイします。
3. [ChatGPT](/help/guides/test-in-chatgpt.md)または[Claude](/help/guides/test-in-claude.md)でアプリをテストします。
4. アクションと、そのアクションを呼び出さない無関係なプロンプトに一致するプロンプトを使用して、アクションの選択を確認します。
5. ステージが成功したら、実稼動環境にデプロイします。

一致するハンドラーなしでメタデータが存在する場合、デプロイメントはアクションをデフォルトスタブに登録します。 アクションをユーザーが利用できるようにする前に、ハンドラーを追加します。
