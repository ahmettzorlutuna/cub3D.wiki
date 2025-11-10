
---

# 3) `main.c` sayfası
Bunu “main.c” diye yeni sayfaya yapıştır.

```md
# main.c — Başlatma Akışı

## 🎯 Amaç
Uygulamayı **güvenli ve sıralı** şekilde ayağa kaldırmak: doğrula → yükle → kur → pencereyi aç → döngüye gir.

---

## 🧩 Fonksiyon: `int main(int argc, char **argv)`

1. `t_game game;`  
   - Tüm motor durumunu (MLX, map, player, ray, hit, textures) tutan ana yapı.

2. `validate_arguments(argc, argv);`  
   - Dosya argümanı var mı, uzantı doğru mu → hızlı ve net **erken hata**.

3. `init_game(&game);`  
   - Bellek temizliği ve başlangıç değerleri.  
   - 4 dokuluk dizi ayır (N/S/W/E).  
   - Renkleri `-1` yap (parser doldurmazsa yakalansın).

4. `parse_map_lines(argv[1], &game);`  
   - Harita dosyasını satır satır okur.  
   - `map.grid`, `north/south/west/east_texture_path`, `floor/ceiling_color` alanlarını doldurur.

5. `finalize_map_grid(&game.map);`  
   - Grid’i normalize eder (satır uzunlukları vs.); raycast sırasında taşmaların önüne geçer.

6. `validate_map_content(&game);`  
   - Mantıksal doğrulama: duvarlarla çevrili mi, tek oyuncu başlangıcı var mı, renkler/texture yolları geldi mi, vb.

7. `setup_player_vectors(&game);`  
   - Oyuncu yönü (`dir`) ve görüş düzlemi (`plane`) FOV’a göre kurulur.

8. `create_window(&game);`  
   - MLX init, pencere + framebuffer image oluşturma, image addr/bpp/line_len alma.  
   - Texture dosyalarını RAM’e yükleme.  
   - Input/çıkış hook’ları bağlama.  
   - `mlx_loop` ile **frame döngüsünü** başlatma (her karede `game_loop`).

9. `return (0);`  
   - Normal çıkış.

---

## 🔗 İlgili
- [[init_game.c]] — temiz başlangıç & texture dizisi
- [[window.c]] — pencere/FB/doku hazırlığı + event loop
- [[render.c]] — frame başına çizim akışı
