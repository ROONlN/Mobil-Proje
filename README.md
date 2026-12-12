# TeknoCast - BSM447 Dönem Ödevi

## Öğrenci ve atama bilgileri

- Öğrenci numarası: **G231210046**
- Konu: **K27 - Podcast ve Sesli Kitap**
- Varyant: **c - Teknoloji podcast'leri**
- API: `https://itunes.apple.com/search?limit=25&term=technology&entity=podcast`
- Ek kural: **2 - A→Z / Z→A sıralama**
- Kalıcı veri yöntemi: **AsyncStorage**

## Uygulamanın amacı

TeknoCast, iTunes Search API'den teknoloji podcast'lerini çalışma anında çeker. Kullanıcı podcast ve yayıncı adına göre arama yapabilir, tür çipleriyle listeyi süzebilir, listeyi A→Z veya Z→A sıralayabilir, ayrıntıları inceleyebilir ve seçtiklerini kalıcı olarak kaydedebilir.

## Özellikler

- React Native + Expo + TypeScript
- `fetch` ve `useEffect` ile canlı API verisi
- `FlatList` ve `collectionId` anahtarı
- Büyük/küçük harfe duyarsız arama
- Tür (`primaryGenreName`) çipleriyle süzme
- A→Z / Z→A sıralama düğmesi
- Arama ve sıralama tercihini AsyncStorage ile hatırlama
- Bottom Tab + Native Stack navigasyonu
- Navigasyon parametresiyle ayrıntı ekranı
- AsyncStorage ile kalıcı kayıtlar
- Büyük podcast kapağı (`600x600bb`)
- Bölüm sayısı, tür ve son bölüm tarihi
- Son bölüm tarihini "x gün önce" gösterme
- Apple Podcasts bağlantısını açma
- Aşağı çekerek listeyi yenileme
- Podcast paylaşma
- Kaydedilenler sekmesinde kayıt sayısı rozeti
- Kaydı çıkarma ve tümünü silme öncesinde onay
- Kaydedilme tarihini gösterme

## Kurulum

```bash
npm install
npx expo start
```

Kontrolden önce:

```bash
npx expo-doctor
npx tsc --noEmit
```

## APK oluşturma

```bash
npx eas-cli build -p android --profile preview
```

## Ekran görüntüleri

- Liste ekranı: Eklenecek
- Detay ekranı: Eklenecek
- Kaydedilenler ekranı: Eklenecek

## Bağlantılar

- [Android APK'yı indir](https://expo.dev/artifacts/eas/ejYLUKJGbb4ITfeGhHs4fYE2ZjkZxTIodOZ0HMp7ry8.apk)
- [EAS Build ayrıntıları](https://expo.dev/accounts/hsynydn/projects/teknocast-g231210046/builds/a8be99f0-6327-4e52-a85a-c6e938a646c7)
- En fazla 1 dakikalık ekran kaydı: Eklenecek
