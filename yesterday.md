# 2026/11/30 - 2026/12/06

- custard:
    - [ ] クレジットカードの明細マッチングアプリの改修
        - [ ] 辞書による絞り込み機能（ものによっては金額がマッチしないものでもマッチさせる、年1回の支払いや外貨での支払いをそれに）
            - 2026/11/30 - 2026/12/06: 辞書を評価する機能の実装
                - 2026/12/03: よくよく考えたら`transpileModule`を使うよりREPL用の`Context`を一時的に作って`evalString`を使えるようにする方が確実なのでは。`transpileModule`で出力したコードは一旦ファイルに書き出す前提のはずだし。`Context`をユーザー向けの構造として公開するかどうかが悩ましいね。とか考えているうちにバグを見つけた
                - 2026/12/06: ユーザー側で`Context`を作る処理のAPIをどうしようか
        - [ ] 1年間遡って家計簿を読む
    - [ ] Tampermonkeyのスクリプトの改修
    - [ ] Wasm GCの勉強・実装計画
        - [ ] wabgen-gen (Wasm binary generator library generator)
- 読書など:
    - [Build an AI Agent (From Scratch)](https://www.manning.com/books/build-an-ai-agent-from-scratch)
        - 2026/10/27 - 2026/12/06

[先週の記録はこちら](https://github.com/igrep/daily-commits/blob/6b7e03c048e68c1eb5a1ad36ac3c51ca3a92a87f/yesterday.md)
