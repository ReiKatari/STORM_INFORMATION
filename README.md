<p align="center">
  <img src="logo.png" alt="STORM INFORMATION" width="128" height="128"/>
</p>

<h1 align="center">STORM INFORMATION</h1>

<p align="center">
  <img src="https://img.shields.io/badge/%D0%AF%D0%B7%D1%8B%D0%BA-C%23_%2F_C%2B%2B-8b5cf6?style=for-the-badge&logo=dotnet&logoColor=white" alt="Язык C# / C++"/>
  <img src="https://img.shields.io/badge/%D0%98%D0%BD%D1%82%D0%B5%D1%80%D1%84%D0%B5%D0%B9%D1%81-WPF_%2F_XAML-06b6d4?style=for-the-badge" alt="Интерфейс WPF / XAML"/>
  <img src="https://img.shields.io/badge/%D0%9E%D0%A1-Windows_10_%2F_11_x64-3b82f6?style=for-the-badge" alt="ОС Windows 10 / 11 x64"/>
  <img src="https://img.shields.io/badge/%D0%9C%D0%BE%D0%BD%D0%B8%D1%82%D0%BE%D1%80%D0%B8%D0%BD%D0%B3-WMI_%2F_CPUID_%2F_SMBIOS-10b981?style=for-the-badge" alt="Мониторинг WMI / CPUID / SMBIOS"/>
  <img src="https://img.shields.io/badge/%D0%9D%D0%B0%D0%BA%D0%BE%D0%BF%D0%B8%D1%82%D0%B5%D0%BB%D0%B8-SMART_%2F_NVMe-f59e0b?style=for-the-badge" alt="Накопители SMART / NVMe"/>
  <img src="https://img.shields.io/badge/%D0%AD%D0%BA%D0%BE%D1%81%D0%B8%D1%81%D1%82%D0%B5%D0%BC%D0%B0-STORM_SOFT-ec4899?style=for-the-badge" alt="Экосистема STORM SOFT"/>
</p>

## Описание

**STORM INFORMATION** - центр аппаратного мониторинга, глубокой системной диагностики и сбора подробных сведений о конфигурации компьютера, операционной системы, драйверов и текущего состояния комплектующих. Приложение объединяет низкоуровневые парсеры CPUID и SMBIOS, вызовы Win32 API и интерфейсы Windows Management Instrumentation (WMI) с наглядными графиками телеметрии в реальном времени и экспортом полных диагностических отчетов в текстовом и HTML-формате.

## Происхождение и форки

Оригинальная разработка в составе экосистемы **STORM SOFT**, созданная на C# (.NET 9.0), C++ и WPF для комплексного аппаратного мониторинга и системной диагностики Windows.

## Описание технологического стека

- **Языки программирования**: C# (.NET 9.0) и C++ для низкоуровневого доступа к датчикам и оборудованию.
- **Пользовательский интерфейс**: WPF и XAML с графиками телеметрии в реальном времени.
- **Сбор системных данных**: Windows Management Instrumentation (WMI), Win32 API, а также парсеры CPUID и SMBIOS.

## Ключевые возможности

- **Глубокий анализ CPU, памяти и GPU**: отображение точных спецификаций, рабочих частот, температурных датчиков, таймингов ОЗУ и поддерживаемых аппаратных инструкций.
- **Телеметрия в реальном времени**: динамическое отслеживание показателей нагрузки, температур и состояния компонентов на интерактивных графиках WPF.
- **Мониторинг накопителей и SMART**: чтение параметров SMART, контроль температуры, процента износа SSD и скоростных характеристик дисков.
- **Сбор данных об ОС и драйверах**: инспекция конфигурации операционной системы Windows, установленных драйверов и системных устройств.
- **Экспорт диагностических отчетов**: сохранение полной сводки о системе и оборудовании в текстовом файле или структурированном HTML-отчете.

## Поддерживаемые платформы и форматы

