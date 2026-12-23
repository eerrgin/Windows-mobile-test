# Ergin Kaplan Device Lab

Ergin Kaplan tarafından bu depo için özgün olarak yazılmış tarayıcı tabanlı cihaz performansı ve ekran kontrol laboratuvarı.

Canlı site: https://eerrgin.github.io/Windows-mobile-test/

## Özellikler
- İnternet indirme/yükleme ve ilk yanıt ölçümü (Cloudflare hız testi uç noktaları).
- JavaScript CPU iş yükü testi.
- WebGL GPU çizim/FPS testi.
- Tarayıcı sinyallerinden türetilen, standart dışı olduğu belirtilen cihaz endeksi.
- Kısa yük boyunca performans kararlılığı gözlemi.
- Tam ekran renklerle manuel ölü/takılı piksel kontrolü.
- Dokunmatik alan ve temas sayımı.
- Destekleniyorsa Battery Status API.
- WebGPU, WebGL, Wake Lock, kamera/mikrofon ve diğer API tespiti.
- Yerel not defteri ve JSON rapor dışa aktarma.
- Mobil/masaüstü uyumlu, bağımlılıksız statik arayüz.

## Teknik dürüstlük
Tarayıcı işletim sistemi seviyesinde donanım teşhisi yapamaz. CPU/GPU sıcaklığı doğrudan okunmaz; kararlılık testi sıcaklık değil performans değişimi ölçer. Ölü piksel testi görsel incelemedir, otomatik kusur teşhisi değildir. Pil sağlığı/kapasitesi ölçülmez. GPU/CPU modeli ve VRAM gizlenebilir. Cihaz endeksi üretici benchmark'ı veya bilimsel standart değildir. İnternet ölçümü uzak sunucu ve ağ koşullarına bağlıdır.

## Gizlilik
Notlar bu tarayıcıda localStorage üzerinde tutulur. Test raporu yalnızca kullanıcı indirdiğinde dosyaya dönüştürülür. Kamera, mikrofon ve konum izni otomatik istenmez. Test sonuçları uygulama sunucusuna yüklenmez. Umami ziyaretçi analitiği, ana Ergin Lab sitesindeki mevcut site kimliğiyle çalışır.

## Yayın
GitHub Actions, HTML kimliklerini, test düğmelerini ve satır içi JavaScript sözdizimini doğruladıktan sonra main dalını GitHub Pages'e dağıtır. İlk yayın için depo sahibi bir kez **Settings → Pages → Build and deployment → Source → GitHub Actions** seçimini yapmalıdır. İş akışı, GitHub token'ına yönetici yetkisi gerektiren Pages sitesini otomatik oluşturmayı denemez.

## Özgünlük ve marka
Arayüz, test akışları, metinler ve uygulama kodu bu depo için özgün olarak yazılmıştır. Hız testi için harici aktarım uç noktaları kullanılır. Proje cihaz üreticilerinin resmi tanı aracı değildir.
© Ergin Kaplan. Proje adı ve marka kullanımı sahibinin beyanı doğrultusunda gösterilir. Bu depo için açık kaynak lisansı verilmemiştir; yeniden dağıtım ve ticari kullanım izni varsayılmamalıdır.
