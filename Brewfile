# Homebrew でインストールするもの

# --- CLI ---
brew "git"
brew "gh"
brew "chezmoi"
brew "mise"
brew "neovim"
brew "gcc"
brew "swift-format"
brew "xcodegen"
brew "mas"

# --- 標準コマンドの代わり（エイリアスは .zshrc） ---
brew "eza"        # ls: 色・アイコン・git 状態・ツリー表示
brew "bat"        # cat: シンタックスハイライト・行番号
brew "ripgrep"    # grep: rg。高速で .gitignore を見る
brew "fd"         # find: 速くて書きやすい
brew "fzf"        # あいまい検索。Ctrl-R で履歴、Ctrl-T でファイル
brew "zoxide"     # cd: z <名前の一部> でよく行くディレクトリへ
brew "git-delta"  # git diff を見やすく
brew "jq"         # JSON の整形・抽出

# CI ではサインインできず時間もかかるので入れない
unless ENV["CI"]
  # --- アプリ ---
  # 既存アプリは App Management の保護で adopt できないので、無いときだけ入れる
  def app(token, name) = (cask token unless File.exist?("/Applications/#{name}.app"))

  cask "1password-cli"
  cask "google-drive"
  app "1password", "1Password"
  app "asana", "Asana"
  app "claude", "Claude"
  app "thebrowsercompany-dia", "Dia"
  app "discord", "Discord"
  app "drawio", "draw.io"
  app "figma", "Figma"
  app "ghostty", "Ghostty"
  app "google-chrome", "Google Chrome"
  app "karabiner-elements", "Karabiner-Elements"
  app "microsoft-teams", "Microsoft Teams"
  app "nani", "Nani"
  app "notion", "Notion"
  app "obsidian", "Obsidian"
  app "onedrive", "OneDrive"
  app "raycast", "Raycast"
  app "sf-symbols", "SF Symbols"
  app "tableplus", "TablePlus"
  app "visual-studio-code", "Visual Studio Code"
  app "zoom", "zoom.us"

  # --- Mac App Store ---
  mas "Slack", id: 803453959
  mas "Xcode", id: 497799835
  mas "RunCat Neo", id: 6757801838
end
