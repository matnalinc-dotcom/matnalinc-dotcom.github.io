# Integrity Checking in Linux

> **:** [Masnalin Chotwattanasakul](https://github.com/matnalinc-dotco))  
> **Student ID:** 6730200685

## ขั้นตอนการทดลอง

1. **Created ไฟล์มาก่อน**
   ```bash
   echo COMSCI >Masnalin.txt
   ```
2. **Show content ของไฟล์**
   ```bash
   cat Masnalin.txt
   # Output: COMSCI
   ```
3. **Checking Hash (ก่อนแก้ไข)**
   ```bash
   sha256sum masnalin.txt
   # Output: 0543b08c2152dda0eda3ecf2cdfdd1522931aad9cf84b6c6526b1056f0053eff  Masnalin.txt
   ```
4. **Edited file**
   ```bash
   echo Manu number one > Masnalin.txt
   ```
5. **Show content after edited**
   ```bash
   cat Masnalin.txt
   # Output: Manu number one
   ```
6. **Show Hash after edited**
   ```bash
   sha256sum Masnalin.txt
   # Output: cbee03ad15ef295b80d60952ac8d808a8fc08fe1bef7fcf098f304258e592c60  Masnalin.txt
   ```

## ภาพหลักฐานการทดลอง (Screenshot)

![Integrity Checking in Linux](img/image.png)
