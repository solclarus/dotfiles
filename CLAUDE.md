# dotfiles

macOS (Apple Silicon) 用の dotfiles。chezmoi（設定ファイル）+ mise（言語ランタイム）+ Homebrew（CLI・アプリ）。
設定はほぼ Claude Code が変更する前提で、以下の手順を必ず守る。

## 大原則: 編集するのはこのリポジトリ（~/dotfiles）

- `~/.config/...` などホーム側のファイルを直接編集しない。`chezmoi apply` で上書きされて消える
- 編集は source 側（例: `private_dot_config/zsh/dot_zshrc`）→ `chezmoi apply` で反映
- ファイル名の対応: `dot_` = `.`、`private_` = パーミッション 600/700、`.tmpl` = テンプレート（変数は `.chezmoidata.toml`）

## 作業手順

1. 始める前に `chezmoi status` を見る。差分があれば、ホーム側が手で変えられている
   - 残す変更なら `chezmoi re-add <ホーム側のパス>` で source に取り込む（テンプレートは re-add できないので手で反映）
   - いらない変更なら `chezmoi apply` で戻す（確認してから）
2. source を編集する
3. `chezmoi diff` で確認 → `chezmoi apply`
4. `sh scripts/verify.sh` で検証
5. コミットはユーザーに頼まれたときだけ

## どこに何を書くか

| やりたいこと | 編集する場所 |
|---|---|
| CLI・アプリの追加/削除 | `Brewfile`（変更すると `chezmoi apply` で `brew bundle` が走る） |
| 既に手で入れたアプリを Brewfile に載せる | `app "<cask>", "<.app 名>"`（無いときだけ入れる。App Management の保護で adopt できないため） |
| Mac App Store のアプリ | `Brewfile` の `mas`（ID は `mas list` / `mas search`） |
| Node / Python など言語・npm グローバルツール | `private_dot_config/mise/config.toml` |
| macOS の設定（defaults） | `run_onchange_after_30-macos-defaults.sh`（変更時だけ実行される。`verify.sh` の `check_default` にも主要なものを足す） |
| zsh（PATH・エイリアス・プロンプト） | `private_dot_config/zsh/dot_zshrc`（環境変数の基本は `dot_zshenv`、ログイン時は `dot_zprofile`） |
| git | `private_dot_config/git/config.tmpl` |
| ホームに置かないファイル | `.chezmoiignore` |

- アプリを削除したら Brewfile からも消す。Brewfile にあるのにアプリが無い状態を作らない
- 新しいコマンドを入れたら `scripts/verify.sh` のコマンド一覧にも足す
- macOS 設定の現在値は `defaults read <domain> <key>` で確認できる。UI で変えた設定を取り込むときもこれで値を調べる

## 秘密情報

- このリポジトリに秘密情報（トークン・パスワード）を書かない。公開リポジトリ
- 秘密は 1Password に置く。SSH と git 署名は 1Password の SSH エージェント
- プロジェクトの環境変数は各プロジェクトの `.env.tpl`（`op://` 参照）+ `op run`

## CI

`.github/workflows/test.yml` が macOS ランナーで `install.sh` から新規セットアップを試し、`verify.sh` を通す。
shellcheck もかかるので、シェルスクリプトを変えたら `shellcheck` を通す。
