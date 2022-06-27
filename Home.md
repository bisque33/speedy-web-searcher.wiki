Welcome to the speedy-web-searcher wiki!

Google Chromeで新しいタブのページで特定のページを開くには [New Tab Redirect](https://chrome.google.com/webstore/detail/new-tab-redirect/icpgjfneehieebagbmdbhnlpiopdcmna/related) を使う。

memo: 

- ブックマークバーを「新しいタブ」のみにしている場合、ブックマークバーが表示されない。
- ブラウザによって、「新しいタブ」を開いたときにフォーカスがアドレスバーになるかテキストボックスになるかが異なる。
- 「新しいタブ」を開いたとき、ページを開くのが一瞬遅い。その遅延で入力し始めた文字が欠ける場合がある。
- テキストボックスにURLを入力した時、そのページを開くようにしたい（ブラウザのバーと同じ動き）
  - アドレスバーはブラウザの閲覧履歴を補完するので、アドレスバーほどの保管はできない
  - 検索条件を指定しているのにページを開くのも変なので、直接開きたい場合はブラウザのアドレスバーに任せる
- 検索履歴をLocalStorageに保存して、検索候補として表示する
- Googleの検索ワードサジェストAPIを利用する
- 検索オプションの選択をいい感じにする