# Naive Bayes Cinsiyet Tahmin Modeli

Bu proje, **boy**, **kilo** ve **ayak numarası** özelliklerini kullanarak bireyin **cinsiyetini tahmin eden** bir **Naive Bayes (Gaussian)** sınıflandırma modelidir.  
Model, örnek bir eğitim veri seti üzerinden ortalama (μ) ve varyans (σ²) değerlerini hesaplayarak her sınıf için olasılık tahmininde bulunur.

---

## Proje Yapısı
├── Naive_Bayes_Cinsiyet_Tahmin_Modeli.ipynb   # Ana Colab dosyası
├── README.md                                  # Proje açıklaması


---

## Kullanım Adımları
1. Google Colab üzerinde `.ipynb` dosyasını açın.  
2. Tüm hücreleri sırayla çalıştırın.  
3. Yeni bir kişinin boy, kilo ve ayak numarasını girin.  
4. Modelin tahmin ettiği cinsiyet ve olasılık oranlarını inceleyin.

---

##  Örnek Çıktı
=== Tahmin Edilecek Yeni Kişinin Bilgilerini Giriniz ===
Boy (cm) değerini giriniz: 168
Kilo (kg) değerini giriniz: 53
Ayak Numarası değerini giriniz: 38

Test Kişisi (X): {'Boy': 168.0, 'Kilo': 53.0, 'Ayak_No': 38.0}

=== ADIM 4: Karar ve Sonuç (Yeni Veri) ===
Skor(Erkek): -33.3335
Skor(Kadın): -7.3477

=== Tahmin Olasılıkları ===
Erkek: 0.00%
Kadın: 100.00%

Tahmin Edilen Cinsiyet: KADIN <<<


---

## Kullanılan Yöntemler
- Gaussian Naive Bayes sınıflandırması  
- Ortalama ve varyans hesaplaması (μ, σ²)  
- Log-likelihood ile olasılık tahmini  
- Python kütüphaneleri: **pandas**, **numpy**, **math**

---

## Not
Bu proje, Makine Öğrenmesi dersi kapsamında ödev olarak hazırlanmıştır.  

