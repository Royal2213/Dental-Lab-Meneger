# Dental Lab Manager

Dental Lab Manager — Azərbaycan dilində diş laboratoriyası işlərini, həkimləri, qiymətləri, arxivi və hesabatları idarə etmək üçün quraşdırıla bilən PWA.

## GitHub Pages ilə yayımlamaq

1. GitHub-da `Dental-Lab-Manager` adlı **Public** repository yaradın.
2. ZIP-i çıxardıqdan sonra içindəki bütün faylları (icon-192.png və icon-512.png daxil olmaqla) repository-nin əsas (root) hissəsinə yükləyin. Əlavə icons qovluğu yaratmağa ehtiyac yoxdur. `.gitignore` faylını da daxil edin.
3. Repository → **Settings → Pages** bölməsinə keçin.
4. **Deploy from a branch** seçin, branch olaraq `main`, folder olaraq `/ (root)` seçin və **Save** basın.
5. GitHub Pages-in verdiyi HTTPS linkini açın.

## Quraşdırma

- Windows/Edge və ya Chrome: HTTPS linkini açın, ünvan sətrindəki **Install app / Tətbiqi quraşdır** seçimini edin.
- iPhone: Safari-də linki açın → Share → Add to Home Screen.
- İlk dəfə internetlə açıldıqdan sonra tətbiq faylları keşlənir və tətbiq offline açıla bilər.

## Məlumatların saxlanması — vacib

Hazırkı versiya məlumatları həmin cihazın brauzerində (LocalStorage/IndexedDB) saxlayır. GitHub Pages yalnız proqramın kodunu yayımlayır; pasiyent və iş məlumatlarını GitHub-a yazmır. Telefon və kompüter arasında avtomatik sinxronizasiya bu paketdə hələ yoxdur. Hər cihazda ayrıca məlumat bazası olduğuna görə müntəzəm olaraq tətbiqin **Məlumatları yedəklə** düyməsindən JSON ehtiyat nüsxəsi götürün.

## Məxfilik

Pasiyent məlumatlarını, ehtiyat nüsxələri, giriş açarlarını və `.env` fayllarını GitHub repository-yə yükləməyin. `.gitignore` bunların bir qismini qoruyur, amma `.gitignore`-a güvənib həssas faylları repository-yə əlavə etməyin.
