# 🕹️ cub3D Raycasting Motoru – Teknik Wiki

Bu wiki, **`cub3D`** projesinin **motor kısmının** (raycasting, rendering, texture sampling)  
nasıl çalıştığını adım adım açıklar.

---

## 🎬 Frame Akışı (Genel Görünüm)

```text
main()
 ├─ init_game()
 ├─ parse_map_lines()
 ├─ create_window()
      ├─ load_textures()
      ├─ hooks_handler()
      └─ mlx_loop() → game_loop()
                       ├─ apply_input()
                       ├─ draw_background()
                       ├─ draw_world()
                       └─ mlx_put_image_to_window()
