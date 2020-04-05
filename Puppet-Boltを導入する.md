エージェントレスな構成管理といえば`Ansible`ですが、旧来からエージェントな構成管理`Puppet`でお馴染みの`Puppet`からエージェントレスな構成管理として`Bolt`がリリースされました。この手の業界で`Windows`にさくっとインストールできるのは珍しく、まあ構成管理という程でもないけど、日常的な定型作業を自動化して仕事を楽にしようと思い、導入を考えました。（使えるかな…）

本家は[こちら](https://github.com/puppetlabs/bolt)ですね。

# Puppet Boltをインストールする。
今回は`PacageManagement`を使って`ChocolateyGet`で`Bolt`をインストールします。本家からインストーラをもらって来てもいいと思います。
## ChocolateyGetからインストールする。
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
## Puppet Boltをインストールする。
結果が一つしかないので一気にいっちゃいましょう。
```PowerShell
PS C:\> Find-Package -ProviderName chocolateyget -Name *puppet-bolt* | Install-Package                                  
パッケージは、信頼済みとマークされていないパッケージ ソースから取得されています。
'https://www.chocolatey.org' からソフトウェアをアンインストールしますか?
[Y] はい(Y)  [A] すべて続行(A)  [N] いいえ(N)  [L] すべて無視(L)  [S] 中断(S)  [?] ヘルプ (既定値は "N"):  
```
はい。`y`でしばらく待てばインストール完了です。

# Boltを使ってみる。
## ヘルプを見よう。
まずはちゃんとインストールできている確認を含めてヘルプを見てみます。
```PowerShell
PS C:\> bolt -h                                                                                                         NAME
    bolt

USAGE
    bolt <subcommand> [action] [options]

DESCRIPTION
    Bolt is an orchestration tool that automates the manual work it takes to
    maintain your infrastructure.

SUBCOMMANDS
    apply             Apply Puppet manifest code
    command           Run a command remotely
    file              Upload a local file or directory
    group             Show the list of groups in the inventory
    inventory         Show the list of targets an action would run on
    plan              Convert, show, and run Bolt plans
    project           Create and migrate Bolt projects
    puppetfile        Install and list modules and generate type references
    script            Upload a local script and run it remotely
    secret            Create encryption keys and encrypt and decrypt values
    task              Show and run Bolt tasks

GLOBAL OPTIONS
    -h, --help                       Display help
        --version                    Display the version
        --debug                      Display deb
```
`SUBCOMMANDS`まで入力してから -h or --help で詳細が見られるみたいです。

## あれをしよう。

## これをしよう。

## どうしよう。


# 参考文献
偉大なる先人の歩みの後に私は立っています。

* [Puppetが開発した新たな構成管理ツール「Bolt」を使ってみる](https://knowledge.sakura.ad.jp/22188/)
* [[Bolt] エージェントレスなインフラ自動化ツール「Puppet Bolt」かんたんチュートリアル](https://tekunabe.hatenablog.jp/entry/2018/12/20/bolt_intro)
* [Bolt Hands-on Lab](https://puppetlabs.github.io/bolt/)

