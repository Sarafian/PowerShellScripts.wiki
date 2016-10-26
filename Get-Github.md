## Information
[Get-Github](https://www.powershellgallery.com/packages/Get-Github/) downloads archives from github for the following cases. 

**Repository**
- Default branch `master`.
- Specified branch.
- Specified released artifact.

The script is available on PowerShell gallery.

## Install from gallery

```powershell
Install-Script -Name Get-Github -Scope CurrentUser -Force
```

## Save from gallery

```powershell
Save-Script -Name Get-Github -Path $env:TEMP -Force
```

## Using
Using the script for this repository would look like this 

```powershell
.\Get-Github.ps1 -User Sarafian -Repository PowerShellScripts
.\Get-Github.ps1 -User Sarafian -Repository PowerShellScripts -Branch develop
.\Get-Github.ps1 -User Sarafian -Repository PowerShellScripts -Tag v0.1
```

There is also the option to expand the downloaded archive.

```powershell
.\Get-Github.ps1 -User Sarafian -Repository PowerShellScripts -Expand
.\Get-Github.ps1 -User Sarafian -Repository PowerShellScripts -Branch develop -Expand
.\Get-Github.ps1 -User Sarafian -Repository PowerShellScripts -Tag v0.1 -Expand
```

`Get-Github.ps1` will output 
- the `FileInfo` for the archive it downloaded
- the `DirectoryInfo` for archive's expanded folder when using the `-Expand` parameter

## Automation

This is an example to download this repository and execute `Get-Github.ps1`. Please consider this as an example as it is self referencing

```powershell
Save-Script -Name Get-Github -Path $env:TEMP -Force
& "$($env:TEMP)\Get-Github.ps1" -User Sarafian -Repository PowerShellScripts -Expand
```

outputs

```powershell
    Directory: C:\Users\asarafian\AppData\Local\Temp\PowerShellScripts


Mode                LastWriteTime         Length Name
----                -------------         ------ ----
d-----        26-Oct-16   8:40 AM                PowerShellScripts-master
```

## Relative links

- [Get-Github.ps1 script on Powershell gallery](https://sarafian.github.io/post/powershell/get-github-script/) blog post.