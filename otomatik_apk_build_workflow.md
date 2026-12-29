name: CarPlay Kokpit APK Build

on:
  workflow_dispatch:
  push:
    branches: [ main ]

jobs:
  build-apk:
    runs-on: ubuntu-latest
    permissions:
      contents: write
    steps:
      - name: Depoyu çek
        uses: actions/checkout@v4

      - name: Node.js kur
        uses: actions/setup-node@v4
        with:
          node-version: '20'

      - name: Java 17 kur
        uses: actions/setup-java@v4
        with:
          distribution: 'temurin'
          java-version: '17'

      - name: Web dosyalarını hazırla
        run: |
          mkdir -p www
          cp carplay_kokpit.html www/index.html

      - name: Capacitor bağımlılıklarını kur ve Android projesini oluştur
        run: |
          npm init -y
          npm install @capacitor/core @capacitor/cli @capacitor/android
          npx cap init "CarPlay Kokpit Pro" "com.kokpit.carplaypro" --web-dir www
          cat << 'EOF' > capacitor.config.json
          {
            "appId": "com.kokpit.carplaypro",
            "appName": "CarPlay Kokpit Pro",
            "webDir": "www",
            "server": {
              "androidScheme": "https",
              "cleartext": true
            }
          }
          EOF
          npx cap add android
          npx cap copy android

      - name: Yatay ekran kilidi (landscape), cleartext ve tam ekran ayarlarını uygula
        run: |
          python3 -c '
          p = "android/app/src/main/AndroidManifest.xml"
          with open(p, "r", encoding="utf-8") as f:
              content = f.read()
          if "android:screenOrientation=" not in content:
              content = content.replace("<activity", "<activity android:screenOrientation=\"landscape\"", 1)
          if "android:usesCleartextTraffic=" not in content:
              content = content.replace("<application", "<application android:usesCleartextTraffic=\"true\"", 1)
          if "android:exported=" not in content:
              content = content.replace("<activity ", "<activity android:exported=\"true\" ", 1)
          with open(p, "w", encoding="utf-8") as f:
              f.write(content)
          '

          MAIN_ACT="android/app/src/main/java/com/kokpit/carplaypro/MainActivity.java"
          if [ -f "$MAIN_ACT" ]; then
            cat << 'EOF' > "$MAIN_ACT"
package com.kokpit.carplaypro;

import android.os.Bundle;
import android.view.View;
import android.view.WindowManager;
import com.getcapacitor.BridgeActivity;

public class MainActivity extends BridgeActivity {
  @Override
  public void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    getWindow().addFlags(WindowManager.LayoutParams.FLAG_KEEP_SCREEN_ON);
    hideSystemBars();
  }

  @Override
  public void onWindowFocusChanged(boolean hasFocus) {
    super.onWindowFocusChanged(hasFocus);
    if (hasFocus) {
      hideSystemBars();
    }
  }

  private void hideSystemBars() {
    View decorView = getWindow().getDecorView();
    decorView.setSystemUiVisibility(
      View.SYSTEM_UI_FLAG_IMMERSIVE_STICKY
      | View.SYSTEM_UI_FLAG_LAYOUT_STABLE
      | View.SYSTEM_UI_FLAG_LAYOUT_HIDE_NAVIGATION
      | View.SYSTEM_UI_FLAG_LAYOUT_FULLSCREEN
      | View.SYSTEM_UI_FLAG_HIDE_NAVIGATION
      | View.SYSTEM_UI_FLAG_FULLSCREEN
    );
  }
}
EOF
          fi

      - name: Kokpit uygulama simgesini (ic_launcher) üret
        run: |
          sudo apt-get update -qq && sudo apt-get install -y -qq librsvg2-bin imagemagick || true
          cat << 'EOF' > /tmp/kokpit_icon.svg
          <svg xmlns="http://www.w3.org/2000/svg" width="512" height="512" viewBox="0 0 512 512">
            <defs>
              <linearGradient id="bg" x1="0" y1="0" x2="1" y2="1">
                <stop offset="0%" stop-color="#0f172a"/>
                <stop offset="55%" stop-color="#0284c7"/>
                <stop offset="100%" stop-color="#1e1b4b"/>
              </linearGradient>
            </defs>
            <rect width="512" height="512" rx="116" fill="url(#bg)"/>
            <path d="M96 346 A 168 168 0 1 1 416 346" fill="none" stroke="#f8fafc" stroke-width="26" stroke-linecap="round"/>
            <path d="M96 346 A 168 168 0 0 1 364 176" fill="none" stroke="#38bdf8" stroke-width="26" stroke-linecap="round"/>
            <polygon points="246,356 256,144 266,356" fill="#ef4444"/>
            <circle cx="256" cy="346" r="28" fill="#0f172a" stroke="#ffffff" stroke-width="10"/>
          </svg>
          EOF
          if command -v rsvg-convert >/dev/null 2>&1; then
            for pair in "mdpi:48" "hdpi:72" "xhdpi:96" "xxhdpi:144" "xxxhdpi:192"; do
              dir="${pair%%:*}"
              sz="${pair##*:}"
              out="android/app/src/main/res/mipmap-${dir}"
              mkdir -p "$out"
              rsvg-convert -w "$sz" -h "$sz" /tmp/kokpit_icon.svg -o "${out}/ic_launcher.png"
              cp "${out}/ic_launcher.png" "${out}/ic_launcher_round.png"
              cp "${out}/ic_launcher.png" "${out}/ic_launcher_foreground.png"
            done
          fi

      - name: Debug APK derle
        run: |
          cd android && ./gradlew assembleDebug

      - name: Keystore varsa imzalı Release APK derle
        if: ${{ secrets.ANDROID_KEYSTORE_BASE64 != '' }}
        env:
          KEYSTORE_BASE64: ${{ secrets.ANDROID_KEYSTORE_BASE64 }}
          KEYSTORE_PASSWORD: ${{ secrets.ANDROID_KEYSTORE_PASSWORD }}
          KEY_ALIAS: ${{ secrets.ANDROID_KEY_ALIAS }}
          KEY_PASSWORD: ${{ secrets.ANDROID_KEY_PASSWORD }}
        run: |
          echo "$KEYSTORE_BASE64" | base64 -d > android/app/release-key.jks
          cd android
          ./gradlew assembleRelease \
            -Pandroid.injected.signing.store.file=app/release-key.jks \
            -Pandroid.injected.signing.store.password="$KEYSTORE_PASSWORD" \
            -Pandroid.injected.signing.key.alias="$KEY_ALIAS" \
            -Pandroid.injected.signing.key.password="$KEY_PASSWORD"

      - name: APK çıktısını Artifact olarak yükle
        uses: actions/upload-artifact@v4
        with:
          name: carplay-kokpit-pro-apk
          if-no-files-found: ignore
          path: |
            android/app/build/outputs/apk/debug/app-debug.apk
            android/app/build/outputs/apk/release/app-release.apk

      - name: Release üzerine APK ekle (manuel tetiklemede)
        if: github.event_name == 'workflow_dispatch'
        uses: softprops/action-gh-release@v2
        with:
          tag_name: v${{ github.run_number }}
          name: CarPlay Kokpit Pro v${{ github.run_number }}
          files: android/app/build/outputs/apk/debug/app-debug.apk