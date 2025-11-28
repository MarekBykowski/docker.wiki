# Installing Vim on Windows, Adding It to PATH, and Running a PowerShell Script

## 1. Install Vim Using Winget
`winget install vim.vim`

## 2. Add Vim to the SYSTEM PATH
`setx /M PATH "$($env:PATH);C:\Program Files\Vim\vim91"`

Then close all PowerShell windows and open a new one.  
Verify with: `where vim`

## 3. Create a PowerShell Script Using Vim
Open a script file:  
`vim docker_run.ps1`

The paste
```
docker run --rm --name marek --hostname my-docker -p 6660:22 -p 6661:5900 -p 6662:6080 --privileged -e XRES=1920x966x24 marekbykowski/ubuntu-vnc:22.04-marek
```

## 4. Allow PowerShell Scripts to Run (One-Time)
`Set-ExecutionPolicy RemoteSigned -Scope CurrentUser`

## 5. Run the Script
`.\docker_run.ps1`

## Summary
- Install Vim → `winget install vim.vim`  
- Add to PATH → `setx /M PATH "$($env:PATH);C:\Program Files\Vim\vim91"`  
- Create script → `vim docker_run.ps1`  
- Enable execution → `Set-ExecutionPolicy RemoteSigned`  
- Run script → `.\docker_run.ps1`
