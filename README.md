# programlama-tasarim-9tba
# Proje Yazarı: Muhammed Zekai Derelli

# Sözde Kod: 
 1. Basla
 2. Sistem şifresini ("sistem_siresi=1234") belirle.
 3. Kullanıcıdan şifre bilgisini al (sifre)
 4. Eger sifre==sistem_sifresi ise ekrana `Giris Basarili` yazdir
 5. Ekrana "Hatali sifre girdiniz, tekrar deneyiniz." yazdir ve 3. adima git
 Bitir

1	BAŞLA.
2	Ortam sıcaklık değerini al (sicaklik).
3	EĞER sicaklik < 20 İSE: Ekrana "Isıtıcıyı çalıştır." uyarısı yazdır.
4	DEĞİLSE: Ekrana "Sıcaklık 20 °C'nin altında değildir." uyarısı yazdır.
5	
DUR.

1	BAŞLA.
2	Birinci sayıyı al (sayi1).
3	İkinci sayıyı al (sayi2).
4	toplam = sayi1 + sayi2
5	ortalama = toplam / 2
6	ortalama değerini ekrana yazdır.
7	DUR.

1 BAŞLA.
2 Kullanıcıdan "isim" verisini al.
3 mesaj = "Hoş Geldiniz Sayın " + isim
4 Ekrana "mesaj" değişkenini yazdır.
5 DUR.

# Python

#81. Sayfa

turk_lirasi=float(input("Hoşgeldiniz! Lütfen Mevcut Paranızı Giriniz ... "))
doviz_miktari=float(input("Mevcut Dövizide Giriniz ... "))
doviz_karsiligi= turk_lirasi/doviz_miktari
print(f"Paranızın güncel döviz karşılığı: {doviz_karsiligi}")

#110. Sayfa

rol=input("Lutfen rolunuzu giriniz Yönetici / Personel")
if rol.lower()=="yönetici" :
    print("Hoşgeldiniz Sayın Yönetici..")
elif rol.lower()=="personel":
    guvenlik_derecesi=int(input("Güvenlik Derecenizi Giriniz."))
    if guvenlik_derecesi>= 3:
        print("Erişim izni verildi.")
    else:
        print("Erişim İzni Verilmedi")
else:
    print("Hatalı rol tanımlaması! Güvenlik protokolü başlatıldı!")

#111. Sayfa
girdi = "EvEt"

if girdi == "evet":
print("İşlem onaylandı.") # Bu blok çalışmaz
# Yöntem B
temiz_girdi = girdi.lower()
if temiz_girdi == "evet":
print("İşlem başarıyla onaylandı.") # Bu blok kararlı bir şekilde çalışır.
