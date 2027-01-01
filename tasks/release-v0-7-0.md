# v0.7.0 を公開する（chrome-bridge-sdk 0.7 への追随）

**完了条件:** kiari 0.7.0 が PyPI に出ていて、kiari-plugins と spirits-garden の `projects/cognition-node` の lock が 0.7.0 になっている。

**今（2027-01-01）:** 依存・lock・文書は main に入れた。**公開していいかを kiarina に聞く**（kiarina は「公開は改めて聞きます」の案を了承。2027-01-01）。それまで版は上げず、tag も打たない。

**なぜ急ぐか:** SDK は同じ minor のサーバーとしか組めない。Spirits アプリの本番は 2027-01-01 に Chrome Bridge 0.7.0 のサーバーになったので、公開済みの kiari 0.6.0 は、そのアプリが動いている PC の 8765 では `chrome` の道具を使えない（`IncompatibleServerError`）。

## 公開するとき（`docs/runbooks/release.md`）

1. 公開済みの kiarina だけで動くか（`UV_NO_SOURCES=1` の sync・lint・テスト）: PyPI の kiarina 2.50.2 で通った（2027-01-01、561 passed / 9 skipped）。日が空いたらもう一度見る。
   `kiarina[all]` の下限は 2.36.1 のまま。help と profile のひな形の例 `gpt-sol` は 2.46.0 からなので、下限を 2.50.2 に上げて出す（勧め）
2. `mise run pyproject:bump-version 0.7.0`、`mise run changelog:bump-version 0.7.0`、`mise run ci`
3. `pyproject.toml`・`CHANGELOG.md`・`uv.lock` を commit（`chore: release v0.7.0`）し、tag `v0.7.0` を push する。`release-pypi.yml` が GitHub Release と PyPI へ出す
4. PyPI に出たのを見てから、kiari-plugins と spirits-garden の `projects/cognition-node` の lock を更新する
5. ローカルの `kiari` コマンドの更新は、agent リポジトリの `docs/runbooks/kiari-tool-update.md`

## 版を 0.7.0 にする理由

道具の引数は変わらないが、0.6 系のサーバーとは組めなくなる。0.6.0 のとき（chrome-bridge-sdk 0.6 への追随）と同じ扱い。
