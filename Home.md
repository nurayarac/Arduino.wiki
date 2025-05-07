# Xbox ve ESP32-S3 Kullanarak Bağlantı Kurma

ESP32-S3 geliştirme kartı ile **Xbox Series X kontrolcüsü** arasında **Bluetooth** üzerinden bağlantı kurarak joystick verilerini okuyacağız.

## Bağlantı Kurulumu

ESP32-S3, dahili Bluetooth özelliği sayesinde Xbox kontrolcüsüyle kablosuz olarak iletişim kurabilir. Bunun için öncelikle kontrolcünün **MAC adresi** belirlenerek ESP32-S3 ile eşleştirme işlemi gerçekleştirilir. 

### Kontrolcünün MAC adresini bulmak için:

1. **Aygıt Yöneticisi**'ni açın.  
2. **Bluetooth > Xbox Wireless Controller** yolunu izleyin.  
3. Sağ tıklayıp **Özellikler**'e girin.  
4. **Ayrıntılar** sekmesine geçin.  
5. **Özellik** listesinden **Bluetooth aygıtı adresi**'ni seçin.

## Kodun Başlangıç Aşamaları

Kodun başlangıcında şu işlemler yapılmaktadır:

- `XboxSeriesXControllerESP32_asukiaaa.hpp` kütüphanesi projeye dahil edilir.  
- Xbox kontrolcüsünün **MAC adresi tanımlanır** ve bağlantı için gerekli olan nesne oluşturulur.  
- **Seri haberleşme başlatılır** ve bağlantı süreci takip edilir.

## `setup()` Fonksiyonu

`setup()` fonksiyonunda, seri haberleşme başlatılarak bağlantı kurulmaya çalışılır:

```cpp
void setup() {
  Serial.begin(115200);
  controller.begin();
  controller.setMacAddress(macAddress);  // MAC adresini buraya girin
}

## Joystick Verilerinin Okunması

`loop()` fonksiyonu, sürekli olarak bağlantı durumunu kontrol eder ve joystick verilerini işler:

- `onLoop()` fonksiyonu ile bağlantı durumu sürekli güncellenir.  
- `isConnected()` fonksiyonu, kontrolcünün bağlı olup olmadığını kontrol eder.  
- Joystick verileri okunarak seri port ekranına yazdırılır.  
- Bağlantı yoksa, `"Xbox controller bağlı değil"` mesajı görüntülenir.

Joystick verileri **1000 ms (1 saniye)** aralıklarla okunarak seri port ekranına yazdırılır.

### Bağlantı Kesilirse

Bağlantı kesildiğinde, ESP32 şu mesajı verir:

```text
Xbox controller bağlı değil.
