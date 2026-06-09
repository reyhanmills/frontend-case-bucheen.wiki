# Navbar Component

## Yapılan Geliştirmeler

* Navbar yapısı Figma tasarımına uygun şekilde üç ana bölüme ayrıldı:

  * Logo alanı
  * Navigation linkleri
  * Sign In / Sign Up kullanıcı aksiyon butonları
* İçerik genişliği `max-w-[1200px]` ile sınırlandırıldı.
* Navbar içeriği `mx-auto` ile sayfa ortasına hizalandı.
* Desktop görünümde yatay hizalama için `flex`, `items-center` ve `justify-between` class’ları kullanıldı.
* Menü linkleri arasındaki boşluk `gap-10` ile düzenlendi.
* Desktop navbar yüksekliği tasarıma yakın olması için `lg:h-32` olarak ayarlandı.
* Sign In ve Sign Up butonları tasarımdaki görsel hiyerarşiye uygun şekilde stillendirildi.
* Responsive yapı Tailwind breakpointleriyle yönetildi.
* Desktop görünümde navigation linkleri ve kullanıcı butonları görünür hale getirildi.
* Mobil/tablet görünümde desktop menü gizlenerek hamburger menü aktif edildi.
* Mobil menünün açılıp kapanması React `useState` ile yönetildi.

## Teknik Açıklama

Navbar componenti desktop görünümde üç ana layout bölümünden oluşacak şekilde yapılandırıldı. Sol tarafta logo, orta bölümde navigation linkleri, sağ tarafta ise Sign In ve Sign Up butonları konumlandırıldı.

Container yapısında `max-w-[1200px]` ve `mx-auto` kullanıldı. Bu sayede navbar içeriğinin geniş ekranlarda fazla yayılması engellendi ve Figma tasarımındaki merkezi container yapısına daha yakın bir görünüm elde edildi.

```jsx
<div className="mx-auto flex max-w-[1200px] items-center justify-between">
```

Yatay hizalama için Tailwind CSS’in flexbox class’ları kullanıldı. `flex`, `items-center` ve `justify-between` class’ları ile navbar elemanları aynı hizada tutuldu ve bölümler arasında dengeli bir dağılım sağlandı.

Navigation linkleri arasında düzenli boşluk oluşturmak için `gap-10` kullanıldı.

```jsx
<nav className="hidden items-center gap-10 lg:flex">
```

Desktop görünümde navbar yüksekliği `lg:h-32` olarak belirlendi. Bu değer 128px’e karşılık gelir ve Figma tasarımındaki geniş navbar görünümüne uyum sağlar. Mobil tarafta ise daha kompakt bir yükseklik tercih edildi.

Sign In butonu ikincil aksiyon olarak outline yapıda bırakıldı. Sign Up butonu ise daha güçlü bir kullanıcı aksiyonu olduğu için dolu arka plan rengiyle vurgulandı.

```jsx
<button className="h-12 rounded-2xl">
    Sign In
</button>

<button className="h-12 rounded-2xl bg-[#FF725E] text-white">
    Sign Up
</button>
```

Responsive görünümde desktop elemanları `hidden lg:flex` ile kontrol edildi. Hamburger menü ise `lg:hidden` class’ı ile yalnızca mobil ve tablet ekranlarda görünür hale getirildi.

```jsx
<div className="hidden lg:flex">
    ...
</div>

<button className="lg:hidden">
    ...
</button>
```


### Mobil Menü State Yönetimi

Mobil menünün açık veya kapalı olma durumu React `useState` hook’u ile yönetildi. Navbar componenti ilk render edildiğinde menü kapalı olarak başlatıldı.

```jsx
const [isMenuOpen, setIsMenuOpen] = useState(false)
```

Burada `isMenuOpen`, mobil menünün görünür olup olmadığını kontrol eden state değeridir. `setIsMenuOpen` ise bu değeri güncellemek için kullanılan fonksiyondur.

Hamburger menü butonuna tıklandığında mevcut state değeri tersine çevrilir. Böylece kullanıcı butona her bastığında menü açılır veya kapanır.

```jsx
<button onClick={() => setIsMenuOpen(!isMenuOpen)}>
    ...
</button>
```

Mobil menü, `isMenuOpen` değerine göre koşullu olarak ekranda gösterilir.

```jsx
{isMenuOpen && (
    <div className="lg:hidden">
        ...
    </div>
)}
```

Bu yapı sayesinde mobil menü için ekstra karmaşık bir yapı kurulmadan, component içinde sade ve okunabilir bir etkileşim yönetimi sağlandı. `useState` kullanımı, Navbar componentinin responsive davranışını yalnızca görsel olarak değil, kullanıcı etkileşimi açısından da yönetilebilir hale getirdi.


