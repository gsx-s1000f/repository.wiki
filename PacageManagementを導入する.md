# PackageManagementのProviderをインストールする。

## Windows PowerShell（管理者）起動する。
`ミ田＋X`を押して、`Windows PowerShell（管理者）`を起動します。
## セキュリティポリシーを変更する。
まずは「*.ps1」ファイルを実行できる様にセキュリティポリシーを変更しましょう。対象はこのプロセスのみ。
```PowerShell
PS > Get-ExecutionPolicy
Restricted
PS > Set-ExecutionPolicy RemoteSigned -Scope Process
実行ポリシーの変更
実行ポリシーは、信頼されていないスクリプトからの保護に役立ちます。実行ポリシーを変更すると、about_Execution_Policies
のヘルプ トピック (https://go.microsoft.com/fwlink/?LinkID=135170)
で説明されているセキュリティ上の危険にさらされる可能性があります。実行ポリシーを変更しますか?
[Y] はい(Y)  [A] すべて続行(A)  [N] いいえ(N)  [L] すべて無視(L)  [S] 中断(S)  [?] ヘルプ (既定値は "N"):
```
ここは素直に`y`を入力しましょう。

## 現状のProviderを確認する。
まずは繋げられるプロバイダを確認します。
```PowerShell
PS > Find-PackageProvider

プロバイダー 'nuget v2.8.5.208' がインストールされていません。
nuget は、https://onegetcdn.azureedge.net/providers/Microsoft.PackageManagement.NuGetProvider-2.8.5.208.dll
から手動でダウンロードしてインストールすることができます。
PackageManagement で nuget を自動的にダウンロードしてインストールしますか?
[Y] はい(Y)  [N] いいえ(N)  [S] 中断(S)  [?] ヘルプ (既定値は "Y"):
```
一旦`n`で終わらせましょう。
```PowerShell
Name                           Version          Source           Summary
----                           -------          ------           -------
nuget                          2.8.5.208        https://onege... NuGet provider for the OneGet meta-package manager
psl                            1.0.0.210        https://onege... psl provider for the OneGet meta-package manager
chocolatey                     2.8.5.130        https://onege... ChocolateyPrototype provider for the OneGet meta-pa...
警告: 指定された PackageManagement プロバイダー 'NuGet' は使用できません。
```
とりあえず`nuget`なる`Provider`がないと何もできない様です。再度`Find-PackageProvider`を実行して、今度は`y`を入力します。

```PowerShell
Name                           Version          Source           Summary
----                           -------          ------           -------
nuget                          2.8.5.208        https://onege... NuGet provider for the OneGet meta-package manager
psl                            1.0.0.210        https://onege... psl provider for the OneGet meta-package manager
chocolatey                     2.8.5.130        https://onege... ChocolateyPrototype provider for the OneGet meta-pa...
PowerShellGet                  2.2.3            PSGallery        PowerShell module with commands for discovering, in...
DockerMsftProvider             1.0.0.8          PSGallery        PowerShell module with commands for discovering, in...
ChocolateyGet                  1.0.0.1          PSGallery        An PowerShell OneGet provider that discovers packag...
DockerProvider                 0.0.0.3          PSGallery        PowerShell module with commands for discovering, in...
NanoServerPackage              1.0.1.0          PSGallery        A PackageManagement provider to  Discover, Save and...
GitLabProvider                 1.3.8            PSGallery        GitLab PackageManagement provider
ContainerImage                 0.6.4.0          PSGallery        This is a PackageManagement provider module which h...
DockerMsftProviderInsider      1.0.0.2          PSGallery        PowerShell module with commands for discovering, in...
GistProvider                   0.6              PSGallery        Gist-as-a-Package - PackageManagement  PowerShell P...
GitHubProvider                 0.5              PSGallery        GitHub-as-a-Package - PackageManagement PowerShell ...
0install                       2.17.2           PSGallery        OneGet Package Provider for Zero Install
TSDProvider                    0.2              PSGallery        PowerShell PackageManager provider to search & inst...
OfficeProvider                 1.0.0.1          PSGallery        OfficeProvider allows users to install Microsoft Of...
AppxGet                        0.1.0.1          PSGallery        Powershell Package Management (OneGet) Provider for...
MyAlbum                        0.1.2            PSGallery        MyAlbum provider discovers the photos in your remot...
WSAProvider                    1.0.0.4          PSGallery        Provider to Discover, Install and inventory windows...
ChocoOneGet                    0.4.0            PSGallery        OneGet provider for Chocolatey
Chocolatier                    1.0.4            PSGallery        Package Management (OneGet) provider that facilitat...
Pacman-Provider                0.0.1            PSGallery        Pacman provider enables installation of pacman pack...
```
いきなりたくさん出てきました。それでは実際にインストールされている`Provider`を見てみましょう。
```PowerShell
PS > Get-PackageProvider
Name                     Version          DynamicOptions
----                     -------          --------------
msi                      3.0.0.0          AdditionalArguments
msu                      3.0.0.0
NuGet                    2.8.5.208        Destination, ExcludeVersion, Scope, SkipDependencies, Headers, FilterOnTag...
PowerShellGet            1.0.0.1          PackageManagementProvider, Type, Scope, AllowClobber, SkipPublisherCheck, ...
Programs                 3.0.0.0          IncludeWindowsInstaller, IncludeSystemComponent
PS > Get-PackageSource                                                                               
Name                             ProviderName     IsTrusted  Location
----                             ------------     ---------  --------
PSGallery                        PowerShellGet    False      https://www.powershellgallery.com/api/v2
```
こんな感じでした。