- **Операционные системы**: Windows 10 (x64) и Windows 11 (x64).
- **Аппаратная архитектура**: настольные ПК и ноутбуки x86-64 с поддержкой .NET 9.0, WMI и Win32 API.

## Установка и запуск

- **Готовая сборка (установщик или портативный архив)**: скачайте файл `Setup.exe` или архив `Portable.zip` из раздела **Releases** на GitHub, установите или распакуйте программу и запустите ее.
- **Сборка из исходного кода**: откройте проекты из каталога `Sources` (C# .NET 9.0 / C++) и выполните сборку в Visual Studio или через `dotnet build`.

## Благодарности

- **Программы и утилиты**: команда LibreHardwareMonitor (Michael Möller, Nick Miller) - за открытые наработки в области низкоуровневого мониторинга оборудования.
- **Технологии и библиотеки**: сообщество разработчиков Win32 API - за документирование системных счетчиков производительности, а также платформа .NET 9.0, WPF и WMI.
- **Форматы и сервисы**: аппаратные спецификации CPUID, SMBIOS, SMART и стандарты экспорта отчетов TXT/HTML.
- **Дизайн-система и экосистема**: единые стандарты разработки и инструментарий экосистемы **STORM SOFT**.

## Локализация и описание на 16 языках

<details>
<summary><strong>Deutsch</strong></summary>

<div>

**Zentrale fuer Hardware-Monitoring, tiefgehende Systemdiagnose und Echtzeit-Telemetrie unter Windows.**

- Tiefgehende CPU-, RAM- und GPU-Analyse: Spezifikationen, Taktraten, Temperaturen, Timings und Hardware-Befehlssaetze.
- Echtzeit-Telemetriediagramme in einer modernen WPF- und XAML-Oberflaeche.
- Laufwerksueberwachung: SMART-Werte, Temperaturen, SSD-Verschleiss und Geschwindigkeitsdaten.
- Export vollstaendiger System-, Treiber- und Hardwareberichte im TXT- und HTML-Format.

Laden Sie Setup.exe oder das Archiv Portable.zip aus den GitHub Releases herunter und starten Sie die Anwendung unter Windows 10/11 x64.

</div>

</details>

<details>
<summary><strong>English</strong></summary>

<div>

**Hardware monitoring, deep system diagnostics, and real-time component telemetry hub for Windows.**

- Deep CPU, memory, and GPU inspection: detailed specifications, clock speeds, temperatures, timings, and instruction sets.
- Real-time telemetry graphs built on WPF and XAML powered by WMI, Win32 API, and CPUID/SMBIOS parsers.
- Storage health monitoring: SMART attributes, drive temperatures, SSD wear level, and throughput metrics.
- Full diagnostic report export for OS, drivers, and hardware configuration in TXT and HTML formats.

Download Setup.exe or Portable.zip from GitHub Releases and launch the application on Windows 10/11 x64.

</div>

</details>

<details>
<summary><strong>Español</strong></summary>

<div>

**Centro de monitoreo de hardware, diagnostico profundo del sistema y telemetria en tiempo real para Windows.**

- Analisis profundo de CPU, memoria y GPU: especificaciones, frecuencias, temperaturas, latencias e instrucciones.
- Graficos de telemetria en tiempo real sobre interfaz WPF y XAML con WMI, Win32 API, CPUID y SMBIOS.
- Monitoreo de unidades de almacenamiento: datos SMART, temperatura, desgaste de SSD y velocidad.
- Exportacion de informes completos del sistema, controladores y hardware en formato TXT y HTML.

Descarga Setup.exe o el archivo Portable.zip desde GitHub Releases y ejecuta la aplicacion en Windows 10/11 x64.

</div>

</details>

<details>
<summary><strong>Français</strong></summary>

<div>

**Centre de surveillance materielle, de diagnostic systeme avance et de telemetrie en temps reel pour Windows.**

- Analyse approfondie du CPU, de la memoire et du GPU : specifications, frequences, temperatures, timings et jeux d'instructions.
- Graphiques de telemetrie en temps reel sous WPF et XAML alimentes par WMI, Win32 API, CPUID et SMBIOS.
- Surveillance des disques : donnees SMART, temperature, taux d'usure des SSD et performances.
- Exportation de rapports complets sur le systeme, les pilotes et le materiel aux formats TXT et HTML.

Telechargez Setup.exe ou l'archive Portable.zip depuis GitHub Releases et lancez l'application sous Windows 10/11 x64.

</div>

</details>

<details>
<summary><strong>Italiano</strong></summary>

<div>

**Centro di monitoraggio hardware, diagnostica di sistema avanzata e telemetria in tempo reale per Windows.**

- Analisi approfondita di CPU, memoria e GPU: specifiche, frequenze, temperature, timing e set di istruzioni.
- Grafici di telemetria in tempo reale con interfaccia WPF e XAML tramite WMI, Win32 API, CPUID e SMBIOS.
- Monitoraggio delle unita di archiviazione: dati SMART, temperature, usura SSD e velocita dei dischi.
- Esportazione di report completi su sistema operativo, driver e hardware nei formati TXT e HTML.

Scarica Setup.exe o l'archivio Portable.zip da GitHub Releases e avvia l'applicazione su Windows 10/11 x64.

</div>

</details>

<details>
<summary><strong>Português (Brasil)</strong></summary>

<div>

**Central de monitoramento de hardware, diagnostico avancado do sistema e telemetria em tempo real para Windows.**

- Analise profunda de CPU, memoria e GPU: especificacoes, frequencias, temperaturas, latencias e instrucoes.
- Graficos de telemetria em tempo real em WPF e XAML com WMI, Win32 API e leitores CPUID/SMBIOS.
- Monitoramento de armazenamento: dados SMART, temperatura, nivel de desgaste de SSD e velocidade.
- Exportacao de relatorios completos do sistema, drivers e hardware nos formatos TXT e HTML.

Baixe o Setup.exe ou o pacote Portable.zip na secao Releases do GitHub e execute no Windows 10/11 x64.

</div>

</details>

<details>
<summary><strong>Tiếng Việt</strong></summary>

<div>

**Trung tam giam sat phan cung, chan doan he thong chuyen sau va do luong thoi gian thuc cho Windows.**

- Phan tich sau CPU, RAM va GPU: thong so ky thuat, xung nhip, nhiet do, timing va tap lenh phan cung.
- Bieu do telemetry theo thoi gian thuc tren nen WPF va XAML voi WMI, Win32 API, CPUID va SMBIOS.
- Giam sat o cung: du lieu SMART, nhiet do, muc do hao mon SSD va toc do truy xuat.
- Xuat bao cao chan doan day du ve he dieu hanh, trinh dieu khien va phan cung sang dinh dang TXT va HTML.

Tai Setup.exe hoac goi Portable.zip tu muc Releases tren GitHub va khoi chay tren Windows 10/11 x64.

</div>

</details>

<details>
<summary><strong>Беларуская</strong></summary>

<div>

**Цэнтр апаратнага маніторынгу, глыбокай сістэмнай дыягностыкі і збору звестак пра камплектуючыя ПК пад Windows.**

- Глыбокі аналіз працэсара, аператыўнай памяці і відэакарты: характарыстыкі, частоты, тэмпературы, таймінгі і інструкцыі.
- Графікі тэлеметрыі ў рэальным часе на базе інтэрфейсу WPF і XAML.
- Маніторынг назапашвальнікаў: даныя SMART, тэмпература, працэнт зносу SSD і хуткасць працы.
- Экспарт поўных сістэмных справаздач аб канфігурацыі ПК і драйверах у фарматах TXT і HTML.

Спампуйце Setup.exe або партатыўны архіў Portable.zip з раздзела Releases на GitHub і запусціце праграму на Windows 10/11 x64.

</div>

</details>

<details>
<summary><strong>Русский</strong></summary>

<div>

**Центр аппаратного мониторинга, глубокой системной диагностики и телеметрии ПК в реальном времени для Windows.**

- Глубокий анализ CPU, ОЗУ и GPU: точные характеристики, частоты, температуры, тайминги и наборы инструкций.
- Графики телеметрии в реальном времени на базе WPF/XAML с опросом датчиков через WMI, Win32 API, CPUID и SMBIOS.
- Мониторинг накопителей: чтение атрибутов SMART, температуры, ресурса износа SSD и скоростных показателей.
- Экспорт подробных диагностических отчетов об ОС, драйверах и оборудовании в форматах TXT и HTML.

Скачайте Setup.exe или архив Portable.zip из раздела Releases на GitHub и запустите приложение на Windows 10/11 x64.

</div>

</details>

<details>
<summary><strong>Українська</strong></summary>

<div>

**Центр апаратного моніторингу, глибокої системної діагностики та телеметрії ПК у реальному часі для Windows.**

- Глибокий аналіз CPU, пам'яті та GPU: точні характеристики, частоти, температури, таймінги та апаратні інструкції.
- Графіки телеметрії в реальному часі на базі WPF і XAML через WMI, Win32 API, CPUID і SMBIOS.
- Моніторинг накопичувачів: показники SMART, температура, відсоток зносу SSD та швидкість роботи дисків.
- Експорт повних звітів про конфігурацію ОС, драйвери та комплектуючі у форматах TXT і HTML.

Завантажте Setup.exe або архів Portable.zip із розділу Releases на GitHub та запустіть програму на Windows 10/11 x64.

</div>

</details>

<details>
<summary><strong>اردو</strong></summary>

<div dir="rtl">

**Windows کے لیے ہارڈویئر مانیٹرنگ، گہری سسٹم تشخیص اور رئیل ٹائم ٹیلی میٹری کا مرکز۔**

- CPU، میموری اور GPU کا گہرا تجزیہ: تفصیلات، کلاک اسپیڈ، درجہ حرارت، ٹائمنگز اور ہارڈویئر انسٹرکشنز۔
- WMI، Win32 API اور CPUID/SMBIOS پارسر کے ساتھ WPF پر رئیل ٹائم ٹیلی میٹری گراف۔
- اسٹوریج مانیٹرنگ: SMART ڈیٹا، درجہ حرارت، SSD ویئر فیصد اور ڈرائیو اسپیڈ۔
- OS، ڈرائیورز اور ہارڈویئر کی مکمل تشخیضی رپورٹ TXT اور HTML فارمیٹ میں ایکسپورٹ کریں۔

GitHub Releases سے Setup.exe یا Portable.zip ڈاؤن لوڈ کریں اور Windows 10/11 x64 پر چلائیں۔

</div>

</details>

<details>
<summary><strong>العربية</strong></summary>

<div dir="rtl">

**مركز متكامل لمراقبة العتاد وتشخيص النظام وجمع بيانات المكونات في الوقت الفعلي لنظام Windows.**

- تحليل معمق للمعالج والذاكرة وبطاقة الرسوميات: الترددات ودرجات الحرارة والتوقيتات والتعليمات المدعومة.
- رسوم بيانية حية للقياس عن بعد في الوقت الفعلي عبر واجهة WPF.
- مراقبة الأقراص وبيانات SMART ودرجة الحرارة ونسبة تآكل أقراص SSD وسرعة الأداء.
- تصدير تقارير تشخيصية كاملة للنظام والأجهزة بصيغتي TXT و HTML.

قم بتنزيل ملف Setup.exe أو الأرشيف المحمول Portable.zip من قسم Releases على GitHub ثم شغل البرنامج على نظام Windows 10/11 x64.

</div>

</details>

<details>
<summary><strong>हिन्दी</strong></summary>

<div>

**Windows के लिए हार्डवेयर मॉनिटरिंग, गहन सिस्टम डायग्नोस्टिक्स और रीयल-टाइम टेलीमेट्री केंद्र।**

- CPU, मेमोरी और GPU का गहन विश्लेषण: स्पेसिफिकेशन, क्लॉक स्पीड, तापमान, टाइमिंग और हार्डवेयर निर्देश।
- WMI, Win32 API और CPUID/SMBIOS पार्सर के साथ WPF पर रीयल-टाइम टेलीमेट्री ग्राफ।
- स्टोरेज मॉनिटरिंग: SMART डेटा, तापमान, SSD वियर प्रतिशत और ड्राइव स्पीड की जानकारी।
- OS, ड्राइवर और सिस्टम कॉन्फ़िगरेशन की पूरी रिपोर्ट TXT और HTML फॉर्मेट में एक्सपोर्ट करें।

GitHub Releases से Setup.exe या Portable.zip डाउनलोड करें और Windows 10/11 x64 पर एप्लिकेशन चलाएं।

</div>

</details>

<details>
<summary><strong>বাংলা</strong></summary>

<div>

**Windows-এর জন্য হার্ডওয়্যার মনিটরিং, গভীর সিস্টেম ডায়াগনস্টিকস এবং রিয়েল-টাইম টেলিমেট্রি কেন্দ্র।**

- CPU, মেমরি এবং GPU-এর গভীর বিশ্লেষণ: স্পেসিফিকেশন, ফ্রিকোয়েন্সি, তাপমাত্রা, টাইমিং এবং হার্ডওয়্যার নির্দেশাবলি।
- WPF এবং XAML ইন্টারফেসে রিয়েল-টাইম টেলিমেট্রি গ্রাফের মাধ্যমে সিস্টেম পর্যবেক্ষণ।
- ড্রাইভ মনিটরিং: SMART ডেটা, তাপমাত্রা, SSD ক্ষয়ের শতাংশ এবং ডিস্কের গতি।
- OS, ড্রাইভার এবং হার্ডওয়্যার কনফিগারেশনের সম্পূর্ণ রিপোর্ট TXT এবং HTML ফরম্যাটে এক্সপোর্ট।

GitHub-এর Releases বিভাগ থেকে Setup.exe বা Portable.zip ডাউনলোড করে Windows 10/11 x64 সিস্টেমে চালু করুন।

</div>

</details>

<details>
<summary><strong>日本語</strong></summary>

<div>

**Windows向けのハードウェア監視、高精度システム診断、リアルタイムテレメトリ統合ツール。**

- CPU・メモリ・GPUの詳細解析: 仕様、動作クロック、温度、メモリタイミング、対応命令セットを表示。
- WPF/XAMLとWMI・Win32 API・CPUID/SMBIOSパーサによるリアルタイムテレメトリグラフ。
- ストレージ監視: SMART情報、温度、SSDの消耗度パーセンテージ、転送速度を計測。
- OS・ドライバ・ハードウェア構成の完全な診断レポートをTXTおよびHTML形式で出力。

GitHubのReleasesからSetup.exeまたはPortable.zipをダウンロードし、Windows 10/11 x64で起動してください。

</div>

</details>

<details>
<summary><strong>简体中文</strong></summary>

<div>

**面向 Windows 的硬件监控、深度系统诊断与实时组件遥测中心。**

- 深度解析 CPU、内存与显卡: 展示详细规格、实时频率、温度传感器、内存时序与硬件指令集。
- 基于 WPF 与 XAML 的实时遥测图表, 结合 WMI、Win32 API 及 CPUID/SMBIOS 解析器采集数据。
- 存储设备健康监测: 读取 SMART 参数、硬盘温度、SSD 损耗百分比与读写性能指标。
- 完整诊断报告导出: 将操作系统、驱动程序及硬件配置摘要导出为 TXT 与 HTML 格式。

从 GitHub Releases 下载 Setup.exe 安装包或 Portable.zip 便携压缩包, 在 Windows 10/11 x64 系统上直接运行。

</div>

</details>
