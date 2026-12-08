## Bulk software install and configuration on Windows Server

> **Archived:** kept for reference, no longer maintained. File names are in Portuguese.

A set of scripts written to automate, at scale, the installation and configuration of company software on Windows Server machines:

1. Download programs and install them automatically
2. Import new Windows Firewall rules
3. Shrink a volume and format NTFS automatically
4. Extract WinRAR archives with automatic naming
5. Call another script from PowerShell
6. Import environment variables
7. Bulk installer for EXE and MSI packages

### Compatibility

- Written in PowerShell 4.0
- Works on most Windows versions, except Windows Server 2012 and Windows 7

### Executables

- Can be converted to `.exe` with [ps2exe](https://github.com/MScholtes/PS2EXE)

### Flexibility

- Run each script on its own or all together
- Adaptable to different large-scale deployment scenarios
