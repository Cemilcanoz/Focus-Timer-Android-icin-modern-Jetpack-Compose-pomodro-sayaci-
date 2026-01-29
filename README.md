Focus Timer, Android için modern Jetpack Compose ve Material Design 3 kullanılarak geliştirilmiş, görsel tatmine ve oyunlaştırmaya (gamification) odaklanan şık bir Pomodoro zamanlayıcısıdır.

Standart sıkıcı sayaçlar yerine; renk geçişleri, dairesel ilerleme grafikleri ve başarı anında devreye giren parçacık efektleri (konfeti) ile odaklanmayı keyifli hale getirir.

(Not: Buraya uygulamanın ekran görüntüsünü veya GIF'ini eklemenizi öneririm)

✨ Özellikler
🎨 Dinamik Renk Geçişi: Kalan süreye göre değişen görsel geri bildirim:

🟢 Yeşil: Rahat Mod (> %60)

🟡 Sarı: Odaklanma Modu (> %30)

🔴 Kırmızı: Son Düzlük / Acele Et (< %30)

🎉 Ödül Sistemi (Konfeti): Süre başarıyla tamamlandığında devreye giren, Canvas tabanlı özel fizik motoruna sahip konfeti animasyonu.

🔄 Dairesel İlerleme Çubuğu: Zamanın akışını gösteren modern, iç içe geçmiş dairesel göstergeler.

🛠️ Kolay Kontroller: Süre artırma/azaltma, duraklatma ve tek tuşla sıfırlama özellikleri.

📱 Landscape (Yatay) Tasarım: Tabletler ve yatay kullanım için optimize edilmiş düzen.

🛠️ Kullanılan Teknolojiler
Bu proje tamamen Kotlin ile yazılmış olup, modern Android geliştirme standartlarına uygundur:

Jetpack Compose: %100 deklaratif UI.

Material Design 3: Modern bileşenler (FilledTonalIconButton, OutlinedButton, ColorScheme).

Compose Animation API:

animateFloatAsState: İlerleme çubuğunun yumuşak hareketi için.

animateColorAsState: Renkler arası yumuşak geçiş için.

rememberInfiniteTransition: Konfeti döngüsü için.
