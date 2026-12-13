# 2026/12/07 - 2026/12/13

- custard:
    - [ ] クレジットカードの明細マッチングアプリの改修
        - [ ] 辞書による絞り込み機能（ものによっては金額がマッチしないものでもマッチさせる、年1回の支払いや外貨での支払いをそれに）
            - 2026/12/07: 辞書を評価する機能の実装。`Context`を作る処理ができたはず。`evaluateIn`と併せて`custard-lang/test`にもテスト追加しておこう
            - 2026/12/08: `evaluateIn`はどうせ`evaluate`から呼ばれていてそのテストは既にあるので、新しく作った`evaluateFile`のテストを書くことにした。一旦ファイルに中身を書かないといけないので面倒くさい
            - 2026/12/09: `evaluateFile`のテスト実装中
            - 2026/12/10: `evaluateFile`のテストがほぼ出来た
            - 2026/12/11: `evaluateFile`のテストを少し変えたところ、`testFormAsModule`の仕様を少し変えないとうまく行かない箇所があることに気付いた。
            - 2026/12/12: `evaluateFile`のテストが今度こそほぼ出来た
            - 2026/12/13: `evaluateFile`のテストが出来た
            - [ ] `ProvidedSymbols.modulePaths`をオブジェクト型でもよいことにする（`Map`はdeprecatedにしたい）
        - [ ] 1年間遡って家計簿を読む
    - [ ] Tampermonkeyのスクリプトの改修
    - [ ] Wasm GCの勉強・実装計画
        - [ ] wabgen-gen (Wasm binary generator library generator)
- 読書など:
    - [Build an AI Agent (From Scratch)](https://www.manning.com/books/build-an-ai-agent-from-scratch)
        - 2026/10/27 - 2026/12/13

[先週の記録はこちら](https://github.com/igrep/daily-commits/blob/8f29d81c0acaee1d9ea557e726a3ecf6c957495e/yesterday.md)
