# フロントエンド開発方針

**斜め書体かつアスタリスク付きの箇所は注釈（記載しているものの実装は未完成、その他コメント）を書いています*

## 主なパッケージ

- React
- TypeScript
- Tailwindcss(主）
- Emotion（サブ）
- FontAwesome
- axios
- i18n
- Jest

## Rails x React

Rails x ReactはSPAではなく、railsのview(`app/views`)にreact-railsでコンポーネントを埋め込む構造になっています。
そのため、Header/Footer、後に登場するGlobal依存の要素はRailsのlayout上で実現されており、この辺りのReactでのハンドリングは難しい状態です。

また、i18nはRails側で使用しているものをlayoutsのviewからHeaderコンポーネントを経由してデータを渡してRails/React内で共通化する形になっています。

## ディレクトリ構造

```
 frontend
├── components - Reactコンポーネント
├── constants - 定数
├── core - APIクライアント/i18nなど
├── entries - 全ページ共通のjs, css
├── test テスト関連ファイル
│      └── fixtures - テスト用ダミーデータ
├── hooks - custom hooks
├── icon - componentsで使用するアイコンを配置,(svgrで変換して使用)
└── utils - utility関数
```

## Reactコンポーネントのディレクトリ構造

フォルダのベースとしてはアトミックデザインのフォルダ構成になっています。

```
frontend/components/
├── atoms
├── layouts
├── molecules
├── organisms
└── pages
```

**フォルダは用意されているものの現状ちゃんとatoms/molecules/organismsに分離できているわけではなく、割とatoms/organismsに寄っています*

アトミックデザインとずれているものとして `layouts` と `pages` があります。

#### layouts

`children` があることを前提としたなんらかのレイアウトを担うものが入っています。
例としてModalを作りたい場合に同じデザインが適用できるModalのレイアウト、各種xカラムレイアウト、などが入っています。

**layoutsはmoleculesなどに入れてもよいのかなと思ったりもしています*

#### pages

Next.js/Nuxt.jsというようなフレームワークのpagesと似たような思想で作られており、基本的にはviewsから直接参照されるコンポーネントはこちらに定義されています。

また、pages配下にはそのページ配下でしか使わなさそうなcomponentが入っています。

**現状はすべてのルートが一対で作られている、という所まではできていないです*
**page配下コンポーネントはは今後どうするかどこかで考えたいですが、現状そうなっています。*

## Reactコンポーネントの作成

#### Functional Componentの優先

React.Componentは使用せずReact.FC（Functional Component）+ [hooks](https://ja.reactjs.org/docs/hooks-intro.html)でコンポーネントを作成してください。

*部分的にClassコンポーネントが残っているものの機会があればFCに置き換えたいという状態です

#### Custom Hooks

UIのコードよりロジックが多い等、ロジックがかなり大きくなっている場合は雑めでも良いので、なるべくCustom hooksとして切り出してください。

**まだロジックがっつりな部分、hooks化できていない部分が多々あります。*

#### パフォーマンス

**現状はあまり良い状態ではないと思うので今後していきたいな…という所です*

- useMemo/useCallbackを使えるところはちゃんと使う
- React.memoを用いたPureComponentの活用
- ContextAPIの活用

個人的な参考記事類

- https://times.hrbrain.co.jp/entry/react-hooks-performance#FunctionComponent
- https://www.techscore.com/blog/2018/12/02/react-when-the-render-will-be-called/
- https://numb86-tech.hatenablog.com/entry/2019/12/20/222412
- https://qiita.com/ossan-engineer/items/c3e5bd4d9bb4db04f80d
- https://mizchi.dev/202005271609-react-app-context

#### 新規ページの作成

本体で新しく機能を追加して新規にページを作成する場合、未ログイン・SEO観点が重要なページはRailsから値を渡してレンダリング、ログイン後のページ・SEO不要なページについてはRailsから値を渡すことは減らし、APIベースで作るようにしてください。

APIベースのページを増やしていきたい理由としては下記の通りです。

- ページャなどがある場合に初期に渡されるデータとAPIのデータにずれがあり、テストされづらくバグが見つかりにくい
- 渡されるデータの無駄な初期化コードがコンポーネント内に入る（場合によっては色々なデータが入ってきて長くなる）
- Next.jsに切り分けるなど分離の話が出たりするので、なるべく切り離ししやすくしておきたい
- スナップショットテスト向けにJSON:API形式のデータがpages向けに必要になり、子コンポーネントにはparse後の状態のデータが必要になり、2種類必要になる

**現状としてはRailsから渡されているページのほうが多いです*

また、この背景から新規ページを作る際にはpagesとrouteはなるべく1:1となるようにコンポーネントを作成してください。

## グローバルコンポーネント（モーダル、フラッシュメッセージとか）

- モーダル(GlobalModal.tsx)
- フラッシュメーセージ(FlashMessage/index.tsx)

現状フロントでグローバルなstate管理をする仕組みがないため、上記2種類がwindowに定義されています。
（railsのlayoutのviewよりレンダリングされています）

## スタイル

[Tailwindcss](https://tailwindcss.com/) と [emotion](https://emotion.sh) で構成されています。

基本的にはTailwindcssを使用しており、emotionは下記の状況で使われています

- Globalなスタイル定義（依存ライブラリのスタイルの上書き）
- Javascriptが必要なスタイル定義（多くはHEADER_HEIGHTを参照する箇所）
- その他複雑なStyle定義
- **Tailwindcss置き換え時にかなり置き換えに時間が必要だったものの一時期的な退避として*

### Tailwindcssの諸注意

#### classの付け方

各種値を参照してClassを付け替える際に通常のReactの `className` だけではハンドリングが煩雑になるため、多くの部分で[classnames](https://www.npmjs.com/package/classnames)を使用しています。

```ts
import classNames from 'classnames'
<Hoge className={classNames([
    'base',
    'additional',
    isHoge && 'is-hoge',
])}/>
```

*ここのルールは曖昧にスタートしているので現状書き方が混在しています。

#### メディアクエリの整理方法

A. メディアクエリによる上書きを隣に書く

```javascript
<Component className="flex items-center text-sm md:text-md lg:text-lg ..." />
```

B. メディアクエリによる上書きを列で分ける

```javascript
<Component className={classNames([
    'flex items-center text-sm ...',
    'md:text-md',
    'lg:text-lg',
]} />
```

Tailwindcssの書き換え時点では一旦Bでスタートしていますが、やってみた所感としては完全に場合による感じがしますので場合に応じて書いています。

Aは書きやすいものの書き換えが膨大だと後で見づらくなる可能性がありますが、例えばプロパティが2・3種類程度のシンプルなクラス名定義の場合にはAの方が手間も少なく見通しも特に悪くはないと思います。
Bは書くのに時間がかかり気味ですが、多くのプロパティを煩雑に書き換えたりする場合にAのパターンで理解するは結構難しいため、Bに書き換えたりしています。

#### スタイルの上書き特性

```scss
{
  color: red;
  
  &.active {
    color: white;
  }
}
```

このようなCSSがある場合に

```javascript
classNames([
    'text-red',
    isActive && 'text-white'
])
```

とやってしまいたくなりますが、こういうケースでCSSと違う所が__CSSの書き順をこちら側でコントロールできない__という所です。
上記の場合Tailwindcssの書き出しで `.text-red` のほうが後に定義されていると、詳細度は同じなので、クラスが両方ついていても、redが優先されて反映されます。なので上書きの感覚ではなく、__なるべく付け替えの気持ちで作業__をするとこういう衝突は防げるかと思います。

**とはいえ、全てを付け替えでやっていると複雑な上書きのケースでは難しいので、そういう場合はemotionを併用、が正解でしょうか。こういうケースは結構どうするとベストかの明確な解がないです*

## テーマカラー

基本的にはTailwindのクラス名で色付けを行います。
例外的に必要な箇所があるため、`frontend/constants/colors.ts` に定義しているので、各コンポーネントに読み込んで使用してください。

**Tailwindと完全に連携できておらず、Tailwindとの同期は現状breakpointを含め手動です。CSS variablesなどを利用するのが良いのかも？*

## メディアクエリ

css的なシンプルなプロパティの変更はTailwindcssに則って実装してください。
コンポーネントの出し分けが必要な際は `Desktop` / `MobileOrTablet` というコンポーネントを使用してください。
その他Javascript側で `isDesktop` のような判定が必要な場合には `import { useMediaQuery } from 'react-responsive'` を使用してください。

**Colorと同じで手動同期なのでどうにかしたい*

## アイコン
全般的にFont Awesomeを使用しています、以下を参考にしてください。
https://fontawesome.com/how-to-use/on-the-web/using-with/react

その他、独自のデザインのものに関しては[svgr](https://github.com/gregberge/svgr)を使用してsvgをReactコンポーネントに変換して読み込んでください。

`frontend/icon`にsvgファイルを追加後`yarn run icon`を実行で変換されます。
svgファイルはスネークケースで命名してください。


**有料プランのFont Awesome Pro使いたい。そうすれば個別案件入ってもすべてまかなえるのではないか、年$99、要相談*

## 多言語対応

コンポーネント内のラベルなどの言語はRails準拠で実装されており、そのyamlファイルの中身をReactコンポーネントに渡す形で実現しています。

`config/locales/*.yml` に言語を追加したのちコンポーネント内で `frontend/core/i18n.ts` モジュールをimportして使用してください。

本体更新の際にはen側の中身が浮かばない場合でも一旦日本語のままコピペしても良いのでen側に必ず同じプロパティを足すようにしてください。

各案件では特にi18nに強く依存する必要もないですが、Rails側でi18nが必ず日本語になるように調整してもらってください。（そのままだと英語設定ブラウザだとデフォルトが英語に向きます）

## テストの方針

ガッツリ書くと個別案件に移行した際のテストの書き換えが辛いので、snapshotをとる程度にしてます
`yarn run test`でテスト、`yarn run test -u`でスナップショットの更新です。

`yarn run test -u` をした場合スナップショットを更新してエラーが消えたのでOK、ではなくスナップショットの差分が、自分の修正した箇所であり、想定される内容であるかを必ず確認してください。

**現状スナップショットテストが足りない…状態です*
**将来的には主にロジック（カスタムhook/utils)系はテストを書いていけると良いのかなと思います*

## APIの設計

URL設計は概ねREST APIのような形で作られています。

リクエストパラメータ形式は一般的なREST APIに近いような気がしますので、API仕様に従ってください。

レスポンス周りのJSON構造は大枠JSON API(https://jsonapi.org/) の形式で返ってくるため、`getDataFromJson` を使用してパースしてください。

## 非Tailwindcss状態のプロジェクトに部分的に導入する方法

```bash
$ yarn add tailwindcsss
$ yarn tailwindcss init
```

```javascript
// postcss.config.js
require('tailwindcss'),
```

```scss
// frontend/entries/style.scss
@import 'tailwindcss/base';
@import 'tailwindcss/components';
@import 'tailwindcss/utilities';
```

必要に応じてtailwind.config.jsや他の関連ファイルも持ってくる。
