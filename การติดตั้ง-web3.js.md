ขั้นตอนการ ติดตั้ง web3 เพื่อเริ่มต้นพัฒนา DApp มีขั้นตอนดังนี้

1. ติดตั้ง npm ให้เรียบร้อย (เว็บไซต์ [npm](https://www.npmjs.com/))
2. ติดตั้ง ethereum testnetrpc เพื่อทดสอบการรัน private blockchain บน localhost
โดยใช้คำสั่ง 
      npm install -g ethereumjs-testrpc
3. ไปยัง directory ของ project ผ่าน terminal
4. ใช้คำสั่งเพื่อเริ่มต้น และ setup environment ภายใน project directory
โดยคำสัั่ง
     npm install ethereum/web3.js --save

หลังจาก setup environment แล้ว สามารถ deploy smart contract ลง private blockchain เพื่อรันทดสอบได้ โดยเชื่อมต่อ web3 เข้ากับ testrpc ได้เลย
