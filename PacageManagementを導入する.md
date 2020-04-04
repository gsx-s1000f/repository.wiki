## PackageManagementのProviderをインストールする。

### Windows PowerShell（管理者）起動する。
### セキュリティポリシーを変更する。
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

### 現状のProviderを確認する。
まずは現状を確認します。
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

### PackageProviderをインストールする。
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

## 使ってみる。
### アプリケーションのインストール。
それでは





Windows 10でPackageManagement (OneGet) + Chocolateyでアプリ管理 https://rcmdnk.com/blog/2016/03/11/computer-windows-chocolatey-packagemanagement/
PackageManagement＋ChocolateyGet によるパッケージ管理 https://qiita.com/akiakishitai/items/7921133d75e0dce6afa4
WindowsのPackageManagementについての知見まとめ https://qiita.com/k_takashi0309/items/3992b8ee68c256202bcf
Windows10 PackageManagementの導入 https://qiita.com/icbmuma/items/ceb55a497efd934bab38
PackageManagement に挑戦その２ https://hutoncallsme.azurewebsites.net/post/packagemanagement1
PowerShellのPackageManagementでChocolateyGetを使う https://stuncloud.wordpress.com/2017/09/11/powershellget/
