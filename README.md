# VMware-Errons
Some errons u may get
## Copy-Paste
Lỗi không copy-paste dữ liệu từ máy ảo sang máy thật và ngược lại
### Cách fix :
Cài VMware Tools 
```bash
sudo apt update
sudo apt install open-vm-tools open-vm-tools-desktop -y
reboot
```
Bật Guest Isolation
VM → Settings → Options → Guest Isolation
Tick:
✅ Enable copy and paste
✅ Enable drag and drop
