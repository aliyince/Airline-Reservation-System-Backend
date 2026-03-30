Bu proje, üniversite eğitimim kapsamında geliştirilmiş, modern bir havayolu rezervasyon sistemi arka uç (backend) uygulamasıdır. Sistem; kullanıcı kimlik doğrulama, uçuş yönetimi ve biletleme süreçlerini uçtan uca yöneten bir RESTful API mimarisine sahiptir.

Kullanılan Teknolojiler
Dil: Java 17

Framework: Spring Boot 3.1.1

Veritabanı: MySQL (8.0.33)

ORM: Spring Data JPA

Bağımlılık Yönetimi: Maven

 Öne Çıkan Özellikler
Kullanıcı Yönetimi: AuthController ile güvenli kayıt (register) ve giriş (login) süreçleri.

Uçuş Operasyonları: FlightController üzerinden uçuş ekleme, güncelleme ve silme (CRUD) yetenekleri.

Rezervasyon & Check-in: Bilet oluşturma ve uçuş öncesi online check-in yapma özelliği.

Admin Raporlama Paneli: AdminReportController içinde Java Streams kullanarak hazırlanan; toplam satış miktarı ve uçuşların ortalama doluluk oranlarını hesaplayan analiz modülü.

Proje Klasör Yapısı
src/main/java/com/airline/controller: API uç noktalarının (endpoints) yönetimi.

src/main/java/com/airline/model: Veritabanı tablolarını temsil eden Entity sınıfları.

src/main/java/com/airline/repository: Veritabanı sorgularını yürüten Repository arayüzleri.
