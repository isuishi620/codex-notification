## Codex Notification

Windows 11 の Codex VSCode 拡張で、作業完了時にトースト通知を受け取れるようにするまでの流れを、実際にやった順番でまとめる。

## 結論
- `BurntToast` を使って、Codex の作業完了時に Windows のトースト通知を出せるようにした
- `config.toml` の `notify` は `pwsh` ではなく `powershell.exe` を明示指定する必要があった
- `notify.ps1` は日本語文字化けを避けるため、Unicode コードポイントから文字列を組み立てる形にした
- `config.toml` 修正後は VS Code を再起動して、拡張側に新しい設定を読ませる必要があった
- 最終的に、通知本文は正常表示され、通知音は `Reminder`、完了時に 1 回だけ通知される状態になった

## 取り組んだこと
1. まず、Windows でトースト通知を出すための PowerShell モジュール [BurntToast](https://github.com/Windos/BurntToast) を入れた
```powershell
Install-Module -Name BurntToast -Scope CurrentUser
```

2. Codex の通知設定として、`C:\Users\(ユーザー名)\.codex\config.toml` に `notify` を書いた
- 最初は `pwsh` を使う想定で、こうしていた
```toml
notify = ["pwsh", "C:\\Users\\(ユーザー名)\\.codex\\notify.ps1"]
```

3. `C:\Users\(ユーザー名)\.codex\notify.ps1` を作り、通知の中身を書くようにした
- 最初は素直に日本語文字列をそのまま書いていた
```powershell
New-BurntToastNotification -Text "Codex", "処理が完了しました" -Sound Default
```

4. Codex VSCode 拡張で試したが、通知が来なかった
- ここで、BurntToast が悪いのか、設定が悪いのか、Codex 側の起動方法が悪いのかを順番に切り分けた

5. `config.toml` と `notify.ps1` が正しい場所にあることを確認した
- さらに `BurntToast` は Windows PowerShell 側には入っていることも確認した

6. `notify.ps1` を `powershell.exe -NoProfile -File ...` で直接実行すると正常終了した
- つまり、通知スクリプト自体は動いていた

7. 原因は `notify = ["pwsh", ...]` だった
- この環境には `pwsh` が入っておらず、Codex が通知コマンドを起動できていなかった

8. そこで `config.toml` を、存在する Windows PowerShell を明示指定する形に修正した
```toml
notify = ["C:\\WINDOWS\\System32\\WindowsPowerShell\\v1.0\\powershell.exe", "-NoProfile", "-File", "C:\\Users\\(ユーザー名)\\.codex\\notify.ps1"]
```

9. この時点で、新しく起動した `codex exec` では通知フックが動くことを確認できた
- ただし VSCode 拡張の中で既に動いていた Codex プロセスは古い設定を掴んだままだった

10. そのため、`config.toml` を直したあとに VS Code を再起動した
- これで拡張側も新しい `notify` 設定を読むようになった

11. 再起動後は通知自体は来るようになったが、通知メッセージの日本語が文字化けした
- ここで問題は「通知が来るか」から「通知の文字列を正しく出せるか」に変わった

12. 原因は `notify.ps1` の文字コードだった
- Windows PowerShell 5.1 では、BOM なし UTF-8 の日本語リテラルが文字化けしやすかった

13. そこで `notify.ps1` は日本語を直接書かず、ASCII だけで Unicode コードポイントから文字列を組み立てる形に直した
```powershell
$message = [string]::Concat(
  [char]0x51E6,
  [char]0x7406,
  [char]0x304C,
  [char]0x5B8C,
  [char]0x4E86,
  [char]0x3057,
  [char]0x307E,
  [char]0x3057,
  [char]0x305F
)

New-BurntToastNotification -Text "Codex", $message -Sound Default
```

14. 修正後に再テストすると、通知は来るし、メッセージの文字化けもなくなった

15. 通知音は `Default` のままでも動くが、最後に好みに合わせて `Reminder` に変更した
```powershell
$message = [string]::Concat(
  [char]0x51E6,
  [char]0x7406,
  [char]0x304C,
  [char]0x5B8C,
  [char]0x4E86,
  [char]0x3057,
  [char]0x307E,
  [char]0x3057,
  [char]0x305F
)

New-BurntToastNotification -Text "Codex", $message -Sound Reminder
```

16. 最後に、少し待ってからターンを終了する単発テストを行い、実運用に近い形で「最後の完了時に 1 回だけ通知が来る」ことも確認できた
- これで、「通知が来て、見に行くと作業が終わっている」という使い方ができる状態になった

17. 最終的な状態
- `BurntToast` はインストール済み
- `config.toml` は `powershell.exe` を明示指定する設定
- `notify.ps1` は文字化けしない実装
- 通知音は `Reminder`
- VS Code 再起動後、Codex の作業完了時に通知が届く
