# Proje Kurulumu ve Kullanılan Teknolojiler
### Amaç

Bu bölümde projenin hangi teknolojilerle kurulduğu ve bu teknolojilerin neden tercih edildiği açıklanmaktadır. Proje geliştirilirken temel hedef; temiz component yapısı, düzenli dosya organizasyonu, Figma tasarımına sadakat ve okunabilir kod kalitesi sağlamaktır.

### Kullanılan Teknolojiler
Teknoloji	Kullanım Amacı
* React 19	Component tabanlı kullanıcı arayüzü geliştirmek
* Vite 8	        Hızlı ve modern frontend geliştirme ortamı oluşturmak
* Tailwind CSS 4	Utility-first yaklaşımıyla hızlı ve tutarlı stillendirme yapmak
* Figma	        Tasarım ölçülerini, renkleri, spacing değerlerini ve layout yapısını referans almak
* GitHub	        Versiyon kontrolü ve proje yönetimi sağlamak
* GitHub Wiki	Proje sürecini teknik dokümantasyon olarak sunmak


### Neden Bu Teknolojiler Kullanıldı?

* React, arayüzü tekrar kullanılabilir componentlere ayırmayı kolaylaştırdığı için tercih edildi. Bu sayede proje bölümleri daha okunabilir, yönetilebilir ve geliştirilebilir hale getirildi.

* Vite, hızlı geliştirme ortamı sunduğu ve React projeleriyle modern bir yapı sağladığı için kullanıldı. Projenin hızlı başlatılması ve geliştirme sürecinde yapılan değişikliklerin anlık olarak görüntülenmesi açısından avantaj sağladı.

* Tailwind CSS, Figma tasarımındaki spacing, renk, typography ve responsive yapıların doğrudan component içerisinde uygulanmasını kolaylaştırdığı için tercih edildi. Bu yaklaşım, ayrı CSS dosyalarında karmaşık stiller yazmadan daha kontrollü bir tasarım süreci sağladı.

* Figma, projenin ana tasarım referansı olarak kullanıldı. Layout düzeni, component konumları, renk paleti, boşluklar ve responsive davranışlar Figma tasarımı dikkate alınarak koda aktarıldı.

* GitHub, proje versiyonlarını takip etmek ve geliştirme sürecini düzenli yönetmek için kullanıldı. GitHub Wiki ise yapılan geliştirmelerin teknik olarak belgelenmesi amacıyla tercih edildi.

### Kurulum Adımları
1. React + Vite Projesi Oluşturma
npm create vite@latest project-name -- --template react
2. Proje Klasörüne Geçme
cd project-name
3. Bağımlılıkları Kurma
npm install
4. Tailwind CSS Kurulumu
npm install tailwindcss @tailwindcss/vite
5. Vite Config Dosyasını Güncelleme
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'
import tailwindcss from '@tailwindcss/vite'

`export default defineConfig({`

  `plugins: [react(), tailwindcss()],`

`})`

6. Tailwind CSS’i Projeye Dahil Etme
`@import "tailwindcss";`


7. Projeyi Çalıştırma
`npm run dev`

### Sonuç

Bu kurulum ile React, Vite ve Tailwind CSS tabanlı modern bir frontend geliştirme ortamı oluşturuldu. Proje; component bazlı geliştirme, düzenli dosya yapısı, responsive tasarım ve Figma’ya sadık arayüz geliştirme hedefleri doğrultusunda hazırlanmıştır.