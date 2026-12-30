🌐 TestAutomationWithPlaywrightJava Projesi

Bu repository, **Java + Playwright** kullanılarak geliştirilmiş kapsamlı bir **modern web test otomasyonu** projesidir.
Proje; temel tarayıcı etkileşimlerinden başlayarak ileri seviye UI otomasyonu, hibrit raporlama sistemleri, ekran kaydı, dinamik bekleme stratejileri, CI/CD entegrasyonu ve profesyonel test mimarilerine kadar geniş kapsamlı otomasyon senaryoları içermektedir.

Testler; Playwright framework'ünün modern otomasyon yaklaşımını öğretmek amacıyla aşamalı şekilde yapılandırılmıştır.
Her sınıf belirli bir Playwright özelliğini veya otomasyon tekniğini derinlemesine ele alacak şekilde tasarlanmıştır.

---

# 🎯 Projenin Amacı

- Playwright framework'ünün modern kullanımını öğrenmek
- Java ile profesyonel UI test otomasyonu geliştirmek
- Dinamik locator stratejilerini uygulamak
- Wait strategies (bekleme stratejileri) mantığını kavramak
- Screenshot, video recording ve PDF üretimini öğrenmek
- Allure Report + Extent Reports hibrit raporlama yapısını uygulamak
- CI/CD süreçlerinde Playwright testlerini çalıştırmak
- Gerçek test mimarileri ve reusable yapı oluşturmak
- BaseTest yaklaşımı ile sürdürülebilir framework mantığını öğrenmek

---

# 🛠️ Kullanılan Teknolojiler ve Araçlar

| Teknoloji | Açıklama |
|----------|----------|
| **Java 17** | Test otomasyon dili |
| **Playwright 1.49.0** | Modern web otomasyon framework'ü |
| **JUnit 5** | Test runner ve assertion yapısı |
| **Allure Report** | Gelişmiş test raporlama sistemi |
| **Extent Reports** | HTML tabanlı görsel raporlama |
| **JavaFaker** | Dinamik test verisi üretimi |
| **SLF4J & Logger** | Loglama sistemi |
| **Maven** | Dependency ve build yönetimi |
| **GitHub Actions** | CI/CD otomasyon süreci |
| **IntelliJ IDEA** | Geliştirme ortamı (IDE) |

---

# 📁 Proje Yapısı

```bash
TestAutomationWithPlaywrightJava/
├── .github/
│   └── workflows/
│       └── playwright-ci.yml           # GitHub Actions CI/CD pipeline

├── src/
│   └── test/
│       └── java/

│           ├── testInputAndOutput/     # Screenshot, PDF ve video çıktıları
│           │   ├── P12.png
│           │   ├── P12_1.png
│           │   ├── P12_TestOtomasyonuFullPage.pdf
│           │   └── logo.png

│           ├── utilities/              # Yardımcı framework sınıfları
│           │   ├── BaseTest.java
│           │   └── ExtentManager.java

│           ├── C01_AutoClosure.java
│           ├── C02_ManualClosure.java
│           ├── C03_ScreenSize.java
│           ├── C04_NavigationMethods.java
│           ├── C05_ElementMethods.java
│           ├── C06_ElementMethods.java
│           ├── C07_PageCheckBox.java
│           ├── C08_PageCheckBox_Uncheck.java
│           ├── C09_PageSelect.java
│           ├── C10_TextContent_innerText_innerHTML.java
│           ├── C11_ElementBilgisiAlma_isVisible_isChecked.java
│           ├── C12_Screenshot_Pdf.java
│           ├── C13_BuiltInLocators.java
│           ├── C14_OtherLocators.java
│           ├── C15_PageAssertions.java
│           ├── C16_LocatorAssertions.java
│           ├── C17_Iframe.java
│           ├── C18_Actions.java
│           ├── C19_DragAndDrop.java
│           ├── C20_Dropdown.java
│           ├── C21_BaseTestKullanimi.java
│           ├── C22_BaseTestKullanimi_ExtentReport.java
│           ├── C23_BaseTestKullanimi_AllureReport.java
│           ├── C24_SingleFileUpload.java
│           ├── C25_MultipleFileUpload.java
│           ├── C26_MultipleWindow.java
│           ├── C27_ScreenRecord.java
│           ├── C28_ScreenRecord_AllureReportV2.java
│           ├── C29_AutomationExerciseSignUp.java
│           ├── C30_AutomationExerciseSignUp_AllureReportV2.java
│           ├── C31_Scroll_AllureReportV1.java
│           ├── C32_Scroll_AllureReportV2.java
│           ├── C33_WaitStrategies_AllureReportV1.java
│           ├── C34_WaitStrategies_AllureReportV2.java
│           └── C35_LocatorMasterNotes.java

├── allure-results/
├── pom.xml
├── .gitignore
└── README.md
```

