# Pancreolana (Pancreatitis ML) — Clinical Decision Support Prototype (CDSS)

[English](#english) | [Русский](#русский)

---

<a name="english"></a>
## English

An offline Android prototype of a **Clinical Decision Support System (CDSS)** for assessing complication risks and classifying forms of acute pancreatitis (ICD-10: `K85`) using local machine learning inference.

This repository is a fork of the `Pancreatitis` Android application. Compared to the original monolithic codebase (Java 11, text-based `SimilarityBasedModel`, bundled SQLite database, and Yandex Cloud sync), this fork extracts core logic into a Java 17 `:core` module, replaces the text similarity heuristic with **ONNX Runtime 1.31.0**, removes cloud dependencies and pre-populated databases, and updates the UI to Material 3.

---

### Changes in This Fork

#### 1. Module Separation (`:core` + `:app`)
- **`:core` (Java 17):** Separated from Android SDK (`android.*`) dependencies. Contains domain models (`Patient`, `Questionnaire`), SPI interfaces (`DatabaseDriver`, `StoragePathProvider`), the manifest parser, and the ONNX inference wrapper.
- **`:app` (Android):** Implements SPI drivers, Android Keystore encryption, local SQLite storage, model asset loading, and the Material 3 UI.

#### 2. Local Inference (ONNX Runtime 1.31.0)
- **Supported Models:** Runs 5 classifiers exported to `.onnx` (`opset 22`): **CatBoost**, **XGBoost**, **LightGBM**, **Random Forest**, and **Logistic Regression**.
- **Feature Preprocessing:** Applies Z-score normalization to 42 clinical and laboratory parameters using `mean` and `scale` values from `model_manifest.json`.
- **Missing Values & Bounds:** Substitutes default reference values for empty form fields and clamps inputs to `[min, max]` ranges specified in the manifest.
- **Checksum Check:** Verifies `.onnx` file hashes via **SHA-256** before loading an inference session.

#### 3. Clinical Formatting & Local Storage
- **ICD-10 (`K85`) & SI Units:** Uses `K85` classification labels (edematous vs. necrotizing forms) and standardizes all 42 inputs to SI units ($10^9$/L, mmol/L, U/L, mg/L, etc.).
- **Summary Export:** Formats assessment results into a plain-text report with one-tap copy to clipboard.
- **Local Encryption:** Stores app settings in `EncryptedSharedPreferences` / Android Keystore (`AES-256-GCM`), hashes local credentials with `PBKDF2WithHmacSHA256` (100,000 iterations), and stores patient entries in pseudonymized form.

#### 4. UI & Debugging Tools
- **Material 3 UI:** Light/dark theme support, risk level color indicators, probability bars, and runtime model switching.
- **Offline Login Stub (`AuthTestBridge`):** Allows local sign-in without an external authentication server (`USE_TEST_AUTH = true`).
- **Diagnostics Screen (`DebugDiagnosticsActivity`):** Opened by tapping the version label 7 times on the profile screen. Displays inference latency across models, raw input/output tensors, and toggles to bypass normalization or SHA-256 checks (shows a 5-second warning banner at startup when active).

---

### Data Privacy & Absence of Personal Data

- **No Real Patient Data:** Unlike earlier upstream revisions that bundled a pre-filled `mobile.db` file, this repository contains **no personal data (PII/PHI), real medical records, or clinical datasets**.
- **Empty Local Database:** Signing in via `AuthTestBridge` initializes a **blank local SQLite database** on the device.
- **Offline Operation:** External cloud sync (`Yandex Cloud API`) is removed; all inference and storage stay local on the device.

---

### Project Structure

```text
Pancreatitis/
├── core/                               # Platform-independent core (Java 17)
│   └── src/main/java/com/pancreatitis/core/
│       ├── database/                   # Data access SPI interfaces
│       ├── ml/                         # OnnxInferenceEngine, FeatureNormalizer, ChecksumVerifier
│       ├── model/                      # Domain entities (Patient, Questionnaire)
│       ├── model/ml/                   # Feature schemas, manifest parser, and model metadata
│       └── storage/                    # Filesystem SPI interfaces
├── app/                                # Android client
│   ├── src/main/assets/models/         # Model weights (.onnx) and model_manifest.json
│   └── src/main/java/com/pancreatitis/
│       ├── infrastructure/             # SPI implementations, AuthTestBridge, ClinicalTerminology
│       ├── modules/prediction/         # PredictionModule facade
│       └── ui/                         # Material 3 screens, dialogs, and DebugDiagnosticsActivity
└── gradle/libs.versions.toml           # Gradle Version Catalog
```

---

### Build & Installation

#### Requirements
- **JDK:** 17
- **Android SDK:** Platform 34 / Build Tools 34.0.0
- **Supported ABIs:** `arm64-v8a`, `armeabi-v7a`, `x86_64`

#### Build Commands

```bash
# Run unit tests for :core and :app
./gradlew test

# Build debug APK
./gradlew :app:assembleDebug
```

Output file: `app/build/outputs/apk/debug/app-debug.apk`

#### Install via ADB

```bash
adb devices
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

---

### Legal Disclaimer & Non-Medical Device Notice

#### 1. Academic & Research Status
This repository, its source code, and compiled binaries constitute an **academic and experimental prototype** created for educational and research purposes to demonstrate on-device machine learning inference.

#### 2. Not a Medical Device
This software:
- **Is NOT a registered medical device** and has no regulatory clearance or registration certificate from Roszdravnadzor, FDA, CE, or any other healthcare authority.
- **Has NOT undergone technical, toxicological, or clinical trials.**
- **Must NOT be used in clinical practice** for diagnosing conditions, prescribing treatment, triaging patients, or making medical decisions of any kind.

#### 3. No Warranty & Limitation of Liability ("AS IS")
- The software is provided **"AS IS"**, without warranty of any kind, express or implied, including prediction accuracy, fitness for a particular purpose, or error-free operation.
- **The author assumes zero liability** (direct, indirect, or consequential) for any damages, clinical or diagnostic errors, harm to health, data loss, or legal/financial costs resulting from the use, modification, or testing of this software. Any compilation, deployment, or execution is performed solely at the user's own risk.

---

<a name="русский"></a>
## Русский

Офлайн-прототип **системы поддержки принятия врачебных решений (СППР)** для оценки риска осложнений и классификации форм острого панкреатита (МКБ-10: `K85`) на базе локального ML-инференса.

Репозиторий является форком Android-приложения `Pancreatitis`. В отличие от оригинала (монолит на Java 11, текстовый алгоритм сходства `SimilarityBasedModel`, предзаполненная БД SQLite в ассетах и синхронизация с Yandex Cloud), в этом форке основная логика вынесена в модуль `:core` на Java 17, вычисления переведены на **ONNX Runtime 1.31.0**, убраны облачная синхронизация и предзаполненные базы данных, а интерфейс переведён на Material 3.

---

### Изменения в форке

#### 1. Разделение на модули (`:core` + `:app`)
- **Модуль `:core` (Java 17):** отделён от зависимостей Android SDK (`android.*`). Содержит доменные сущности (`Patient`, `Questionnaire`), SPI-интерфейсы (`DatabaseDriver`, `StoragePathProvider`), парсер манифеста и обёртку над ONNX Runtime.
- **Модуль `:app` (Android):** реализует драйверы SPI, шифрование через Android Keystore, локальное хранение в SQLite, загрузку моделей из ассетов и интерфейс Material 3.

#### 2. Локальный инференс (ONNX Runtime 1.31.0)
- **Поддерживаемые модели:** запуск 5 классификаторов в формате `.onnx` (`opset 22`): **CatBoost**, **XGBoost**, **LightGBM**, **Random Forest** и **Logistic Regression**.
- **Предобработка признаков:** Z-score нормализация 42 клинико-лабораторных показателей по значениям `mean` и `scale` из `model_manifest.json`.
- **Пропуски и границы:** подстановка эталонных значений по умолчанию при незаполненных полях анкеты и ограничение входных данных диапазоном `[min, max]` из манифеста.
- **Проверка хешей:** сверка контрольных сумм файлов `.onnx` по алгоритму **SHA-256** перед загрузкой сессии инференса.

#### 3. Форматирование данных и локальное хранение
- **МКБ-10 (`K85`) и система СИ:** разделение отёчной и некротической форм по `K85` и приведение всех 42 показателей к единицам СИ ($10^9$/л, ммоль/л, Ед/л, мг/л и др.).
- **Экспорт сводки:** формирование текстового протокола обследования с копированием в буфер обмена по нажатию кнопки.
- **Локальное шифрование:** защита настроек через `EncryptedSharedPreferences` / Android Keystore (`AES-256-GCM`), хеширование локальных учётных данных (`PBKDF2WithHmacSHA256`, 100 000 итераций) и хранение записей в псевдонимизированном виде.

#### 4. Интерфейс и отладка
- **Интерфейс Material 3:** светлая и тёмная темы, цветовая индикация уровня риска, шкалы вероятностей и переключение активной модели «на лету».
- **Заглушка авторизации (`AuthTestBridge`):** автономный вход без внешнего сервера (`USE_TEST_AUTH = true`).
- **Экран отладки (`DebugDiagnosticsActivity`):** открывается по 7 быстрым нажатиям на номер версии в экране профиля. Показывает время инференса по моделям, сырые входные/выходные тензоры и переключатели отключения нормализации или проверки SHA-256 (при активных флагах при запуске показывается предупреждающий баннер на 5 секунд).

---

### Конфиденциальность и отсутствие персональных данных

- **Нет реальных данных пациентов:** в отличие от ранних версий оригинального репозитория с файлом `mobile.db`, этот репозиторий **не содержит персональных данных (ПДн), медицинских записей или клинических выборок**.
- **Пустая локальная БД:** при входе через заглушку `AuthTestBridge` на устройстве создаётся **пустая локальная база данных SQLite**.
- **Работа без сети:** синхронизация с внешними сервисами (`Yandex Cloud API`) удалена; все расчёты и хранение данных выполняются локально на устройстве.

---

### Структура проекта

```text
Pancreatitis/
├── core/                               # Кроссплатформенное ядро (Java 17)
│   └── src/main/java/com/pancreatitis/core/
│       ├── database/                   # SPI-интерфейсы доступа к данным
│       ├── ml/                         # OnnxInferenceEngine, FeatureNormalizer, ChecksumVerifier
│       ├── model/                      # Доменные сущности (Patient, Questionnaire)
│       ├── model/ml/                   # Схемы признаков, парсер манифеста и метаданные моделей
│       └── storage/                    # SPI файловой системы
├── app/                                # Android-клиент
│   ├── src/main/assets/models/         # Веса моделей (.onnx) и model_manifest.json
│   └── src/main/java/com/pancreatitis/
│       ├── infrastructure/             # Реализации SPI, AuthTestBridge, ClinicalTerminology
│       ├── modules/prediction/         # Фасад PredictionModule
│       └── ui/                         # Material 3 экраны, диалоги и DebugDiagnosticsActivity
└── gradle/libs.versions.toml           # Каталог версий библиотек (Version Catalog)
```

---

### Сборка и установка

#### Требования
- **JDK:** 17
- **Android SDK:** Platform 34 / Build Tools 34.0.0
- **Поддерживаемые архитектуры:** `arm64-v8a`, `armeabi-v7a`, `x86_64`

#### Команды сборки

```bash
# Запуск unit-тестов модулей :core и :app
./gradlew test

# Сборка отладочного APK
./gradlew :app:assembleDebug
```

Собранный файл: `app/build/outputs/apk/debug/app-debug.apk`

#### Установка через ADB

```bash
adb devices
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

---

### Отказ от ответственности и правовой статус (Disclaimer)

#### 1. Учебный и научно-исследовательский статус
Данный репозиторий, исходный код и собранные пакеты представляют собой **учебный и экспериментальный прототип**, созданный в образовательных и исследовательских целях для демонстрации локального мобильного инференса моделей машинного обучения.

#### 2. Отсутствие статуса медицинского изделия
Программное обеспечение:
- **Не является медицинским изделием** по смыслу ст. 38 Федерального закона № 323-ФЗ и не имеет регистрационного удостоверения Росздравнадзора или иных регуляторных органов.
- **Не проходило технических, токсикологических и клинических испытаний** в установленном законодательством порядке.
- **Не предназначено** для использования в реальной клинической практике, постановки диагнозов, назначения терапии, оценки тяжести состояния или маршрутизации пациентов в медицинских организациях.

#### 3. Отказ от ответственности («AS IS»)
- Исходный код и бинарные сборки предоставляются на условиях **«КАК ЕСТЬ» («AS IS»)**, без каких-либо явных или подразумеваемых гарантий, включая гарантии точности прогнозов, безошибочности расчётов и пригодности для конкретных целей.
- **Автор репозитория не несёт ответственности** (прямой, косвенной или субсидиарной) за любые последствия использования, модификации, интерпретации результатов или тестирования данного ПО, включая любые врачебные и диагностические решения третьих лиц, вред здоровью, потерю данных или материальные и юридические издержки. Любая компиляция, развёртывание и запуск выполняются пользователем на собственный риск.
