# Most Popular Component

## Yapılan Geliştirmeler

* Most Popular section’ı Figma tasarımına uygun şekilde oluşturuldu.
* Kart yapısı tekrar kullanılabilir olması için section içinde ayrı bir `PopularCard` componenti olarak tanımlandı.
* `PopularCard` componenti; `image`, `title`, `description` ve `bgColor` değerlerini prop olarak alacak şekilde hazırlandı.
* Aynı kart tasarımı üç farklı içerikle tekrar kullanılarak kod tekrarı azaltıldı.
* Kart görselleri `card1`, `card2` ve `card3` olarak asset klasöründen import edildi.
* Desktop görünümde kartlar üç kolonlu grid yapısıyla yerleştirildi.
* Mobil görünümde kartlar yatay kaydırılabilir slider yapısına dönüştürüldü.
* Mobil slider yapısında kartların sıkışmasını önlemek için `shrink-0` kullanıldı.
* Kartlar alanında `overflow-x-auto` kullanılarak küçük ekranlarda yatay scroll davranışı sağlandı.
* Desktop görünümde `lg:overflow-visible` ile kartların Figma’daki yukarı taşan konumları korunabildi.
* Figma’daki kademeli kart yerleşimine yaklaşmak için ilk iki karta desktop’ta farklı `top` değerleri verildi.

## Teknik Açıklama

Bu section’da en önemli yapı, kart tasarımının ayrı bir `PopularCard` componenti olarak oluşturulmasıdır. Böylece her kart için aynı HTML ve Tailwind class yapısını tekrar yazmak yerine, değişen içerikler prop olarak component’e gönderildi.

```jsx
function PopularCard({ image, title, description, bgColor }) {
    return (
        <div className={`w-[320px] overflow-hidden rounded-[21px] shadow-xl ${bgColor}`}>
            <img src={image} alt={title} className='h-[247px] w-full object-cover' />

            <div className='h-[273px] px-8 pt-8'>
                <h3 className='text-[32px] font-medium text-[#262626]'>
                    {title}
                </h3>

                <p className='mt-4 text-[16px] text-[#737373]'>
                    {description}
                </p>
            </div>
        </div>
    )
}
```

`PopularCard` componentinin prop tabanlı kurulması, component’in daha okunabilir ve sürdürülebilir olmasını sağladı. Görsel, başlık, açıklama ve arka plan rengi component dışından yönetildiği için aynı kart yapısı farklı içeriklerle tekrar kullanılabilir hale geldi.

> Not: `bgColor` değerinin çalışması için `className` template literal ile yazılmalıdır.

```jsx
<div className={`w-[320px] overflow-hidden rounded-[21px] shadow-xl ${bgColor}`}>
```

Mobil görünümde kartlar alt alta dizilmek yerine yatay scroll yapısına alındı. Bu yapı, ekranda daha kompakt bir görünüm sağlar ve kartların mobilde sıkışmasını engeller.

```jsx
<div className='mx-auto mt-16 flex max-w-[1080px] gap-6 overflow-x-auto px-7 pb-8 lg:mt-70 lg:grid lg:grid-cols-3 lg:justify-items-center lg:gap-[45px] lg:overflow-visible lg:px-0 lg:pb-0'>
```

Burada mobilde `flex` ve `overflow-x-auto` kullanılarak slider benzeri bir akış oluşturuldu. Kartların kendi genişliğini koruması için her kart wrapper’ında `shrink-0` kullanıldı.

```jsx
<div className='shrink-0 relative lg:-top-[192px]'>
```

Desktop görünümde ise aynı yapı `lg:grid lg:grid-cols-3` ile grid layout’a dönüştürüldü. Böylece mobilde yatay kaydırılabilir kart yapısı, desktop’ta ise Figma tasarımına uygun üç kolonlu yerleşim elde edildi.

İlk iki kartta kullanılan `lg:-top-[192px]` ve `lg:-top-[80px]` değerleri, Figma’daki kademeli kart pozisyonunu yakalamak için eklendi.

```jsx
<div className='shrink-0 relative lg:-top-[192px]'>
```

```jsx
<div className='shrink-0 lg:relative lg:-top-[80px]'>
```

Kart görsellerinde `h-[247px]`, `w-full` ve `object-cover` kullanıldı. Bu sayede görseller kartın üst alanını tamamen doldurdu ve farklı görsel oranlarında tasarım bütünlüğü korundu.

Figma referansında ilk kartın arka plan rengi ve gölge etkisi diğer kartlardan farklı görünse de kart component yapısı ortak tutuldu. Görsel farklılıklar `bgColor` prop’u üzerinden yönetilerek component bütünlüğü korunmuş oldu.
