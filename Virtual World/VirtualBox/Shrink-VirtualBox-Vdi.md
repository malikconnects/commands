### Step 1: Inside Windows VM (PowerShell as Admin)
```powershell as admin
cd C:\
.\sdelete.exe -z C:
```
*(Wait for 100%, then Shut Down the VM completely)*
-----------------------------------------------------------------
### Step 2: On Host PC (Normal PowerShell)
```powershell normal
cd "C:\Program Files\Oracle\VirtualBox"
.\VBoxManage.exe modifymedium disk "D:\Path\To\Your\Windows.vdi" --compact
```
