## Information
[Get-Github.ps1](Source\Scripts\Github\Get-Github.ps1) downloads archives from github for the following cases

**Repository**
- Default branch `master`.
- Specified branch.
- Specified released artifact.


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

## Automation

This is an example to download this repository and execute `Get-Github.ps1`. Please consider this as an example as it is self referencing

```powershell
Save-Script -Name Get-Github -Path $env:TEMP -Force
& "$($env:TEMP)\Get-Github.ps1" -User Sarafian -Repository PowerShellScripts -Expand
```

## Relative links

- [Get-Github.ps1 script on Powershell gallery](https://sarafian.github.io/post/powershell/get-github-script/) blog post.