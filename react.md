compputed:[useMemo](https://ja.react.dev/reference/react/useMemo)
ref:useState,useRef(双方向バインドを行わないでいいjsの内部的状態の管理)
watch:監視して外部と連携するならuseEffect


## dir structure

### index.tsx, App.tsx

`index.tsx`はライブラリの初期化を行うファイル。vue/tsプロジェクトとかでもあるindex.tsと同じ。ページ依存しない処理を書く

`App.tsx`は画面表示などよりフロントエンドの処理に直接的なファイル

## useState
## useRef

[ref と state の違い](https://ja.react.dev/learn/referencing-values-with-refs#differences-between-refs-and-state)

## [useRef](https://ja.react.dev/reference/react/useRef)

## [useEffect](https://ja.react.dev/reference/react/useEffect)
reactで外部機能を連携させるための機能のこと。
ここでの外部機能とは、API呼び出しやサーバ通信を介してのCRUD処理など。

### 使わないでいいケース
公式リファレンス[escape hatches](https://ja.react.dev/learn/escape-hatches#you-might-not-need-an-effect)に必要ないケースの記載もある。


## practice

[escape hatch](https://ja.react.dev/learn/referencing-values-with-refs)

## tips

rafcと打つとコンポーネントのテンプレショートカットができる。
react arrow function component

<img width="500" alt="image" src="https://github.com/hiro-lapis/go-clean-architecture/assets/53115998/d90ba162-4f8f-40fd-9c4b-66a744eba596">
