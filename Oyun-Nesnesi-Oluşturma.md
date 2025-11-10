# ⚙️ init_game.c — Oyun Nesnesini Kurma

## 🎯 Amaç

Oyun başlamadan önce `t_game` yapısındaki **tüm alt bileşenleri sıfırlamak**,
4 adet doku slotu için bellek ayırmak ve parser’ın dolduracağı alanlara
**başlangıç değerleri** vermek.

Bu fonksiyon oyun motorunun “temiz sayfa”sıdır:
hiçbir görsel kaynak (pencere, image, texture içeriği) henüz oluşturulmaz.
Sadece bellek yapıları hazırlanır.

---

## 🧩 Fonksiyon: `void init_game(t_game *game)`

📄 **Kaynak:** [[srcs/init_game.c](https://chatgpt.com/g/g-p-688caa093e80819198ed580506bac7da-emine/c/6911a336-9ef0-8328-a6b7-17c24a24ec8d#)](#)
*(permalink’i commit hash’inle değiştirebilirsin)*

---

### 🔹 Satır Satır Açıklama

#### 1️⃣ Tüm oyun yapısını sıfırla

```c
ft_memset(game, 0, sizeof(t_game));
```

* `game` değişkeni bellekte ne kaldıysa hepsini temizler.
* Artık her alan `0` veya `NULL`’dır.
* Başlangıçta “çöp değerler”le uğraşılmaz.

---

#### 2️⃣ Alt sistemleri de sıfırla (okunabilirlik için)

```c
ft_memset(&game->mlx, 0, sizeof(t_mlx));
ft_memset(&game->ray, 0, sizeof(t_ray));
ft_memset(&game->hit, 0, sizeof(t_hit));
```

* Aslında üstteki `memset(game, 0, …)` zaten bunu yapar.
* Ama burada amaç **niyeti netleştirmek**: özellikle MLX, ray ve hit yapıları temizleniyor.

---

#### 3️⃣ 4 adet doku için bellek ayır

```c
game->texture = malloc(sizeof(t_texture) * 4);
if (game->texture == NULL)
    exit_safe(game, "Failed to allocate memory for textures", 1);
```

* Oyunda **4 duvar yönü (N, S, W, E)** için ayrı doku (texture) bulunur.
* Bu satır o 4 doku slotunu ayırır.
* Bellek başarısız olursa `exit_safe()` çağrılır → güvenli çıkış.

---

#### 4️⃣ Doku alanlarını sıfırla

```c
ft_memset(game->texture, 0, sizeof(t_texture) * 4);
```

* Texture slotları artık boş ama tanımlı:

  * `img = NULL`, `addr = NULL`, `width/height = 0`
* `load_textures()` çağrıldığında bu alanlar doldurulur.

---

#### 5️⃣ Parser’ın dolduracağı renk alanlarını hazırla

```c
game->map.floor_color = -1;
game->map.ceiling_color = -1;
game->map.is_map_started = -1;
```

* Parser bu değerleri değiştirmek zorundadır.
* `-1` burada **“henüz gelmedi”** anlamında bir işaret değeridir.
* Bu sayede `validate_map_content()` eksik alanları kolayca yakalar.

---

## 🧠 Genel Akış İçinde Yeri

```text
main()
 ├─ validate_arguments()
 ├─ init_game()        ← buradayız
 ├─ parse_map_lines()
 ├─ finalize_map_grid()
 ├─ validate_map_content()
 ├─ setup_player_vectors()
 └─ create_window()
```

Bu fonksiyon sonrasında artık:

* `game` belleği temiz
* `texture[]` hazır
* `floor_color`, `ceiling_color` bekleme modunda
  Yani parser ve render sistemleri güvenle çalışabilir.

---

## 🔗 İlgili Fonksiyonlar

* [[main.c]] — `init_game()` çağrısını yapan başlangıç noktası
* [[window.c]] — pencere ve MLX kaynaklarının oluşturulması
* [[textures.c]] — `load_textures()` ile doku dosyalarının yüklenmesi
* [[render.c]] — oluşturulan verilerle frame çizimi
