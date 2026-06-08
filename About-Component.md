# About Component

## Yapılan Geliştirmeler

* About alanı Figma tasarımına uygun şekilde oluşturuldu.
* Section yapısı beyaz arka plan üzerinde konumlandırıldı.
* Desktop görünümde bölüm yüksekliği `lg:h-[544px]` olarak ayarlandı.
* Sol tarafta dekoratif circle görseli kullanıldı.
* Circle görseli yalnızca desktop görünümde gösterildi.
* İçerik alanı `max-w-[1200px]` ile sınırlandırılarak sayfa ortasına hizalandı.
* Başlık, açıklama metni ve `Read More` butonu tek bir içerik bloğu içinde toplandı.
* İçerik bloğu desktop görünümde sağ tarafa hizalandı.
* Mobil görünümde içerik daha kompakt ve okunabilir olacak şekilde düzenlendi.
* Section içinde taşma problemlerini önlemek için `overflow-hidden` kullanıldı.

## Teknik Açıklama

About componenti, dış kapsayıcı olarak `section` elementiyle oluşturuldu. Section üzerinde `relative`, `overflow-hidden` ve `bg-white` class’ları kullanılarak hem dekoratif görselin konumlandırılması hem de taşma kontrolü sağlandı.

```jsx
<section className="relative w-full overflow-hidden bg-white py-24 lg:h-[544px] lg:py-0">
```

Dekoratif circle görseli asset olarak import edildi ve absolute position ile section içine yerleştirildi.

```jsx
import circle from '../assets/circle.svg'
```

```jsx
<img
    src={circle}
    alt=""
    className="hidden lg:block absolute left-[-120px] top-[80px]"
/>
```

Circle görselinde `hidden lg:block` kullanıldı. Böylece görsel mobil ve tablet ekranlarda gizlenirken, yalnızca desktop görünümde aktif hale getirildi. Bu tercih, küçük ekranlarda gereksiz görsel yoğunluğu ve taşma problemini engeller.

Ana içerik alanında `max-w-[1200px]` ve `mx-auto` kullanılarak container yapısı sayfa ortasına hizalandı. Desktop görünümde `lg:justify-end` ile içerik sağ tarafa konumlandırıldı.

```jsx
<div className="relative z-10 mx-auto flex max-w-[1200px] justify-center px-7 lg:h-full lg:items-center lg:justify-end lg:px-0">
```

İçerik bloğu `max-w-[527px]` ile sınırlandırıldı. Bu değer, metin alanının fazla genişlemesini engelleyerek Figma tasarımındaki okunabilir metin yapısına daha yakın bir görünüm sağlar.

```jsx
<div className="flex w-full max-w-[527px] flex-col">
```

Başlıkta responsive typography kullanıldı. Mobilde daha küçük bir başlık boyutu tercih edilirken, desktop görünümde Figma tasarımına uygun olarak `lg:text-[40px]` ve `lg:leading-[52px]` değerleri kullanıldı.

```jsx
<h2 className="text-[32px] font-bold leading-[42px] text-[#262626] lg:text-[40px] lg:leading-[52px]">
```

Açıklama metninde `leading-[32px]` kullanılarak satır aralığı artırıldı ve okunabilirlik güçlendirildi.

```jsx
<p className="mt-6 text-[16px] leading-[32px] text-[#737373]">
```

`Read More` butonu mobil ve desktop görünüm için farklı ölçülerle ayarlandı. Mobilde daha geniş ve yüksek bir buton kullanılırken, desktop görünümde Figma tasarımına daha yakın olacak şekilde `lg:h-[48px]` ve `lg:w-[127px]` değerleri verildi.

```jsx
<button className="mt-8 h-[56px] w-[176px] rounded-[8px] bg-[#FF725E] text-[16px] font-medium text-white lg:h-[48px] lg:w-[127px] lg:text-[14px]">
    Read More
</button>
```

Bu yapı sayesinde About alanı hem desktop tasarıma uygun şekilde sağ hizalı bir içerik düzeniyle oluşturuldu hem de mobil ekranlarda sade ve okunabilir bir yapıya sahip oldu.
