## Hero Section Responsive Yapısı

Hero section, desktop görünümde iki kolonlu bir yapı olarak düzenlenmiştir. Sol tarafta başlık, açıklama metni ve seçim alanı; sağ tarafta ise uygulama mockup görseli yer almaktadır. Desktop düzende bu yapı `lg:flex-row` ile yan yana getirilmiştir.

Mobil görünümde ekran genişliği azaldığı için içerikler alt alta alınmıştır. Bunun için ana container’da `flex-col lg:flex-row` kullanılmıştır. Böylece mobilde dikey, desktop’ta yatay bir yerleşim elde edilmiştir.

Mobil tasarımda görselin yazıdan önce gelmesi gerektiği için `order` class’ları kullanılmıştır. Yazı alanına `order-2 lg:order-1`, görsel alanına ise `order-1 lg:order-2` verilmiştir. Bu sayede mobilde görsel üstte, desktop’ta ise görsel sağ tarafta konumlanır.

Desktop ve mobil buton davranışı da ayrı yönetilmiştir. Desktop’ta Find Now butonu seçim kutusunun içinde görünürken, mobilde bu buton seçim kutusunun altında ayrı olarak gösterilmiştir. Bunun için desktop butonda `hidden lg:block`, mobil butonda ise `lg:hidden` kullanılmıştır.

`px-7 lg:px-0` ile mobilde kenar boşluğu korunmuş, desktop’ta ise içerik `max-w-[1200px]` container yapısına göre hizalanmıştır. Ayrıca `overflow-hidden`, büyük hero görselinin desktop’ta sağa taşması durumunda yatay scroll oluşmasını engellemek için kullanılmıştır.!!
