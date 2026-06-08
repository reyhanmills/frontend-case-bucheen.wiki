## Proje Klasör Yapısı

Proje, Vite + React yapısına uygun şekilde düzenlendi. Demo dosyalar temizlendi ve dosyaları daha okunabilir tutmak için görseller, componentler ve temel uygulama dosyaları ayrı alanlarda toplandı.

```bash
project-root/
│
├── public/
│
├── src/
│   ├── assets/
│   │   ├── arrow-down.png
│   │   ├── card1.png
│   │   ├── card2.png
│   │   ├── card3.png
│   │   ├── circle-heart.svg
│   │   ├── circle-profile.svg
│   │   ├── circle-search.svg
│   │   ├── circle.png
│   │   ├── circle.svg
│   │   ├── hero-mockup.png
│   │   ├── hero-mockup.svg
│   │   ├── logo.png
│   │   └── logo.svg
│   │
│   ├── components/
│   │   ├── About.jsx
│   │   ├── HeroSection.jsx
│   │   ├── HowItWorks.jsx
│   │   └── Navbar.jsx
│   │
│   ├── sections/
│   │
│   ├── App.jsx
│   ├── index.css
│   └── main.jsx
│
├── .gitignore
├── eslint.config.js
├── index.html
├── package-lock.json
├── package.json
├── README.md
└── vite.config.js
```

### Klasörlerin Görevleri

`src/assets` klasörü, projede kullanılan görselleri ve ikonları tutmak için kullanıldı. Logo, hero görseli, kart görselleri ve küçük ikonlar bu klasör altında toplandı. Böylece component dosyaları içinde görsel importları daha düzenli hale geldi.

`src/components` klasörü, sayfayı oluşturan temel React componentlerini içeriyor. Navbar, HeroSection, About ve HowItWorks gibi bölümler ayrı componentler olarak yazıldı. Bu yapı sayesinde kod tek bir dosyada büyümedi ve her bölüm kendi içinde daha okunabilir hale geldi.

`src/sections` klasörü, ileride daha büyük sayfa bölümlerini ayrı yönetmek için ayrıldı. Şu an aktif componentler `components` klasörü altında tutuluyor, ancak proje büyürse section bazlı bir ayrım yapmak için bu klasör kullanılabilir.

`App.jsx`, sayfadaki ana componentlerin bir araya getirildiği dosyadır. Navbar, HeroSection, About ve HowItWorks gibi parçalar burada sıralanarak genel sayfa yapısı oluşturulur.

`index.css`, Tailwind CSS’in projeye dahil edildiği ve global stil ayarlarının tutulduğu dosyadır.

`main.jsx`, React uygulamasının başlangıç noktasıdır. App componenti burada DOM’a bağlanır.

`.gitignore`, GitHub’a gönderilmemesi gereken dosyaları belirlemek için kullanılır. Özellikle `node_modules` klasörü repoya dahil edilmez, çünkü bağımlılıklar `package.json` üzerinden tekrar kurulabilir.

`package.json`, projede kullanılan teknolojileri, scriptleri ve bağımlılıkları içerir. Projeyi çalıştırmak için gerekli komutlar da bu dosya üzerinden yönetilir.
