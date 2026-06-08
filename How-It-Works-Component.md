# How It Works Component

## Yapılan Geliştirmeler

* How It Works alanı Figma tasarımına uygun şekilde oluşturuldu.
* Section üstüne `border-t border-black` eklenerek tasarımdaki bölüm ayrımı sağlandı.
* Desktop görünümde section yüksekliği `lg:h-[670px]` olarak korundu.
* Mobil görünümde sabit yükseklik kullanılmadı; bunun yerine `py-20` ile içerik kadar alan açıldı.
* Desktop üst boşluğu `lg:pt-[103px]` ile ayarlandı.
* İçerik genişliği `max-w-[457px]` ile sınırlandırıldı.
* Mobilde taşma olmaması için sabit genişlik yerine `w-full max-w-[457px]` kullanıldı.
* Desktop görünümde içerik `lg:ml-[140px]` ile Figma’daki sol boşluğa uygun konumlandırıldı.
* Mobil görünümde kenar boşluğu için `px-7`, desktop görünümde ise `lg:px-0` kullanıldı.
* Başlık responsive typography ile düzenlendi.
* Üç adımlı açıklama yapısı ikon ve metin bloklarıyla oluşturuldu.
* Search, Heart ve Profile ikonları asset olarak import edilip component içinde kullanıldı.
* İkon kutularında `shrink-0` kullanılarak ikonların küçük ekranlarda daralması engellendi.

## Teknik Açıklama

How It Works componenti, dış kapsayıcı olarak `section` elementiyle oluşturuldu. Section üzerinde `w-full`, `border-t`, `bg-white`, `py-20` ve desktop için `lg:h-[670px]`, `lg:pt-[103px]` class’ları kullanıldı.

```jsx
<section className="w-full border-t border-black bg-white py-20 lg:h-[670px] lg:py-0 lg:pt-[103px]">
```

Mobil görünümde sabit yükseklik verilmedi. Bunun yerine `py-20` kullanılarak içerik kadar dikey alan oluşturuldu. Desktop görünümde ise Figma tasarımındaki section yüksekliğini korumak için `lg:h-[670px]` kullanıldı.

Container yapısında `max-w-[1440px]` ve `mx-auto` kullanılarak içerik geniş ekranlarda merkezi bir alanda tutuldu. Mobilde kenarlara yapışmayı engellemek için `px-7`, desktop görünümde ise tasarım hizasını korumak için `lg:px-0` kullanıldı.

```jsx
<div className="mx-auto max-w-[1440px] px-7 lg:px-0">
```

İçerik bloğunda `w-full max-w-[457px]` kullanıldı. Bu yapı sayesinde component mobilde ekran genişliğine uyum sağlarken, desktop görünümde Figma’daki metin genişliği korunmuş oldu.

```jsx
<div className="w-full max-w-[457px] lg:ml-[140px]">
```

Desktop görünümde içerik soldan `lg:ml-[140px]` ile konumlandırıldı. Bu değer yalnızca büyük ekranlarda çalıştığı için mobilde yatay kayma veya taşma problemi oluşmadı.

Başlık mobil ve desktop için ayrı ölçülerle düzenlendi.

```jsx
<h2 className="text-[32px] font-semibold leading-[42px] text-[#262626] lg:text-[40px] lg:leading-[52px]">
```

Mobilde `text-[32px]` ve `leading-[42px]`, desktop görünümde ise `lg:text-[40px]` ve `lg:leading-[52px]` kullanılarak başlığın farklı ekran boyutlarında okunabilirliği korundu.

Adım listesi `flex flex-col gap-8` yapısıyla dikey olarak sıralandı. Her adımda ikon alanı ve açıklama metni aynı satırda hizalandı.

```jsx
<div className="mt-12 flex flex-col gap-8">
```

İkon kutuları sabit `64px` ölçüsünde, yuvarlak ve açık renkli arka plana sahip olacak şekilde hazırlandı.

```jsx
<div className="flex h-[64px] w-[64px] shrink-0 items-center justify-center rounded-full bg-[#FF834F]/30">
```

`shrink-0` kullanılarak ikon alanının küçük ekranlarda daralması engellendi. Böylece ikon ve metin hizası responsive görünümde daha stabil hale getirildi.

Search, Heart ve Profile ikonları component başında asset olarak import edildi.

```jsx
import Search from "../assets/circle-search.svg"
import Heart from "../assets/circle-heart.svg"
import Profile from "../assets/circle-profile.svg"
```

Açıklama metinlerinde `ml-6`, `text-[16px]`, `leading-[24px]` ve `text-[#737373]` kullanılarak ikon ile metin arasında düzenli boşluk ve okunabilir bir metin yapısı oluşturuldu.
