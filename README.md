<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/logo/heimdall-horizontal.svg">
  <img src="assets/logo/heimdall-horizontal-black.svg" alt="Heimdall" width="420">
</picture>

# Heimdall — автономний акустичний моніторинг

**Почув звук → розпізнав → передав → показав на карті.**

Heimdall допомагає дізнатися, **який звук почув датчик і де стоїть цей датчик**. Маленький мікрофон слухає довкілля. Якщо модель упізнає, наприклад, звук дрона, двигуна або голос, датчик передає коротке повідомлення, а комп’ютер підсвічує датчик на карті. Модель працює на самому датчику без інтернету, і запис звуку радіоканалом не передається. Позначка на карті показує місце датчика; джерело звуку система не локалізує.

[Як це працює](#як-це-працює) · [Репозиторії](#репозиторії) · [Зібрати і запустити](#зібрати-і-запустити) · [Технічна архітектура](docs/ARCHITECTURE.md)

## Як це працює

![Польовий датчик передає події до шлюзу через LoRa. Пунктир показує запланований шлях через Starlink та інтернет до HeimdallRadar удома.](assets/diagrams/how-it-works.svg)

**Зараз** шлюз ESP32-C3 передає події до HeimdallRadar у локальній мережі. **У планах** підключити польовий шлюз до мережі термінала Starlink, щоб події надходили через інтернет на домашній ПК з HeimdallRadar. Сенсор і далі розпізнаватиме звук на місці та надсилатиме події шлюзу через LoRa.

Події йдуть напряму або через Mesh. Пакет **YamnetMesh v2** має **28 байтів** і займає близько **905 мс** в ефірі. Вузол чекає прямого ACK до **1100 мс** після передавання. Початковий `ttl = 6`, а `relay_path[5]` вміщує до п’яти ID ретрансляторів у порядку проходження. Радар позначає сенсори як `S<id>`, окремі ретранслятори як `M<id>` і показує заряд за значенням `battery_mv`, яке вузол вимірює через ADC1.

Орієнтир **2–4 км** стосується радіолінії між датчиком і шлюзом. Дальність залежить від місцевості та перешкод; максимальну дальність у [звіті випробувань](https://github.com/Sokolovskiy/HeimdallHub/blob/main/reports/stage-1-long-range.md) не вимірювали.

### Як виглядає карта HeimdallRadar

[![Анімація HeimdallRadar: на карті пульсують кола дрона, розмови й двигуна.](assets/screenshots/heimdall-radar-v2.gif)](assets/screenshots/heimdall-radar-v2.gif)

Червоне коло позначає **дрон**, синє — **розмову**, помаранчеве — **двигун або техніку**. Радіус кожного кола задано для відповідного класу, а центр позначає місце датчика. У журналі праворуч видно клас звуку, впевненість моделі у відсотках, назву та ID датчика.

<details>
<summary>Розгорнути блок-схему Mermaid для чинного режиму в локальній мережі</summary>

```mermaid
flowchart TD
    A["1 · Мікрофон INMP441 чує звук"] -->|I2S| B{"2 · Сенсор ESP32-S3: середнє за двома вікнами перевищило 65 %?"}
    B -->|Ні| A
    B -->|Так, для класу поза фоном| C["3 · Сенсор надсилає подію LoRa"]
    C -->|868,125 МГц| D["4 · Шлюз ESP32-C3"]
    D -.->|ACK| C
    D -->|Wi-Fi: HTTP і JSON| E["HeimdallRadar: сервер на ПК"]
    E -->|WebSocket| F["Карта: підсвічує датчик"]
    classDef mic fill:#a7f3d0,color:#10243a,stroke:#167365
    classDef ai fill:#ddd6fe,color:#10243a,stroke:#6250a0
    classDef radio fill:#fed7aa,color:#10243a,stroke:#9a5417
    classDef radar fill:#bae6fd,color:#10243a,stroke:#206585
    class A mic
    class B ai
    class C radio
    class D,E,F radar
```

</details>

[Відкрити блок-схему в Mermaid Live для масштабування][mermaid-live].

## Репозиторії

| Частина системи | Що робить | З чого почати |
| --- | --- | --- |
| 🎓 [**HeimdallStudio**](https://github.com/Sokolovskiy/HeimdallStudio) | Навчає модель на ПК і готує її для датчика. | [Збірка Studio для Windows](https://github.com/Sokolovskiy/HeimdallStudio/blob/main/scripts/build_exe.ps1) створює `YamnetEdgeStudio.exe`. |
| 📡 [**HeimdallFirmware**](https://github.com/Sokolovskiy/HeimdallFirmware) | Прошивка сенсора ESP32-S3, ретранслятора ESP32-S3 або ESP32-C3 і шлюзу ESP32-C3. | [Розпіновка, збірка й майстер прошивки](https://github.com/Sokolovskiy/HeimdallFirmware#readme). |
| 🗺️ [**HeimdallHub**](https://github.com/Sokolovskiy/HeimdallHub) | Сервер і настільна карта `HeimdallRadar.exe`. | [Збірка та запуск радара](https://github.com/Sokolovskiy/HeimdallHub#readme). |

## Зібрати і запустити

Потрібні ПК з Windows, ESP32-S3 N16R8, ESP32-C3 SuperMini, INMP441, два модулі Ebyte E22-900M22S, дві антени 868 МГц, а також USB-кабелі для прошивання плат. Для збірки прошивок відкрийте PowerShell із середовищем ESP-IDF 5.5.x. Сусідні репозиторії містять інструкції зі встановлення залежностей для настільних програм.

### 1. Навчіть модель

**Новий клас звуку можна додати в HeimdallStudio без написання коду.** Studio навчає аудіокласифікатор на основі YAMNet. Класом може бути, наприклад, звук насоса, якого модель ще не знає.

1. Відкрийте HeimdallStudio (у поточній збірці це `YamnetEdgeStudio.exe`). На вкладці **«Класи, Навчання та Експорт»** натисніть **«Створити клас»** і дайте йому назву.
2. Запишіть кілька різних прикладів нового звуку або підготуйте WAV-записи. Для наявних категорій можна взяти приклади з каталогу. Збережіть окремі записи звичайного довкілля у класі `background`, щоб модель навчилася відрізняти потрібний звук від фону.
3. Натисніть **«Навчати модель»** і перевірте результат наживо або на записах, яких модель ще не чула.
4. Натисніть **«Експортувати для MCU»**. Папка `export_edge` знадобиться для прошивання сенсора, а `labels.json` із каталогу моделі — для імпорту класів у HeimdallRadar.

Для першої перевірки зв’язку підійде модель, яка вже є в репозиторії прошивки.

### 2. Спаяйте та прошийте вузли

Знеструмте плати перед паянням. Використайте спільну землю та живлення 3,3 В для модулів. **Не вмикайте без антени:** шлюз теж передає радіосигнал, коли надсилає ACK. Схеми показують відповідність контактів за назвами; розташування контактів звірте з маркуванням своєї плати.

![Схема паяння сенсора: ESP32-S3, мікрофон INMP441 на I2S і E22-900M22S на SPI з антеною.](assets/diagrams/wiring-sensor.svg)

![Схема паяння шлюзу: ESP32-C3 SuperMini, E22-900M22S та антена 868 МГц.](assets/diagrams/wiring-gateway.svg)

У корені `HeimdallFirmware` синхронізуйте власну модель, якщо експортували її в кроці 1.

```powershell
.\scripts\sync_model.ps1 -Source 'C:\Projects\HeimdallStudio\export_edge'
```

Звідти запустіть спільний майстер `.\scripts\flash.ps1` і виберіть роль або передайте параметри явно. Майстер збирає і прошиває `sensor` на S3, `relay` на S3 або C3 і `gateway` на C3. Проєкт шлюзу розташовано в `HeimdallFirmware/gateway_c3/`.

```powershell
.\scripts\flash.ps1 -Role sensor -Board devkit -Radio m22s -Port COM42 -Id 42 -Heartbeat 60
.\scripts\flash.ps1 -Role relay -Board c3 -Radio m22s -Port COM43 -Id 43 -Heartbeat 60
.\scripts\flash.ps1 -Role gateway -Port COM44 -Heartbeat 60
```

Ретранслятор потрібен для маршруту з проміжними вузлами. Для ретранслятора на S3 виберіть `-Board devkit` або `-Board supermini` відповідно до плати. Підставте свої COM-порти та шлях до `export_edge`. Кожному сенсору й ретранслятору призначте унікальний ID від 1 до 65535.

### 3. Налаштуйте Wi-Fi з телефона

1. Підключіть телефон до мережі шлюзу **`Heimdall-Gateway-Setup`** і відкрийте [локальну сторінку `192.168.4.1`](http://192.168.4.1/).
2. Введіть назву (SSID) і пароль мережі, у якій працюватимуть шлюз та ПК. На ПК дізнайтеся його локальну IPv4-адресу (`ipconfig`) і введіть у формі URL `http://IP-АДРЕСА-ПК:8000/api/events`. Якщо в радарі задано `API_KEY`, введіть той самий ключ у формі шлюзу.
3. Збережіть налаштування. Якщо треба відкрити портал повторно, затисніть BOOT під час запуску застосунку на шлюзі.

### 4. Відкрийте HeimdallRadar.exe

Зберіть програму за інструкцією та запустіть `dist\HeimdallRadar\HeimdallRadar.exe`. За запитом брандмауера Windows дозвольте вхідні підключення в приватній мережі, яку використовує шлюз. [Інструкція HeimdallHub](https://github.com/Sokolovskiy/HeimdallHub#readme)

У налаштуваннях класів імпортуйте `labels.json` саме тієї моделі, яку записали в сенсор. Для вбудованої моделі звірте відповідність вручну: `1 = conversation` (розмова), `2 = drone` (дрон), `3 = engine` (двигун). Початковий каталог радара має інший порядок для дрона та розмови.

Перезапустіть датчик і дочекайтеся службового повідомлення `HEARTBEAT` у журналі. Виберіть датчик, задайте його координати, а тоді відтворіть поруч знайомий моделі звук. Подія `DETECTED` має з’явитися в журналі й підсвітити датчик на карті.

[Технічна архітектура](docs/ARCHITECTURE.md) · [Кольорова схема 28-байтного пакета](assets/diagrams/packet-structure.svg)

[mermaid-live]: https://mermaid.live/view#pako:eJx1k1FL21AYhv_Kx5HdJaNN2tTlwlHbim7TiRV20XhxzDmZwdSMmDJGI7Q6JrtxFxu9EMfYrnYZSsXS2gr7Bd_3j0aSrnSKN-Hk5Tzv-37ncNrM9oVkJnM8_719wIMQdqvWEQBAuWGxPPy5AbyiHo6og1P6iFOcwMbW5nahkAc6pzP6BniDfTrDkcX2QFVXog2tHsFq22JaSv_Ea5xQF6fUgVp9W9fUum4CdfGaOniNA5xkHjHgAPs4xdtk2U8ycYIx3uIQ8G62u49D-oxDHOMUjCI8eW6xk6zuapqN36kXQfk_6RfGOFIS9zF9ARzhGGPq0lniOk2Ds7mS6AgqDYvpD4qnTQbUTaPjpHDCDqhHF_DK3-EW28syK2nmsrGs5LUi4BV-pU8RVBsWK6Smv3FMF3gzO4mKPgeroD5VV6Jy5WUElbmkrkRvXHXNNWF9d3cbqAcv6q-3Iqg1LLYu3abgnrfDBQ_mJ9pPvmlfwB94OfevZWZyv-7bhzKMYK1hMbzEmDp0irEJeEe9dMQ-9f7d7ABjOqVzHKa3mxnZHj8-rkoHmq4Njut55hIvObrIKbbv-YG5lM9pBZ0rx2HgH0pzKW-UdKN4j-XuDBVCGI58BDW0Yo7n7qEBF64_ox0pSpw_Qj_jxUK-9JDmwYze59JwxCO0ljOKy4u1oZxMvCisAncX_ytZt0WpqtSUtSyUKawpgyZ3BTPbLDyQzeTdCenwlheyE4XxVujXPxzZzAyDllRY653goay6_G3Am5l48hdL34it
