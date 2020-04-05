エージェントレスな構成管理といえば`Ansible`ですが、旧来からエージェントな構成管理`Puppet`でお馴染みの`Puppet`からエージェントレスな構成管理として`Bolt`がリリースされました。この手の業界で`Windows`にさくっとインストールできるのは珍しく、まあ構成管理という程でもないけど、日常的な定型作業を自動化して仕事を楽にしようと思い、導入を考えました。（使えるかな…）

本家は[こちら](https://github.com/puppetlabs/bolt)ですね。

## Puppet Boltをインストールする。
今回は`PacageManagement`を使って`ChocolateyGet`で`Bolt`をインストールします。本家からインストーラをもらって来てもいいと思います。
### ChocolateyGetからインストールする。
いつもの儀式。
```PowerShell
PS > Set-ExecutionPolicy RemoteSigned -Scope Process
```
`Puppet-bolt`を探します。
```PowerShell
PS > find-package -ProviderName chocolateyget -Name *puppet-bolt*                                                    
Name                           Version          Source           Summary
----                           -------          ------           -------
puppet-bolt                    2.3.1            https://www.c...
```
結果が一つしかないので一気にいっちゃいましょう。
```PowerShell
PS C:\> Find-Package -ProviderName chocolateyget -Name *puppet-bolt* | Install-Package                                  
パッケージは、信頼済みとマークされていないパッケージ ソースから取得されています。
'https://www.chocolatey.org' からソフトウェアをアンインストールしますか?
[Y] はい(Y)  [A] すべて続行(A)  [N] いいえ(N)  [L] すべて無視(L)  [S] 中断(S)  [?] ヘルプ (既定値は "N"):  
```
はい。`y`で。

