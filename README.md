# Pancreolana (Pancreatitis ML) — Clinical Decision Support Prototype (CDSS)

[English](#english) | [Русский](#русский)

---

<a name="english"></a>
## English

An offline-capable mobile **Clinical Decision Support System (CDSS) prototype** for assessing complication risks and classifying clinical forms of acute pancreatitis (ICD-10: `K85`) using local machine learning inference.

This repository is an architectural modernization of the original monolithic `Pancreatitis` Android application (Java 11, text-based `SimilarityBasedModel`, bundled SQLite database, and Yandex Cloud sync). In this fork, business logic and ML inference are decoupled into a pure Java 17 `:core` module, inference is migrated to native **ONNX Runtime 1.31.0**, cloud dependencies and pre-populated databases are removed, and the UI is rebuilt with Material 3.

---

### Key Engineering Changes

#### 1. Modular Architecture (`:core` + `:app`)
- **Core Module `:core` (Java 17):** Completely decoupled from the Android SDK (`android.*`). Contains domain entities (`Patient`, `Questionnaire`), Service Provider Interface (SPI) contracts (`DatabaseDriver`, `StoragePathProvider`), dynamic manifest parsing, and the ONNX inference engine. Can be reused in desktop or backend JVM services.
- **Client Module `:app` (Android):** Implements platform-specific SPI drivers, hardware-backed cryptography via Android Keystore, local SQLite persistence, model asset lifecycle management, and the Material 3 UI.

#### 2. Local ML Inference Pipeline (ONNX Runtime 1.31.0)
- **Multi-Model Support:** Runs 5 trained classifiers exported to `.onnx` (`opset 22`): **CatBoost**, **XGBoost**, **LightGBM**, **Random Forest**, and **Logistic Regression**.
- **Dynamic Feature Schema:** Normalizes 42 clinical and laboratory parameters via Z-score scaling driven by metadata from `model_manifest.json`.
- **Input Fault Tolerance:** Automatically imputes missing questionnaire fields with reference default values and clamps inputs to physiological `[min, max]` bounds defined in the manifest.
- **Model Integrity Verification:** Validates `.onnx` binary checksums via **SHA-256** prior to initializing an inference session.

#### 3. Clinical Terminology & Local Data Protection
- **ICD-10 (`K85`) Classification:** Distinguishes edematous vs. necrotizing forms of acute pancreatitis.
- **SI Units Standardization:** All 42 clinical/laboratory features are standardized to International System of Units ($10^9$/L, mmol/L, U/L, mg/L, etc.).
- **Structured MIS / EMIAS Protocol Export:** Generates a plain-text clinical summary protocol with one-tap clipboard export.
- **Local Cryptography & Pseudonymization:** Protects on-device preferences via `EncryptedSharedPreferences` / Android Keystore (`AES-256-GCM`), hashes local credentials with `PBKDF2WithHmacSHA256` (100,000 iterations), and stores patient records in pseudonymized form.

#### 4. UI & Engineering Diagnostics
- **Material 3 Interface:** Adaptive light/dark themes, semantic risk level containers, probability distribution indicators, and runtime model switching.
- **Offline Auth Bridge (`AuthTestBridge`):** Enables standalone local login without an external authentication backend (`USE_TEST_AUTH = true`).
- **Diagnostics Screen (`DebugDiagnosticsActivity`):** Accessible via 7 rapid taps on the version label in the profile screen. Provides multi-model latency benchmarking, raw input/output tensor inspection, and debug toggles to bypass normalization or SHA-256 verification (flagged by a 5-second warning banner at startup when active).

---

### Data Privacy & Absence of Personal Data

- **No Real Patient Data in Repository:** Unlike earlier upstream revisions that bundled a pre-filled `mobile.db` asset, this repository contains **zero personal data (PII/PHI), real medical records, or clinical datasets**.
- **Clean Local Initialization:** Logging in through the offline `AuthTestBridge` stub initializes a **blank local SQLite database** on the device.
- **No External Telemetry or Cloud Sync:** External cloud storage synchronization (`Yandex Cloud API`) is removed from the runtime path; all inference and data storage remain strictly local to the device.

---

### Project Structure

```text
Pancreatitis/
├── core/                               # Platform-independent core (Java 17)
│   └── src/main/java/com/pancreatitis/core/
│       ├── database/                   # Data access SPI abstractions
│       ├── ml/                         # OnnxInferenceEngine, FeatureNormalizer, ChecksumVerifier
│       ├── model/                      # Domain entities (Patient, Questionnaire)
│       ├── model/ml/                   # Feature schemas, manifest parser, and model metadata
│       └── storage/                    # Filesystem SPI abstractions
├── app/                                # Android mobile client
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
# Run unit tests across :core and :app
./gradlew test

# Build debug APK
./gradlew :app:assembleDebug
```

Output artifact: `app/build/outputs/apk/debug/app-debug.apk`

#### Device Installation (ADB)

```bash
adb devices
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

---

### Legal Disclaimer & Non-Medical Device Notice

#### 1. Academic & Research Status
This repository, its source code, and any compiled binaries constitute an **academic and experimental software engineering prototype** developed strictly for educational and research demonstration of on-device machine learning inference.

#### 2. Not a Medical Device
This software:
- **Is NOT a registered medical device** and holds no regulatory clearance or registration certificate from Roszdravnadzor, FDA, CE, or any other healthcare authority.
- **Has NOT undergone technical, toxicological, or clinical trials.**
- **Must NOT be used in clinical practice** for diagnosing conditions, prescribing treatment, triaging patients, or making medical decisions of any kind.

#### 3. No Warranty & Limitation of Liability ("AS IS")
- The software is provided **"AS IS"**, without warranty of any kind, express or implied, including accuracy of predictions, fitness for a particular purpose, or uninterrupted operation.
- **The author assumes zero liability** (direct, indirect, or consequential) for any damages, clinical or diagnostic errors, harm to patient health, data loss, or legal/financial costs arising from the use, modification, or testing of this software. Any compilation, deployment, or execution is performed solely at the user's own risk.

---

<a name="русский"></a>
## Русский

Мобильный прототип **системы поддержки принятия врачебных решений (СППР)** для оценки риска осложнений и классификации клинических форм острого панкреатита (МКБ-10: `K85`) на базе локального ML-инференса.

Репозиторий представляет собой архитектурную модернизацию исходного монолитного Android-приложения `Pancreatitis` (Java 11, текстовый алгоритм сходства `SimilarityBasedModel`, предзаполненная БД SQLite в ассетах и синхронизация с Yandex Cloud). В данном форке бизнес-логика и ML-инференс вынесены в независимый модуль `:core` на Java 17, вычисления переведены на нативный рантайм **ONNX Runtime 1.31.0**, удалены внешние облачные зависимости и предзаполненные базы данных, а интерфейс переработан на Material 3.

---

### Ключевые инженерные изменения

#### 1. Модульная архитектура (`:core` + `:app`)
- **Модуль ядра `:core` (Java 17):** полностью очищен от зависимостей Android SDK (`android.*`). Содержит доменные сущности (`Patient`, `Questionnaire`), SPI-контракты (`DatabaseDriver`, `StoragePathProvider`), парсер динамического манифеста и движок инференса. Может переиспользоваться в десктопных и серверных JVM-сервисах.
- **Модуль клиента `:app` (Android):** реализует платформенные драйверы SPI, аппаратную криптографию через Android Keystore, локальное хранение в SQLite, управление жизненным циклом ассетов моделей и интерфейс Material 3.

#### 2. Локальный ML-пайплайн (ONNX Runtime 1.31.0)
- **Поддержка 5 моделей классификации:** инференс моделей в формате `.onnx` (`opset 22`): **CatBoost**, **XGBoost**, **LightGBM**, **Random Forest** и **Logistic Regression**.
- **Динамическая схема признаков:** нормализация 42 клинико-лабораторных показателей методом Z-score scaling на основе метаданных из `model_manifest.json`.
- **Обработка пропусков и границ:** автоматическая подстановка эталонных значений по умолчанию при незаполненных полях анкеты и ограничение входных данных физиологическим диапазоном `[min, max]`.
- **Контроль целостности моделей:** проверка контрольных сумм файлов `.onnx` по алгоритму **SHA-256** перед инициализацией сессии инференса.

#### 3. Клиническая терминология и защита локальных данных
- **Кодирование по МКБ-10 (`K85`):** разделение отёчной и некротической форм острого панкреатита.
- **Приведение к системе СИ:** все 42 клинико-лабораторных параметра стандартизированы в единицах Международной системы единиц ($10^9$/л, ммоль/л, Ед/л, мг/л и др.).
- **Экспорт протокола для МИС / ЕМИАС:** формирование структурированного текстового протокола обследования с копированием в буфер обмена в одно действие.
- **Технические меры защиты локальных данных:** шифрование настроек через `EncryptedSharedPreferences` / Android Keystore (`AES-256-GCM`), хеширование локальных учётных данных (`PBKDF2WithHmacSHA256`, 100 000 итераций) и хранение записей пациентов в псевдонимизированном виде.

#### 4. Интерфейс и инженерная диагностика
- **Интерфейс Material 3:** адаптивная светлая и тёмная темы, семантическая цветовая индикация уровня риска, визуализация распределения вероятностей и переключение активной ML-модели «на лету».
- **Автономный мост авторизации (`AuthTestBridge`):** локальный вход без внешнего сервера авторизации (`USE_TEST_AUTH = true`).
- **Экран диагностики (`DebugDiagnosticsActivity`):** открывается по 7 быстрым нажатиям на номер версии в экране профиля. Включает бенчмарк задержек инференса по всем моделям, инспектор входных/выходных тензоров и отладочные переключатели отключения нормализации или проверки SHA-256 (при активных переопределениях при старте отображается 5-секундный предупреждающий баннер).

---

### Конфиденциальность и отсутствие персональных данных

- **Отсутствие реальных данных пациентов в репозитории:** в отличие от ранних версий оригинального репозитория, содержавших файл `mobile.db`, данный репозиторий **не содержит персональных данных (ПДн), медицинских записей пациентов или предзаполненных клинических баз данных**.
- **Инициализация чистой локальной БД:** при авторизации через автономную заглушку `AuthTestBridge` на устройстве создаётся **пустая локальная база данных SQLite**.
- **Отсутствие сетевого обмена и облачной синхронизации:** синхронизация с внешними облачными сервисами (`Yandex Cloud API`) исключена; все вычисления и хранение данных выполняются исключительно локально на устройстве.

---

### Структура проекта

```text
Pancreatitis/
├── core/                               # Кроссплатформенное ядро (Java 17)
│   └── src/main/java/com/pancreatitis/core/
│       ├── database/                   # SPI-абстракции доступа к данным
│       ├── ml/                         # OnnxInferenceEngine, FeatureNormalizer, ChecksumVerifier
│       ├── model/                      # Доменные сущности (Patient, Questionnaire)
│       ├── model/ml/                   # Схемы признаков, парсер манифеста и метаданные моделей
│       └── storage/                    # SPI файловой системы
├── app/                                # Мобильный клиент (Android)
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

Собранный пакет: `app/build/outputs/apk/debug/app-debug.apk`

#### Установка на устройство (ADB)

```bash
adb devices
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

---

### Отказ от ответственности и правовой статус (Disclaimer)

#### 1. Учебный и научно-исследовательский статус
Данный репозиторий, исходный код и собранные программные пакеты представляют собой исключительно **учебный, экспериментальный и научно-исследовательский прототип** (выпускную квалификационную / научно-исследовательскую работу), созданный в образовательных целях для демонстрации архитектуры локального мобильного инференса моделей машинного обучения.

#### 2. Отсутствие статуса медицинского изделия
Программное обеспечение:
- **Не является медицинским изделием** по смыслу ст. 38 Федерального закона № 323-ФЗ и не имеет регистрационного удостоверения Росздравнадзора или иных регуляторных органов.
- **Не проходило технических, токсикологических и клинических испытаний** в установленном законодательством порядке.
- **Категорически не предназначено** для использования в реальной клинической практике, постановки диагнозов, назначения терапии, оценки тяжести состояния или маршрутизации пациентов в медицинских организациях.

#### 3. Полный отказ от ответственности («AS IS»)
- Исходный код и бинарные сборки предоставляются на условиях **«КАК ЕСТЬ» («AS IS»)**, без каких-либо явных или подразумеваемых гарантий, включая гарантии точности прогнозов, безошибочности расчётов и пригодности для конкретных целей.
- **Автор репозитория не несёт никакой ответственности** (прямой, косвенной или субсидиарной) за любые последствия использования, модификации, интерпретации результатов или тестирования данного программного обеспечения, включая любые врачебные и диагностические решения третьих лиц, вред здоровью, потерю данных или материальные и юридические издержки. Любая компиляция, развёртывание и запуск осуществляются пользователем исключительно на собственный риск.