## PackageProviderをインストールする。
`chocolatey`と`ChocolateyGet`のどちらを使うか悩みましたが、とりあえず`ChocolateyGet`を使うことにしました。（ネットの評判では全社がダメだから後者。みたいに書いているところはありましたが、後者について語られているところが見当たらず…）
```PowerShell
PS > Find-PackageProvider ChocolateyGet

Name                           Version          Source           Summary
----                           -------          ------           -------
ChocolateyGet                  1.0.0.1          PSGallery        An PowerShell OneGet provider that discovers packag...
```
しっかり見つけて来てくれました。では、見つけたプロバイダをインストールしましょう。
```PowerShell
PS > Find-PackageProvider ChocolateyGet | Install-PackageProvider

パッケージは、信頼済みとマークされていないパッケージ ソースから取得されています。
'PSGallery' からソフトウェアをアンインストールしますか?
[Y] はい(Y)  [A] すべて続行(A)  [N] いいえ(N)  [L] すべて無視(L)  [S] 中断(S)  [?] ヘルプ (既定値は "N"):
```
なぜアンインストール？どこかのサイトでも見た気がするので、ここは`y`で進めます。
```PowerShell

Name                           Version          Source           Summary
----                           -------          ------           -------
ChocolateyGet                  1.0.0.1          PSGallery        An PowerShell OneGet provider that discovers packag...
```
インストール完了しました。もう一度確認して見ましょう。
```PowerShell
PS C:\WINDOWS\system32> Get-PackageProvider

Name                     Version          DynamicOptions
----                     -------          --------------
ChocolateyGet            1.0.0.1          AdditionalArguments
msi                      3.0.0.0          AdditionalArguments
msu                      3.0.0.0
NuGet                    2.8.5.208        Destination, ExcludeVersion, Scope, SkipDependencies, Headers, FilterOnTag...
PowerShellGet            1.0.0.1          PackageManagementProvider, Type, Scope, AllowClobber, SkipPublisherCheck, ...
Programs                 3.0.0.0          IncludeWindowsInstaller, IncludeSystemComponent


PS C:\WINDOWS\system32> Get-PackageSource

Name                             ProviderName     IsTrusted  Location
----                             ------------     ---------  --------
PSGallery                        PowerShellGet    False      https://www.powershellgallery.com/api/v2
```
はい。`PackageProvider`が追加されました。あ…。`PackageSource`は増えないんですね…。

## 動作確認
試しに動かしてみましょう。vscodeがあるか探してみます。
```PowerShell
PS > Find-Package vscode

Choco.exe is required to continue
ChocolateyGet is built on Choco.exe. Do you want ChocolateyGet to install Choco.exe from
'https://chocolatey.org/install.ps1' now?
[Y] はい(Y)  [N] いいえ(N)  [S] 中断(S)  [?] ヘルプ (既定値は "Y"): 
```
と。まだChocolateyGetのセットアップが終わっていなかった様です。`y`をおして`install`を終わらせましょう。
```PowerShell

Name                           Version          Source           Summary
----                           -------          ------           -------
vscode                         1.0              PSGallery        DSC resources for installing and managing Microsoft...
vscode                         1.43.2           https://www.c...
```
と検索結果が表示されました。…ChocolateyGetちゃうやん…。

