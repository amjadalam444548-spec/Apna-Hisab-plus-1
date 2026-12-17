# APNA HISAB PLUS — ANDROID BUILD PROJECT

## 1. GIT VERSION CONTROL
.git/

## 2. GITHUB AUTOMATION WORKFLOWS
.github/
└── workflows/
    ├── android.yml
    ├── generate-keystore.yml
    └── security-audit.yml

## 3. ANDROID APPLICATION
android/
├── app/
│   ├── src/
│   ├── build.gradle.kts
│   ├── capacitor.build.gradle
│   └── proguard-rules.pro
├── gradle/
│   └── wrapper/
├── build.gradle.kts
├── settings.gradle.kts
├── gradle.properties
└── gradlew

## 4. APPLICATION SOURCE CODE
src/
├── components/
├── screens/
├── i18n/
├── store/
├── types/
├── utils/
├── App.tsx
└── main.tsx

## 5. PUBLIC ASSETS
public/

## 6. BUILD SCRIPTS
scripts/
├── build-apk.sh
├── build-aab.sh
└── verify-project.sh

## 7. DOCUMENTATION
docs/

## 8. ROOT BUILD CONFIGURATION
package.json
package-lock.json
capacitor.config.ts
vite.config.ts
tsconfig.json
index.html
README.md
.gitignore
