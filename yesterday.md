# 2026/12/28 - 2027/01/03

- custard:
    - [ ] クレジットカードの明細マッチングアプリの改修
        - [ ] 辞書による絞り込み機能（ものによっては金額がマッチしないものでもマッチさせる、年1回の支払いや外貨での支払いをそれに）
            - 2026/12/31 - 2027/01/01: 実装再開
            - 2027/01/02: ちょっとだけデバッグ。そういえばデフォルト引数は実装してなかったな...。まあ、あまり好きな機能じゃないし、ちょっといい構文も思い浮かばないから今は実装しない方向で
        - [ ] 1年間遡って家計簿を読む
    - [x] `ProvidedSymbolsConfig.modulePaths`をオブジェクト型に変更する
        - 2026/12/28: 先にこっちを一部やってしまうか。`__prop__`をいじられる問題をどうしよう
            - 根本的には、やっぱJavaScriptでやるのを諦めろって話だなぁ。あるいは分離した環境を作るか。いずれにしても一旦気にしないことにしよう
        - 2026/12/29 - 2026/12/30: 実装引き続き
        - 2026/12/31: できたっぽい
    - [ ] Tampermonkeyのスクリプトの改修
    - [ ] Wasm GCの勉強・実装計画
        - [ ] wabgen-gen (Wasm binary generator library generator)
- 読書など:
    - [Build an AI Agent (From Scratch)](https://www.manning.com/books/build-an-ai-agent-from-scratch)
        - 2026/10/27 - 2027/01/02

[先週の記録はこちら](https://github.com/igrep/daily-commits/blob/9560b461249e17205007404a1632050c01e2255e/yesterday.md)
