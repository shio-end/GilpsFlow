# GilpsFlow

## GlipsFlow 0.2.0 สำหรับ Android

แอปเล่นวิดีโอจากเครื่อง ใช้ชื่อแพ็กเกจเดิม com.galleryflow.app และ versionCode 11 รูปและคลิปอยู่ในเครื่อง การเชื่อมต่ออินเทอร์เน็ตใช้เพื่อตรวจและดาวน์โหลดรุ่นใหม่จาก GitHub Releases ของ shio-end/GilpsFlow

## การใช้งาน
- แถบล่างสูง 54 dp เลือกดูคลิป คลัง ห้องเสียง หรือโปรไฟล์
- แตะสตูดิโอของฉัน แล้วเลือก ตัวตน เพื่อเปลี่ยนภาพ ชื่อ สี และรูปแบบบัตร เลือก สไตล์ เพื่อปรับธีม ภาษา ฟอนต์ โหมดโฟกัส และการอัปเดต เลือก คลัง เพื่อสลับโปรไฟล์ ดูคลิปที่ชอบ และสำรองข้อมูล
- แอปตรวจรุ่นล่าสุดเมื่อเปิดหรือกลับเข้าแอปหลังตรวจสำเร็จครั้งก่อน 24 ชั่วโมง ดาวน์โหลด APK อัตโนมัติเมื่อพบรุ่นใหม่ ตรวจ SHA-256 แพ็กเกจ เลขรุ่น และลายเซ็น จากนั้น Android จะขอยืนยันการติดตั้ง
- หากเปลี่ยนจากรุ่น debug ที่ลายเซ็นต่างกัน ให้สำรองข้อมูลในหน้า คลัง และตรวจไฟล์สำรองก่อนย้ายรุ่น Android จะปฏิเสธการติดตั้งทับถ้าลายเซ็นต่างกัน

## สำหรับผู้ดูแล
การ push ไปยัง main สร้าง GlipsFlow.apk ใน Actions หากยังไม่ได้ตั้งค่าการเผยแพร่ ระบบจะสร้างรุ่น debug เท่านั้น สำหรับช่องทางอัปเดตให้ใช้กุญแจเดียวกันทุกครั้งและเก็บสำเนาไว้ในที่ปลอดภัย

1. ใช้ไฟล์ PKCS12 ที่มีกุญแจเดียว หรือสร้างครั้งเดียวด้วยคำสั่งด้านล่างและตั้งรหัสผ่านเมื่อโปรแกรมถาม

```bash
keytool -genkeypair -keystore glipsflow.p12 -storetype PKCS12 -alias glipsflow -keyalg RSA -keysize 3072 -validity 10000
base64 < glipsflow.p12 | tr -d '\n' | gh secret set GLIPSFLOW_KEYSTORE_BASE64 -R shio-end/GilpsFlow
gh secret set GLIPSFLOW_KEYSTORE_PASSWORD -R shio-end/GilpsFlow
```

2. ตั้งรหัสผ่านของไฟล์เป็น GLIPSFLOW_KEYSTORE_PASSWORD เมื่อ gh ถาม ห้ามเก็บไฟล์กุญแจหรือรหัสผ่านใน Git
3. เปิด Actions → Build GlipsFlow APK → Run workflow บน main แล้วเลือก publish เมื่อต้องการเผยแพร่สาธารณะ หรือกำหนดค่า repository variable GLIPSFLOW_PUBLISH เป็น true เพื่อเผยแพร่เมื่อ push และเพิ่ม versionCode
4. ติดตั้งรุ่นที่ลงนามจาก Releases เป็นรุ่นตั้งต้น จากนั้นเพิ่ม versionCode ทุกครั้งที่ออกรุ่นใหม่ ขั้นตอนเผยแพร่จะสร้างแท็ก build-<versionCode> พร้อม GlipsFlow.apk และ update.json