---

# 📂 Müfredat ve Sınıf Yapısı (C01 - C35)

Proje, 35 farklı sınıfta Playwright otomasyonunun kritik konularını kapsamaktadır:

| Seviye | Konular | Örnek Sınıflar |
|----------|----------|----------|
| **Temel UI** | Browser yönetimi, navigation, auto/manual closure | C01 - C04 |
| **Element İşlemleri** | Locator stratejileri, assertions, dropdown, checkbox | C05 - C20 |
| **İleri Seviye UI** | Iframe, multiple window, drag & drop, upload | C17 - C26 |
| **Raporlama & Medya** | Allure, Extent Report, screenshot, video recording | C22 - C32 |
| **Framework Stratejileri** | Wait strategies, BaseTest yapısı, scroll teknikleri | C31 - C35 |

---

# 🎯 Kapsanan Otomasyon Konuları

## 🗓️ Temel Seviye Etkileşimler

| Konu | Açıklama |
|----------|----------|
| Navigation | Sayfa geçişleri, refresh, back-forward işlemleri |
| Locators | CSS, XPath ve Playwright built-in locator kullanımları |
| Assertions | Page ve Locator doğrulamaları |
| Element Actions | Click, fill, hover, select işlemleri |

---

## 🗓️ İleri Seviye UI İşlemleri

| Konu | Açıklama |
|----------|----------|
| Iframe & Windows | Çoklu sekme ve iframe yönetimi |
| Actions | Drag & Drop, keyboard ve mouse aksiyonları |
| File Operations | Tekli/çoklu dosya yükleme işlemleri |
| Wait Strategies | Auto-waiting, explicit wait, dynamic waits |
| Scroll Operations | Sayfa scroll stratejileri |

---

## 🗓️ Raporlama ve Medya Yönetimi

| Konu | Açıklama |
|----------|----------|
| Allure Report | Modern step-based raporlama |
| Extent Reports | HTML dashboard raporları |
| Screen Recording | Test video kayıt sistemi |
| Screenshot | Full-page ve element screenshot işlemleri |
| PDF Generation | Sayfa çıktılarının PDF olarak alınması |

---

# 🏗️ Mimari ve Evrimsel Gelişim (Evolutionary Design)

Bu projeyi farklılaştıran temel noktalardan biri; framework mimarisinin zaman içinde evrimsel olarak geliştirilmiş olmasıdır.

## 1. BaseTest Stratejisi

### V1 (Başlangıç Yaklaşımı)
- Toolkit ile ekran boyutu yönetimi
- Temel browser launch işlemleri
- Basit setup/teardown yapısı

### V2 (Profesyonel Yaklaşım)
- BrowserContext izolasyonu
- `--start-maximized` desteği
- `setViewportSize(null)` kullanımı
- Daha stabil ekran ölçekleme sistemi

### CI/CD Uyumlu Mimari
- Lokal ortamda headed mode
- GitHub Actions ortamında headless mode
- Ortama göre otomatik browser stratejisi

---

## 2. Hibrit Raporlama Sistemi

Proje aynı anda birden fazla raporlama sistemini desteklemektedir:

### Allure Report V1
- @Step anotasyonları
- Klasik step tabanlı raporlama

### Allure Report V2
- `Allure.step()` lambda yaklaşımı
- Nested reporting yapısı
- Daha okunabilir modern raporlama sistemi

### Extent Reports
- HTML dashboard yapısı
- Görsel raporlama ekranı
- Test summary sistemi

### Logger Sistemi
- Konsol üzerinden gerçek zamanlı loglama
- Hata ayıklama kolaylığı

---

# 🔄 CI/CD Süreci (GitHub Actions)

Proje GitHub Actions ile otomatik test pipeline yapısına sahiptir.

CI/CD sürecinde:

- Ubuntu ortamında Java kurulumu yapılır
- Maven cache optimize edilir
- Chromium browser otomatik yüklenir
- Tüm Playwright testleri çalıştırılır
- Allure raporları otomatik oluşturulur
- GitHub Pages üzerinden canlı rapor yayınlanır

---
# 📊 Test Otomasyon Raporu

Son test sonuçlarını görmek için aşağıdaki Allure raporunu inceleyebilirsiniz:

[![Allure Report](https://img.shields.io/badge/Allure%20Report-Live-green?style=for-the-badge&logo=allure)](https://ipeksozbir.github.io/TestAutomationWithPlaywrightJava/allure-history/#/)

---

# ▶️ Projeyi Çalıştırma Adımları

## Ön Gereksinimler

- Java JDK 17 veya üzeri
- Maven kurulu olmalıdır

---

## Kurulum

Repository'i klonlayın:

```bash
git clone https://github.com/IpekSozbir/TestAutomationWithPlaywrightJava.git
```

Bağımlılıkları yükleyin:

```bash
mvn clean install
```
---

## Testleri Çalıştırma

Tüm testleri çalıştırmak için:

```bash
mvn test
```

Belirli bir test sınıfını çalıştırmak için:

```bash
mvn test -Dtest=C30_AutomationExerciseSignUp_AllureReportV2
```

---

## Allure Report Görüntüleme

```bash
allure serve allure-results
```

---

# 📌 Projenin Sağladıkları

- Modern Playwright otomasyon yaklaşımı
- Profesyonel framework mimarisi
- Reusable BaseTest yapısı
- Hybrid reporting architecture
- CI/CD entegrasyonu
- Gelişmiş locator stratejileri
- Dynamic wait management
- Gerçek projeye yakın otomasyon yaklaşımı
- Video recording ve medya yönetimi
- Scroll ve rendering stratejileri
- Profesyonel test raporlama sistemi


---

# 📝 Lisans

Bu proje kişisel eğitim ve portföy amaçlıdır.

Java dilinde Playwright test otomasyonu üzerine edindiğim bilgileri uygulamalı olarak geliştirdiğim kapsamlı bir çalışmadır.

---

🌐 TestAutomationWithPlaywrightJava Project

This repository is a comprehensive modern web test automation project developed using Java + Playwright. The project encompasses a wide range of automation scenarios, starting from basic browser interactions up to advanced UI automation, hybrid reporting systems, screen recording, dynamic wait strategies, CI/CD integration, and professional test architectures.

The tests are structured progressively to teach the modern automation approach of the Playwright framework. Each class is designed to delve deeply into a specific Playwright feature or automation technique.

---

# 🎯 Project Objective

- ⁠Learning the modern usage of the Playwright framework
- Developing professional UI test automation using Java
- Applying dynamic locator strategies
- ⁠Understanding the logic of wait strategies
- ⁠Learning screenshot, video recording, and PDF generation
- ⁠Implementing a hybrid reporting structure with Allure Report + Extent Reports
- Running Playwright tests in CI/CD pipelines
- Creating real test architectures and reusable structures
- Learning sustainable framework logic with the BaseTest approach

# 🛠️ Technologies and Tools Used

| Technology | Description |
|----------|----------|
| **Java 17** | Test automation language  |
| **Playwright 1.49.0** | Modern web automation framework |
| **JUnit 5** | Test runner and assertion structure |
| **Allure Report** | Advanced test reporting system  |
| **Extent Reports** | HTML-based visual reporting |
| **JavaFaker** | Dynamic test data generation |
| **SLF4J & Logger** | Logging system |
| **Maven** | Dependency and build management |
| **GitHub Actions** | CI/CD automation pipeline |
| **IntelliJ IDEA** | Integrated development environment (IDE) |

---

# 📁 Project Structure

```bash
TestAutomationWithPlaywrightJava/
├── .github/
│   └── workflows/
│       └── playwright-ci.yml           # CI/CD GitHub Actions configuration

├── src/
│   └── test/
│       └── java/

│           ├── testInputAndOutput/     # PDFs, screenshots, and logs generated during test execution
│           │   ├── P12.png
│           │   ├── P12_1.png
│           │   ├── P12_TestOtomasyonuFullPage.pdf
│           │   └── logo.png

│           ├── utilities/              # Helper / Utility classes
│           │   ├── BaseTest.java       # Pre-test and post-test setup/teardown configurations
│           │   └── ExtentManager.java  # Reporting manager

│           ├── C01_AutoClosure.java  # Automatic browser closure
│           ├── C02_ManualClosure.java  # Manual browser closure
│           ├── C03_ScreenSize.java    # Viewport / Screen size configurations
│           ├── C04_NavigationMethods.java  # Navigation methods (back, forward, reload)
│           ├── C05_ElementMethods.java  # Element interaction methods
│           ├── C06_ElementMethods.java  # Element interaction methods
│           ├── C07_PageCheckBox.java  # Checkbox interactions
│           ├── C08_PageCheckBox_Uncheck.java  # Checkbox unchecking operations
│           ├── C09_PageSelect.java  # Select dropdown operations
│           ├── C10_TextContent_innerText_innerHTML.java # Text content extraction operations
│           ├── C11_ElementBilgisiAlma_isVisible_isChecked.java # Element state verification operations
│           ├── C12_Screenshot_Pdf.java # Capturing screenshots and generating PDFs
│           ├── C13_BuiltInLocators.java # Usage of Playwright built-in locators
│           ├── C14_OtherLocators.java # Other locator strategies
│           ├── C15_PageAssertions.java # Page-level assertion operations
│           ├── C16_LocatorAssertions.java # Locator-level assertion operations
│           ├── C17_Iframe.java        # Iframe handling and management
│           ├── C18_Actions.java       # Mouse and keyboard action interactions
│           ├── C19_DragAndDrop.java   # Drag and drop operations
│           ├── C20_Dropdown.java      # Dropdown handling operations
│           ├── C21_BaseTestKullanimi.java # Implementation of BaseTest class
│           ├── C22_BaseTestKullanimi_ExtentReport.java # Extent Reports integration with BaseTest
│           ├── C23_BaseTestKullanimi_AllureReport.java # Allure Report integration with BaseTest
│           ├── C24_SingleFileUpload.java # Single file upload tests
│           ├── C25_MultipleFileUpload.java # Multiple file upload tests
│           ├── C26_MultipleWindow.java # Multiple tab / window management
│           ├── C27_ScreenRecord.java  # Video recording operations
│           ├── C28_ScreenRecord_AllureReportV2.java # Video recording + Allure Report integration
│           ├── C29_AutomationExerciseSignUp.java # Automation Exercise sign-up test
│           ├── C30_AutomationExerciseSignUp_AllureReportV2.java # Sign-up test with Allure Report integration
│           ├── C31_Scroll_AllureReportV1.java # Scroll operations with Allure Report integration
│           ├── C32_Scroll_AllureReportV2.java # Advanced scroll operations with Allure Report
│           ├── C33_WaitStrategies_AllureReportV1.java # Dynamic wait strategies with Allure Report
│           ├── C34_WaitStrategies_AllureReportV2.java # Advanced wait strategies with Allure Report
│           └── C35_LocatorMasterNotes.java # Comprehensive locator master notes

├── allure-results/
├── pom.xml
├── .gitignore
└── README.md
```
---

# 📂 Curriculum and Class Structure (C01 - C35) 

The project covers critical Playwright automation topics across 35 different classes:

| Level | Topics | Example Classes |
|----------|----------|----------|
| *Basic UI* | Browser management, navigation, auto/manual closure | C01 - C04 |
| *Element Interactions* | Locator strategies, assertions, dropdowns, checkboxes | C05 - C20 |
| *Advanced UI* | Iframes, multiple windows, drag & drop, uploads | C17 - C26 |
| *Reporting & Media* | Allure, Extent Reports, screenshots, video recording | C22 - C32 |
| *Framework Strategies* | Wait strategies, BaseTest structure, scrolling techniques | C31 - C35 |

---

# 🎯 Covered Automation Topics

## 🗓️ Basic Interactions
| Topic | Description |
|----------|----------|
| Navigation | Page transitions, refresh, back and forward operations |
| Locators | CSS, XPath, and Playwright built-in locator usage |
| Assertions | Page and Locator assertions |
| Element Actions | Click, fill, hover, and select operations |

---

## 🗓️ Advanced UI Operations
| Topic | Description |
|----------|----------|
| Iframe & Windows | Multiple tab and iframe management |
| Actions | Drag and drop, keyboard, and mouse actions |
| File Operations | Single and multiple file upload operations |
| Wait Strategies | Auto-waiting, explicit waits, and dynamic waits |
| Scroll Operations | Page scrolling strategies |

---

## 🗓️ Reporting and Media Management

| Topic | Description |
|----------|----------|
| Allure Report | Modern step-based reporting |
| Extent Reports | HTML dashboard reports |
| Screen Recording | Test video recording system |
| Screenshot | Full-page and element screenshot operations |
| PDF Generation | Exporting page output as PDF |

---

# 🏗️ Architecture and Evolutionary Development (Evolutionary Design)

One of the key aspects that distinguishes this project is the evolutionary development of its framework architecture over time.

### 1. BaseTest Strategy
*   V1 (Initial): Retrieving screen dimensions using the Toolkit, which involves issues with compressed screens and pixel loss.
*   V2 (Professional): Fully compatible screen scaling using BrowserContext isolation, the ⁠ --start-maximized ⁠ argument, and ⁠ setViewportSize(null) ⁠.

