# autoFlask (Русский)

Нажимает клавиши зелий (1 / 2) в Path of Exile 2, когда HP или MP опускается ниже заданного порога.


### Что делает
- Читает HP и MP из памяти игры; OCR используется как fallback.
- Когда HP или MP падает ниже порога - нажимает нужную клавишу зелья.
- Работает на активном мониторе, при любом разрешении.

### Как запускать
1. Скачай `autoFlask_v3.3.2.exe` с диска F (папка `autoFlask`) или из Release `v3.3.2` на GitHub.
2. Запусти файл двойным кликом. Для чтения HP/MP из памяти запусти от администратора: ПКМ по exe → «Запуск от имени администратора».
3. Если память недоступна, программа сама использует OCR-fallback.
4. Задай порог (%) и клавишу (1 или 2) для HP и для MP, затем нажми **START**.
5. **F8** - аварийный выключатель (останавливает всё).

### Настройки
- **Threshold** - при каком % срабатывает зелье.
- **Key** - какую клавишу нажимать (1 или 2).
- **Check interval** - как часто проверяется экран (секунды). Меньше = быстрее реакция, больше нагрузка на CPU.
- **Confirm reads** - сколько раз подряд должно быть замечено низкое значение перед нажатием. 1 = мгновенно.
- **Cooldown** - минимальная пауза между нажатиями зелья (секунды). 0 = без паузы.
- **Debug view** - открывает окно, показывающее что программа видит на экране.
- **File menu** - сохранение / загрузка настроек.

### Примечания
- При недоступной памяти OCR-fallback во время загрузочных экранов паузится; чтение из памяти работает независимо от OCR.
- Если HP или MP выше максимума (переполнение) - зелье не тратится.
- Настройки сохраняются в `config.json` рядом с программой.

---

# autoFlask (English)

Presses your flask keys (1 / 2) in Path of Exile 2 when HP or MP drops below a threshold you set.



### What it does
- Reads HP and MP from the game memory; OCR is used as a fallback.
- When HP or MP falls below your threshold, it presses the matching flask key.
- Works on the active monitor, any resolution.

### How to run
1. Download `autoFlask_v3.3.2.exe` from drive F (`autoFlask` folder) or from the `v3.3.2` Release on GitHub.
2. Run the file by double-clicking. To read HP/MP from memory, run as administrator: right-click the exe → “Run as administrator”.
3. If memory is unavailable, the program automatically uses the OCR fallback.
4. Set the threshold (%) and key (1 or 2) for HP and for MP, then press **START**.
5. **F8** toggles the kill-switch (pauses everything).

### Settings
- **Threshold** - at what % the flask fires.
- **Key** - which key to press (1 or 2).
- **Check interval** - how often the screen is checked (seconds). Lower = faster reaction, higher CPU.
- **Confirm reads** - how many times in a row it must see the low value before pressing. 1 = instant.
- **Cooldown** - minimum pause between flask presses (seconds). 0 = no pause.
- **Debug view** - opens a window showing what the program sees on screen.
- **File menu** - save / load your settings.

### Notes
- If memory reading is unavailable, the OCR fallback pauses during loading screens; memory reading works independently of OCR.
- If HP or MP goes above its maximum (overflow), the flask is not wasted.
- Settings are saved to `config.json` next to the program.
