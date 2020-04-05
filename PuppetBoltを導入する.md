エージェントレスな構成管理といえば`Ansible`ですが、旧来からエージェントな構成管理`Puppet`でお馴染みの`Puppet`からエージェントレスな構成管理として`Bolt`がリリースされました。この手の業界で`Windows`にさくっとインストールできるのは珍しく、まあ構成管理という程でもないけど、日常的な定型作業を自動化して仕事を楽にしようと思い、導入を考えました。（使えるかな…）

本家は[こちら](https://github.com/puppetlabs/bolt)ですね。

## Puppet Boltをインストールする。
### ChocolateyGetでパッケージを探す。
`PacageManagement`を使って`ChocolateyGet`で`Bolt`を探してみます。本家サイトからMSIとかのインストーラーで入れた方が手っ取り早いと言えば手っ取り早いのですが。
```PowerShell
PS > Set-ExecutionPolicy RemoteSigned -Scope Process
PS > Find-Package -ProviderName chocolateyget -Name *puppet*
Name                           Version          Source           Summary
----                           -------          ------           -------
puppet                         3.8.7            https://www.c...
puppet-agent.portable          1.10.4           https://www.c...
vscode-puppet                  0.25.2           https://www.c...
puppet-bolt                    2.3.1            https://www.c...
puppet-agent                   6.14.0           https://www.c...
poshpuppetreports              0.9.55           https://www.c...
```
ありました。`puppet-bolt                    2.3.1            https://www.c...`ですね。
