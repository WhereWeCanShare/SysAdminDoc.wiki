# ตั้งค่าระบบ Linux

เมื่อติดตั้ง Linux server ใหม่ๆ ควรจะทำการแก้ไข timezone และ locale ให้สอดคล้องกับความเป็นจริง

```bash
### Timezone
$ /bin/echo Asia/Bangkok > /etc/timezone
$ /bin/rm /etc/localtime
$ /bin/ln -s /usr/share/zoneinfo/Asia/Bangkok /etc/localtime

## locale
$ /bin/echo en_US.UTF-8 UTF-8 >> /etc/locale.gen
$ /bin/echo th_TH.UTF-8 UTF-8 >> /etc/locale.gen
$ /usr/sbin/locale-gen
```

และติดตั้ง tools ที่ใช้งานประจำบ่อยๆ
```shell=bash
$ apt install gnupg sudo
$ apt install -y vim wget curl zip
```

![](https://cdn.pixabay.com/photo/2016/10/21/14/56/railway-1758208_960_720.jpg)
> 
> ความคิดเห็นคำแนะนำของท่านต่อบทความนี้ จะถูกนำมาใช้ในการพัฒนาปรับปรุงงานเขียนของผม อย่างไงก็รบกวนแสดงความเห็นคิดด้วยนะครับ
> 
> สนับสนุนการเงินได้ที่
> - บัญชีกสิกรไทย 003–3–29344–5
> - https://paypal.me/chookiatj ← เลือกส่งเงินให้เพื่อนนะครับ