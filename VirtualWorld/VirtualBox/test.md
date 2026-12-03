### Step 1: Inside Windows VM (PowerShell as Admin)
```powershell
cd C:\
.\sdelete.exe -z C:
```
*(Wait for 100%, then Shut Down the VM completely)*

### Step 2: On Host PC (Normal PowerShell)
```powershell
cd "C:\Program Files\Oracle\VirtualBox"
.\VBoxManage.exe modifymedium disk "D:\Path\To\Your\Windows.vdi" --compact
```
jhggg
*one star each side*
**two stars each side**
# One hash
### three hash
## two hash
