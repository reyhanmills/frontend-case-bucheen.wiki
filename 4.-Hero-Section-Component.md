
## Yapılan Geliştirmeler

* Hero alanı Figma tasarımına uygun şekilde oluşturuldu.
* Desktop görünümde iki kolonlu bir yapı kuruldu.
* Sol tarafta başlık, açıklama metni, seçim alanı ve `Find Now` butonu konumlandırıldı.
* Sağ tarafta mobil uygulama mockup görseli kullanıldı.
* Mobil görünümde içerikler dikey düzene geçirildi.
* `order` class’ları ile mobilde görselin üstte, desktop görünümde ise sağ tarafta yer alması sağlandı.
* `Find Now` butonu desktop’ta seçim alanı içinde, mobilde ise ayrı bir buton olarak gösterildi.
* Hero görseli ve dropdown ikonları asset olarak import edilerek component içinde kullanıldı.

## Teknik Açıklama

Hero Section dış kapsayıcıda `bg-[#FFB9AF]/10` arka plan rengi ve `overflow-hidden` class’ı ile oluşturuldu. Bu yapı, hero alanının tasarımdaki açık arka plan görünümünü korurken görsel taşmalarının sayfa düzenini bozmasını engeller.

Ana içerik alanında `max-w-[1200px]` ve `mx-auto` kullanılarak container yapısı sayfa ortasına hizalandı. Mobil görünümde `flex-col`, desktop görünümde ise `lg:flex-row` kullanılarak responsive layout yönetildi.

```jsx
<div className="mx-auto flex max-w-[1200px] flex-col items-center px-7 py-12 lg:min-h-[730px] lg:flex-row lg:justify-between lg:px-0 lg:py-0">
```

Sol içerik alanında `order-2 lg:order-1`, görsel alanında ise `order-1 lg:order-2` kullanıldı. Böylece mobilde görsel önce gösterilirken, desktop görünümde içerik solda ve görsel sağda konumlandırıldı.

Başlıkta farklı ekran boyutları için responsive typography kullanıldı.

```jsx
<h1 className="text-[42px] font-semibold leading-[1.15] text-[#262626] sm:text-[48px] lg:text-[56px] lg:leading-[1]">
```

Seçim alanı beyaz arka planlı, yuvarlatılmış bir kutu olarak hazırlandı. `Male` ve `Female` seçenekleri dropdown ikonlarıyla birlikte yerleştirildi. Desktop görünümde `Find Now` butonu bu alanın içinde gösterildi.

Mobil görünümde aynı buton seçim kutusundan ayrılarak bağımsız şekilde konumlandırıldı. Bu sayede küçük ekranlarda seçim alanının sıkışması engellendi.

```jsx
<button className="mx-auto h-[58px] w-[132px] cursor-pointer rounded-[10px] bg-[#FF725E] text-[18px] font-medium text-white lg:hidden">
    Find Now
</button>
```

Hero görseli `heroMockup`, dropdown ikonları ise `arrowDown` asset’i olarak component içine import edildi.

```jsx
import heroMockup from '../assets/hero-mockup.png'
import arrowDown from '../assets/arrow-down.png'
```

Görsel mobilde `w-[390px]`, desktop görünümde ise `lg:w-[620px]` olarak ayarlandı. Desktop’ta `lg:translate-x-16` kullanılarak mockup görseli Figma’daki yerleşime daha yakın konumlandırıldı.
