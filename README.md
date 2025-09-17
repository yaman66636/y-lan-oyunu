import pygame
import random
import time

# Pygame'i başlat
pygame.init()

# Renkler
Beyaz = (255, 255, 255)
Yeşil = (0, 255, 0)  # Yılanın rengi
Kırmızı = (213, 50, 80)  # Logo veya yemek objesinin rengi
Mavi = (50, 153, 213)  # Arka plan rengi
Siyah = (0, 0, 0)

# Ekran boyutu
Genişlik = 600
Yükseklik = 400

# Ekranı oluştur
gameDisplay = pygame.display.set_mode((Genişlik, Yükseklik))
pygame.display.set_caption('Addobbe Dreamwear - Yılan Oyunu')

# FPS kontrolü
clock = pygame.time.Clock()

# Yılanın boyutu ve hızı
yılan_boyutu = 10
yılan_hızı = 15

# Fontlar
font_style = pygame.font.SysFont("bahnschrift", 25)
score_font = pygame.font.SysFont("comicsansms", 35)

# Skor göstergesi
def skor(score):
    value = score_font.render("Skor: " + str(score), True, Beyaz)
    gameDisplay.blit(value, [0, 0])

# Yılanı çizme fonksiyonu
def yılan(yılan_boyutu, yılan_listesi):
    for x in yılan_listesi:
        pygame.draw.rect(gameDisplay, Yeşil, [x[0], x[1], yılan_boyutu, yılan_boyutu])

# Addobbe Dreamwear logolarını yemek olarak kullanma
def yemek(yemekx, yemeki):
    # Bu örnekte yılanın yediği yemek kırmızı renkte olacak
    pygame.draw.rect(gameDisplay, Kırmızı, [yemekx, yemeki, yılan_boyutu, yılan_boyutu])

# Ana oyun fonksiyonu
def oyun():
    oyun_bitti = False
    oyun_başladı = False

    # Başlangıç konumları
    x1 = Genişlik / 2
    y1 = Yükseklik / 2

    x1_hız = 0
    y1_hız = 0

    yılan_listesi = []
    uzunluk = 1

    # Yemek konumu
    yemekx = round(random.randrange(0, Genişlik - yılan_boyutu) / 10.0) * 10.0
    yemeki = round(random.randrange(0, Yükseklik - yılan_boyutu) / 10.0) * 10.0

    while not oyun_bitti:

        while oyun_başladı == False:
            gameDisplay.fill(Mavi)
            mesaj = font_style.render("Oyuna Başlamak İçin Q'ya, Çıkmak İçin C'ye Basın", True, Kırmızı)
            gameDisplay.blit(mesaj, [Genişlik / 6, Yükseklik / 3])
            skor(uzunluk - 1)
            pygame.display.update()

            for event in pygame.event.get():
                if event.type == pygame.QUIT:
                    oyun_bitti = True
                    oyun_başladı = True
                if event.type == pygame.KEYDOWN:
                    if event.key == pygame.K_q:
                        oyun_bitti = True
                        oyun_başladı = True
                    if event.key == pygame.K_c:
                        oyun_bitti = True
                        oyun_başladı = True

        # Tuşları kontrol et
        for event in pygame.event.get():
            if event.type == pygame.QUIT:
                oyun_bitti = True
            if event.type == pygame.KEYDOWN:
                if event.key == pygame.K_w:
                    y1_hız = -yılan_boyutu
                    x1_hız = 0
                elif event.key == pygame.K_s:
                    y1_hız = yılan_boyutu
                    x1_hız = 0
                elif event.key == pygame.K_a:
                    x1_hız = -yılan_boyutu
                    y1_hız = 0
                elif event.key == pygame.K_d:
                    x1_hız = yılan_boyutu
                    y1_hız = 0

        # Yılanın ekran dışına çıkmasını engelle
        if x1 >= Genişlik or x1 < 0 or y1 >= Yükseklik or y1 < 0:
            oyun_bitti = True

        x1 += x1_hız
        y1 += y1_hız
        gameDisplay.fill(Mavi)
        
        # Addobbe Dreamwear logosunu yemek olarak çizme
        yemek(yemekx, yemeki)
        
        yılan_bağlantısı = []
        yılan_bağlantısı.append([x1, y1])
        
        if len(yılan_bağlantısı) > uzunluk:
            del yılan_bağlantısı[0]

        for x in yılan_bağlantısı[:-1]:
            if x == [x1, y1]:
                oyun_bitti = True

        yılan(yılan_boyutu, yılan_bağlantısı)
        skor(uzunluk - 1)

        pygame.display.update()

        # Yılanın yemeği yemesi
        if x1 == yemekx and y1 == yemeki:
            yemekx = round(random.randrange(0, Genişlik - yılan_boyutu) / 10.0) * 10.0
            yemeki = round(random.randrange(0, Yükseklik - yılan_boyutu) / 10.0) * 10.0
            uzunluk += 1

        clock.tick(yılan_hızı)

    pygame.quit()
    quit()

# Oyunu başlat
oyun()
<!DOCTYPE html>
<html lang="tr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Addobbe Dreamwear</title>
    <link rel="stylesheet" href="styles.css">
</head>
<body>
    <header>
        <div class="logo">
            <img src="addobbe_logo.png" alt="Addobbe Dreamwear Logo">
        </div>
        <nav>
            <ul>
                <li><a href="#">Ana Sayfa</a></li>
                <li><a href="#">Ürünler</a></li>
                <li><a href="#">Hakkımızda</a></li>
                <li><a href="#">İletişim</a></li>
            </ul>
        </nav>
    </header>

    <section class="hero">
        <h1>Hayatınızı Renkli Hale Getirin</h1>
        <p>Addobbe Dreamwear ile tarzınızı yansıtın!</p>
        <a href="#" class="cta-button">Alışverişe Başla</a>
    </section>

    <section class="featured-products">
        <h2>Öne Çıkan Ürünler</h2>
        <div class="product">
            <img src="product1.jpg" alt="Ürün 1">
            <h3>Ürün 1</h3>
            <p>Şık ve rahat bir tasarım.</p>
        </div>
        <div class="product">
            <img src="product2.jpg" alt="Ürün 2">
            <h3>Ürün 2</h3>
            <p>Yüksek kaliteli kumaş.</p>
        </div>
        <div class="product">
            <img src="product3.jpg" alt="Ürün 3">
            <h3>Ürün 3</h3>
            <p>Modern çizgilerle tasarlanmış.</p>
        </div>
    </section>

    <footer>
        <p>&copy; 2025 Addobbe Dreamwear - Tüm hakları saklıdır.</p>
    </footer>
</body>
</html>
