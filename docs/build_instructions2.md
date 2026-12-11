Актуальный порядок сборки: docs/about_the_project/README_PROJECT.md, раздел 11; основной способ: bash build_clean.sh

data (из корня проекта):

bash
cd /mnt/a/car_app
export APP_VARIANT=data
npx expo prebuild --platform android --clean
./restore_signing.sh
grep -n "applicationId" android/app/build.gradle

Проверь: должно быть com.escobarte.autoapp без суффикса. Затем:

bash
cd android && ./gradlew assembleRelease && cd ..
cp android/app/build/outputs/apk/release/app-release.apk ~/apk_data.apk

clean:

bash
export APP_VARIANT=clean
npx expo prebuild --platform android --clean
./restore_signing.sh
grep -n "applicationId" android/app/build.gradle

Проверь: должен появиться applicationIdSuffix '.clean'. Затем:

bash
cd android && ./gradlew assembleRelease && cd ..
mv android/app/build/outputs/apk/release/app-release.apk /mnt/c/Users/Admin/OneDrive/car_apk/Ver_4_export_solving/apk_clean-v$date.apk

mv android/app/build/outputs/apk/release/app-release.apk /mnt/c/Users/Admin/OneDrive/car_apk/Ver_4_export_solving/apk_clean-v$(date +"%Y-%m-%d_%H-%M-%S").apk

Три правила: всегда --clean, сразу после него restore_signing.sh, и grep до gradlew. Имя APK — без -unsigned.

Оба старых приложения с телефона удали — подпись сменилась, поверх не встанут.

Exit