# 🍽️ Flutter Recipe API

> งานที่ 8 - แอปพลิเคชันรายการอาหารผ่าน API

## 📱 เกี่ยวกับโปรเจ็ค

แอปพลิเคชัน Flutter ที่ใช้สำหรับแสดงรายการสูตรอาหารจาก DummyJSON API พร้อมกับ UI ที่สวยงามในโทนสีม่วง รองรับการจัดการข้อมูลแบบ Cache และมี Error Handling ที่ครบถ้วน

## ✨ ฟีเจอร์หลัก

- 🎨 **Beautiful Purple Theme** - ธีมสีม่วงที่สวยงามและทันสมัย
- 📡 **API Integration** - เชื่อมต่อกับ DummyJSON Recipes API
- 💾 **Smart Caching** - ระบบ Cache ข้อมูล 5 นาที เพื่อประสิทธิภาพที่ดี
- 🎭 **Smooth Animations** - Animation ที่ลื่นไหลและสวยงาม
- ⚠️ **Error Handling** - จัดการข้อผิดพลาดอย่างครบถ้วน
- 🌐 **Network Timeout** - ป้องกันการรอนานเกินไป
- 🔄 **Pull to Refresh** - รีเฟรชข้อมูลได้ง่าย
- 📱 **Responsive Design** - รองรับหน้าจอทุกขนาด

## 🛠️ เทคโนโลยีที่ใช้

- **Flutter** - Framework หลักสำหรับพัฒนา
- **Dart** - ภาษาโปรแกรมมิ่ง
- **HTTP Package** - สำหรับเรียก API
- **Material Design 3** - ระบบการออกแบบ UI
- **DummyJSON API** - แหล่งข้อมูลสูตรอาหาร

## 🚀 วิธีการติดตั้งและใช้งาน

### ข้อกำหนดของระบบ
- Flutter SDK (≥ 3.0.0)
- Dart SDK (≥ 2.18.0)
- Android Studio / VS Code
- Git

### การติดตั้ง

1. **Clone Repository**
   ```bash
   git clone https://github.com/katawut2004/Flutter_Api.git
   cd Flutter_Api
   ```

2. **ติดตั้ง Dependencies**
   ```bash
   flutter pub get
   ```

3. **รันแอปพลิเคชัน**
   ```bash
   flutter run
   ```

### การใช้งานบน Platform ต่างๆ

#### 📱 Android
```bash
flutter run -d android
```

#### 🍎 iOS
```bash
flutter run -d ios
```

#### 🌐 Web
```bash
flutter run -d chrome
```

#### 💻 Desktop
```bash
# Windows
flutter run -d windows

# macOS
flutter run -d macos

# Linux
flutter run -d linux
```

## 📂 โครงสร้างโปรเจ็ค

```
lib/
├── main.dart                 # หน้าหลักของแอป
```

## 🎨 Screenshots

### หน้าหลัก (Loading State)
- แสดง Loading Animation พร้อมข้อความ "กำลังโหลดสูตรอาหาร..."
- Background Gradient สีม่วงที่สวยงาม

### หน้าแสดงรายการ
- SliverAppBar พร้อม Gradient Background
- Recipe Cards พร้อม Animation
- แสดงจำนวนสูตรอาหารทั้งหมด

### Error State
- แสดงข้อผิดพลาดอย่างชัดเจน
- ปุ่ม "ลองใหม่" สำหรับรีเฟรช

## 🔧 การกำหนดค่า

### API Endpoint
```dart
static const String apiUrl = 'https://dummyjson.com/recipes';
```

### Cache Settings
```dart
static const Duration _cacheDuration = Duration(minutes: 5);
```

### Timeout Settings
```dart
.timeout(const Duration(seconds: 10));
```

## 📊 API Response Format

```json
{
  "recipes": [
    {
      "id": 1,
      "name": "Classic Margherita Pizza",
      "ingredients": ["..."],
      "instructions": ["..."],
      "image": "https://..."
    }
  ],
  "total": 50,
  "skip": 0,
  "limit": 30
}
```

## 🎯 ฟีเจอร์ที่วางแผนจะเพิ่ม

- [ ] 🔍 ระบบค้นหาสูตรอาหาร
- [ ] ❤️ ระบบ Favorite สูตรอาหาร
- [ ] 📱 หน้ารายละเอียดสูตรอาหาร
- [ ] 🌙 Dark/Light Theme Toggle
- [ ] 📄 Pagination สำหรับข้อมูลจำนวนมาก
- [ ] 🔐 ระบบ Authentication
- [ ] 💾 Local Database สำหรับ Offline Mode

## 🐛 การแก้ไขปัญหาที่พบบ่อย

### ปัญหา Network Connection
```dart
// เช็คการเชื่อมต่ออินเทอร์เน็ต
if (response.statusCode != 200) {
  throw Exception('Server error: ${response.statusCode}');
}
```

### ปัญหา Timeout
```dart
// เพิ่มการจัดการ TimeoutException
on TimeoutException {
  throw Exception('Connection timeout');
}
```

### การล้าง Cache
```dart
// เรียกใช้เมื่อต้องการข้อมูลใหม่
RecipesService.clearCache();
```

## 🤝 การมีส่วนร่วม

เรายินดีรับ Contribution จากทุกคน! 

1. Fork Repository
2. สร้าง Feature Branch (`git checkout -b feature/amazing-feature`)
3. Commit การเปลี่ยนแปลง (`git commit -m 'Add amazing feature'`)
4. Push ไปยัง Branch (`git push origin feature/amazing-feature`)
5. เปิด Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👨‍💻 ผู้พัฒนา

- **Katawut** - [@katawut2004](https://github.com/katawut2004)

## 🙏 กิตติกรรมประกาศ

- [DummyJSON](https://dummyjson.com) - สำหรับ API ข้อมูลสูตรอาหาร
- [Flutter Team](https://flutter.dev) - สำหรับ Framework ที่ยอดเยี่ยม
- [Material Design](https://material.io) - สำหรับ Design System

---

<div align="center">

**⭐ ถ้าชอบโปรเจ็คนี้ กรุณากด Star ให้ด้วยนะครับ! ⭐**

Made with ❤️ in Thailand 🇹🇭

</div>
