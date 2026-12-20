# Takto ders sunumu şablonu

[Takto](https://takto.gatev.org) derslerinin sunum düzeni, tek bir HTML dosyasında. Dosyayı indirin, içindeki ders metnini kendi dersinizle değiştirin, tarayıcıda açıp sınıfta yansıtın. Kurulum ve hesap gerekmez.

![Şablondaki on iki slayt](slaytlar.png)

## Başlarken

1. [`takto-ders-sablonu.html`](takto-ders-sablonu.html) dosyasını indirin.
2. Çift tıklayın. Sunum tarayıcıda açılır.
3. Dosyanın bir kopyasını alın, adını dersinize göre değiştirin.
4. Kopyayı bir metin düzenleyiciyle ya da yapay zekâyla açın, `DERS` bölümünü değiştirin.

Dersin bütün içeriği dosyanın başındaki `DERS` bölümündedir. Ondan sonraki kısım (`ŞABLON MOTORU`) yerleşimi, yazı boylarını ve renkleri taşır; ona dokunmanız gerekmez.

## Yapay zekâyla düzenleme

Dosyayı kullandığınız yapay zekâya (Claude, ChatGPT, Gemini) yükleyin ve ne istediğinizi yazın. Kurallar dosyanın başında yazılıdır, yapay zekâ onları oradan okur. Örnek istek:

> Bu dosya bir Takto ders sunumu şablonu. Başındaki kuralları oku. Yalnız DERS bölümünü değiştirerek 11. sınıf kimya için "asit-baz titrasyonu" dersi hazırla: 40 dakika, öğrenciler üçer kişilik takımlarda çalışacak. Dosyanın tamamını geri ver.

Sonucu açın, **G** tuşuna basın. Bütün slaytlar yan yana gelir; taşan ya da sözcük sayısı sınırın dışında kalan slaytın altında kırmızı etiket çıkar. Kırmızı etiket kalmayana kadar düzelttirin.

## Tuşlar

| Tuş | Ne yapar |
|---|---|
| → ya da boşluk | Sonraki slayt |
| ← | Önceki slayt |
| N | Öğretmen notunu açar, kapatır |
| G | Bütün slaytları yan yana gösterir |
| F | Tam ekran |

Süre rozetine dokununca geri sayım başlar. Tahmin sorusunda bir seçeneğe dokununca doğru cevap görünür.

## Slayt türleri

| Tür | Ne için |
|---|---|
| `title` | Kapak |
| `ask` | Dersi açan açık soru |
| `quiz` | Üç seçenekli tahmin sorusu |
| `goal` | Bugün ne yapacağız |
| `concept` | Kavram: kısa anlatım, en çok iki tanım, yanında tek resim |
| `build` | Taktoları ve düzeneği hazırlama adımları |
| `code` | Python kodu ve açıklaması |
| `task` | Etkinlik ya da deney: görev cümlesi, süre, yapılacaklar |
| `table` | Deftere çizilecek veri tablosu |
| `embed` | Kendi hazırladığınız etkileşimli HTML sayfası |
| `end` | Kapanış ve çıkış sorusu |

Her türün alanları ve resim seçenekleri (takto çizimleri, erlen, grafik, 8×8 ekran şekli, kod kutusu, kendi çiziminiz) dosyanın başında açıklanır.

## Yazım kuralları

- Bir slayt tek bir iş anlatır. İki iş varsa iki slayt olur.
- Perdede yalnız öğrencinin okuyacağı yazı durur. Öğretmene söylenecekler `notes` alanına yazılır.
- Önce öğrencinin fikri alınır: ders açık bir soruyla ve tahminle başlar, tanım sonra gelir.
- Kavram slaytında en çok iki tanım, etkinlik slaytında en çok beş madde olur.
- Emoji, fotoğraf ve hazır simge kullanılmaz.

## İnternet

Yazı tipleri ve alt köşedeki Takto logosu internetten yüklenir. İnternet yoksa sunum yine çalışır, yalnız yazı tipi bilgisayarınızdaki bir yazı tipine döner.

## Dersinizi paylaşın

Hazırladığınız dersi takto@gatev.org adresine gönderebilirsiniz. Uygun dersleri [takto.gatev.org](https://takto.gatev.org) sitesindeki Dersler bölümüne ekliyoruz.

## Lisans

Şablon [MIT lisansı](LICENSE) ile yayımlanır: kopyalayabilir, değiştirebilir, paylaşabilirsiniz. Takto adı ve logosu Gülnar Atlas Eğitim Vakfı'na aittir.

Takto, Gülnar Atlas Eğitim Vakfı'nın okullar için geliştirdiği programlanabilir küp setidir.
