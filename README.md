# Bamsii Cube - 3D Rubik's cube live wallpaper (Redmi A3x ready)

## APK banane ka asaan tareeqa (Android Studio ke bina)
1. github.com par free account banayein -> New repository (Public) -> create.
2. "uploading an existing file" par click karein aur is zip ke andar ke SAARE files/folders drag-drop karein
   (hidden folder `.github` bhi). Commit karein.
   Agar `.github` upload na ho to Add file > Create new file, naam `.github/workflows/build.yml`
   likhein aur us file ka content paste karein.
3. Repo ke **Actions** tab me "Build APK" chalega (3-6 minute). Complete hone par us run me neeche
   **Artifacts > BamsiiCube-APK** download karein (zip me app-debug.apk hoga).
4. APK ko Redmi A3x me copy karke install karein (Unknown sources allow karein).

## Android Studio se
Folder Open karein -> Sync -> Run.

## Use
- App kholein: cube full screen me khelein. Layer swipe = ghoomti hai, background drag = poora cube ghoomta hai.
- Background tap = scramble, 0.8s long press = reset.
- "Set as wallpaper" dabayein, phir "Set wallpaper" / Home + Lock screen choose karein.
