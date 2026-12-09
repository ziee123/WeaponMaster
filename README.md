# WeaponMaster (versi tulis ulang)

Plugin custom item untuk Paper 1.21.x dengan Java 21. Config dan prefix sama persis dengan jar asli.

## Build
    mvn package
Hasil ada di target/WeaponMaster-1.0-SNAPSHOT.jar.

## Pasang
1. Hapus jar WeaponMaster lama dari folder plugins/.
2. Copy jar baru ke plugins/.
3. Restart server.

## Izin
Perintah /citem memakai permission weaponmaster.admin (default: op), sama seperti jar asli.
Untuk staff, owner, co-owner, dan admin, beri permission itu lewat plugin izin kamu.

## Yang sudah sama dengan jar asli
- config.yml dan prefix.yml (disalin apa adanya dari jar).
- Semua pesan dan placeholder, termasuk title saat craft sekali-jadi.
- data.yml dengan daftar crafted-items, dibuat saat plugin pertama kali jalan.
- /citem give, list, reload, dan help.
- Atribut damage, enchant vanilla, custom model data, dan resep.
- Efek ability: 14 dari 35 (SPEED, STRENGTH, REGENERATION, INVISIBILITY, FLIGHT, SMOKE_BOMB, serta LIGHTNING, HEAL, POTION, EXPLOSION, WITHER, FIRE_RING, ORBITAL_STRIKE, ORBITAL_WITHER_STRIKE).

## Belum ada
- GUI editor (/citem gui).
- Input lewat chat untuk nama, lore, material, dan lainnya.
- Merge custom enchant di anvil.
- 21 efek ability lainnya.