# アプリケーションをインストールする。
## インストールするアプリを探す。
それではVisualStudioCodeをインストールしてみましょう。先ほどは
```PowerShell
PS > Find-Package VisualStudioCode                                                                   
Name                           Version          Source           Summary
----                           -------          ------           -------
VisualStudioCode               1.23.1.20180730  https://www.c...
```
先ほどvscodeで検索した時と結果が違いますね…。取得元がわからないのでもう一度。
```PowerShell
PS > Find-Package vscode | Format-Table -AutoSize

Name   Version Source                     Summary
----   ------- ------                     -------
vscode 1.43.2  https://www.chocolatey.org
vscode 1.0     PSGallery                  DSC resources for installing and managing Microsoft Visual Studio Code editor


PS > Find-Package VisualStudioCode | Format-Table -AutoSize                                          
Name             Version         Source                     Summary
----             -------         ------                     -------
VisualStudioCode 1.23.1.20180730 https://www.chocolatey.org
```
vscodeで検索した方がバージョンが新しいですね…？本家のサイトで見てもこのバージョンみたいです。
```PowerShell
PS C:\WINDOWS\system32> Find-Package vscode | foreach-object{$_.Name + "," + $_.ProviderName + "," + $_.Version}        vscode,PowerShellGet,1.0
vscode,ChocolateyGet,1.43.2
```
`Cocolatey`で見てみても`choco install vscode`なので間違いないでしょう。（ほんとに？）

## アプリケーションをインストールする。
目標が定まったのでインストールを実行します。
```PowerShell
PS > Install-Package -ProviderName ChocolateyGet -name vscode                                        
パッケージは、信頼済みとマークされていないパッケージ ソースから取得されています。
'https://www.chocolatey.org' からソフトウェアをアンインストールしますか?
[Y] はい(Y)  [A] すべて続行(A)  [N] いいえ(N)  [L] すべて無視(L)  [S] 中断(S)  [?] ヘルプ (既定値は "N"):
```
いつものやつですね。相変わらず「アンインストール」ですが。`y`で。
```PowerShell
Are you sure you want to perform this action?
Installing package 'vscode'. By Installing you accept licenses for the package(s). The package possibly needs to run
'chocolateyInstall.ps1'.
[Y] はい(Y)  [N] いいえ(N)  [S] 中断(S)  [?] ヘルプ (既定値は "Y"):
```
今更後には引けません。`y`で。
```PowerShell

Name                           Version          Source           Summary
----                           -------          ------           -------
vscode                         v1.43.2          https://www.c...
```
インストールが終わった様です。スタートメニューを見たところ、VSCodeが登録されていました。

## アプリケーションを更新する
これが参考になるのかな？調査中…。
[Update-Package (Visual Studio パッケージ マネージャー コンソール)](https://docs.microsoft.com/ja-jp/nuget/reference/ps-reference/ps-ref-update-package)



# 参考文献
先人たちの御苦労を参考にさせていただきました。誠にありがとうございました。
* [Windows 10でPackageManagement (OneGet) + Chocolateyでアプリ管理](https://rcmdnk.com/blog/2016/03/11/computer-windows-chocolatey-packagemanagement/)
* [PackageManagement＋ChocolateyGet によるパッケージ管理](https://qiita.com/akiakishitai/items/7921133d75e0dce6afa4)
* [WindowsのPackageManagementについての知見まとめ](https://qiita.com/k_takashi0309/items/3992b8ee68c256202bcf)
* [Windows10 PackageManagementの導入](https://qiita.com/icbmuma/items/ceb55a497efd934bab38)
* [PackageManagement に挑戦その２](https://hutoncallsme.azurewebsites.net/post/packagemanagement1)
* [PowerShellのPackageManagementでChocolateyGetを使う](https://stuncloud.wordpress.com/2017/09/11/powershellget/)
* [Memo/Windows/PackageManagement](https://dexlab.net/pukiwiki/index.php?Memo/Windows/PackageManagement)

