# Navbar Component

## Amaç

Bu bölümde projenin üst navigasyon alanı olan Navbar componentinin yapısı açıklanmaktadır. Navbar, Figma tasarımındaki desktop ve responsive görünümler referans alınarak geliştirilmiştir.

Temel amaç; logo, navigation linkleri, kullanıcı aksiyon butonları ve mobil menü yapısını düzenli, okunabilir ve responsive bir component içerisinde yönetmektir.

## Kullanılan Teknolojiler

| Teknoloji    | Kullanım Amacı                                                                          |
| ------------ | --------------------------------------------------------------------------------------- |
| React        | Navbar component yapısını oluşturmak ve mobil menü state yönetimini sağlamak            |
| Tailwind CSS | Layout, spacing, typography, renk ve responsive görünüm düzenlemelerini yapmak          |
| Figma        | Navbar hizalaması, ölçüleri, renkleri ve desktop/mobile tasarım referansını takip etmek |
| Vite         | React geliştirme ortamını yönetmek                                                      |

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
* Responsive yapı için Tailwind breakpoint sistemi kullanıldı.
* Desktop görünümde navigation linkleri ve butonlar gösterildi.
* Mobil/tablet görünümde desktop menü gizlenerek hamburger menü aktif hale getirildi.
* Mobil menünün açılıp kapanması React `useState` ile yönetildi.

## Teknik Açıklama

Navbar componenti, desktop görünümde üç ana layout bölümünden oluşacak şekilde yapılandırıldı. Sol tarafta logo, orta bölümde navigation linkleri, sağ tarafta ise kullanıcı aksiyon butonları konumlandırıldı.

Container yapısında `max-w-[1200px]` ve `mx-auto` kullanılarak navbar içeriğinin geniş ekranlarda fazla yayılması engellendi. Bu yaklaşım, Figma tasarımındaki merkezi container yapısına daha yakın ve kontrollü bir görünüm sağladı.

Yatay hizalama için Tailwind CSS’in flexbox class’ları kullanıldı. `flex`, `items-center` ve `justify-between` class’ları ile navbar elemanları aynı hizada tutuldu ve bölümler arasında dengeli bir dağılım oluşturuldu.

Desktop görünümde navbar yüksekliği `lg:h-32` olarak belirlendi. Bu değer 128px’e karşılık gelir ve Figma tasarımındaki geniş desktop navbar görünümüne uyum sağlar. Mobil tarafta ise aynı yükseklik kullanılmayarak daha kompakt bir yapı tercih edildi.

Buton tasarımında `rounded-2xl`, `h-12` ve `bg-[#FF725E]` gibi Tailwind class’ları kullanıldı. Sign In butonu ikincil aksiyon olarak outline yapıda bırakılırken, Sign Up butonu primary aksiyon olduğu için dolu arka plan rengiyle vurgulandı.

Responsive davranış Tailwind breakpointleri üzerinden yönetildi. Desktop elemanlarında `hidden lg:flex`, hamburger menü butonunda ise `lg:hidden` yapısı kullanıldı. Böylece büyük ekranlarda tam navbar görünümü, küçük ekranlarda ise mobil menü yapısı aktif hale getirildi.

Mobil menünün açık veya kapalı olma durumu React `useState` hook’u ile kontrol edildi. Başlangıçta menü kapalı durumdadır. Kullanıcı hamburger butonuna tıkladığında state güncellenir ve mobil menü görünür hale gelir.

## Neden Bu Yaklaşım Kullanıldı?

Navbar, sayfanın ana navigasyon alanı olduğu için hem görsel olarak tasarıma sadık hem de teknik olarak sürdürülebilir bir yapıda geliştirilmelidir. Bu nedenle component, logo, linkler ve kullanıcı aksiyonları gibi anlamlı bölümlere ayrılarak oluşturuldu.

`max-w-[1200px]` ve `mx-auto` kullanımı, layout’un geniş ekranlarda kontrolsüz şekilde yayılmasını engeller. Bu yaklaşım, landing page tasarımlarında daha profesyonel ve dengeli bir container düzeni sağlar.

Tailwind CSS breakpointleri sayesinde desktop ve mobil görünüm için ayrı CSS dosyaları yazmadan responsive davranış doğrudan component üzerinde yönetildi. Bu da kodun daha okunabilir ve geliştirme sürecinin daha hızlı olmasına katkı sağladı.

Mobil menü için React `useState` kullanılması, component içinde basit ve anlaşılır bir etkileşim yönetimi sağladı. Bu yapı, ekstra karmaşıklık oluşturmadan responsive navbar davranışını kontrol etmeyi mümkün hale getirdi.

## Sonuç

Bu geliştirme ile Navbar componenti hem desktop tasarıma uygun hem de mobil/tablet ekranlarda kullanılabilir hale getirildi. Figma tasarımındaki hizalama, spacing, renk ve aksiyon hiyerarşisi korunarak responsive bir navigasyon yapısı oluşturuldu.

Sonuç olarak proje, daha profesyonel bir ilk izlenim sunan, okunabilir ve sürdürülebilir bir Navbar componentine sahip oldu.
