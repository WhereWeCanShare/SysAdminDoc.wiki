# การติดตั้ง miniDLNA บน Raspberry Pi

ใน Smart TV หลายรุ่นจะมี [DLNA](https://www.dlna.org/) Player มาด้วย หากมี [Raspberri Pi](https://www.raspberrypi.org/) หรือ Linux Server อยู่ สามารถที่จะติดตั้ง DLNA Server ขึ้นมาทำหน้าที่เป็น Media server ส่งวีดีโอ เพลง หรือรูปภาพ ออกสมาร์ททีวีได้

### คำสั่งในการติดตั้ง

```bash
# apt update
# apt install minidlna
```

### configuration
การตั้งค่าใน `/etc/minidlna.conf` จะมีด้วยกัน 2 จุดหลัก คือ

```config
media_dir=/var/lib/minidlna
friendly_name=miniDLNA on RPi
```

`media_dir` เป็นการกำหนดว่า media files บน server อยู่ใน directory ใด เช่น หากมีไฟล์วีดีโออยู่ใน /media/video ก็จะเป็น `media_dir=V,/media/video`

`friendly_name` ไว้สำหรับกำหนดชื่อที่แสดงบนอุปกรณ์พวกสมาร์ททีวี หรือโปรแกรมอย่าง VLC Player

### คลิป YouTube
Playlist: https://www.youtube.com/playlist?list=PLDtJBV7xJw0A7NjBxrHLr0cec1wwIgaK7

#### miniDLNA
https://youtu.be/lDPR1YFiIXI

#### VLC for Android
https://youtu.be/7sSFw--Gm-A 
