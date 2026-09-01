Этот скриптт используется для извлечения данных из img файла:
```python
  #!/usr/bin/env python3
  
  import sys
  import os
  import gzip
  
  if len(sys.argv) < 2:
      print(f"Использование: python3 {sys.argv[0]} <файл.img>")
      sys.exit(1)
  
  IMG_FILE = sys.argv[1]
  OUTPUT_DIR = "extracted"
  os.makedirs(OUTPUT_DIR, exist_ok=True)
  
  # Читаем бинарный файл
  with open(IMG_FILE, "rb") as f:
      data = f.read()
  
  print(f"[+] Прочитано {len(data)} байт из '{IMG_FILE}'")
  
  # Ищем gzip-заголовки
  offsets = []
  idx = 0
  while True:
      idx = data.find(b'\x1f\x8b\x08', idx)
      if idx == -1:
          break
      offsets.append(idx)
      idx += 1
  
  print(f"[+] Найдено {len(offsets)} gzip-заголовков")
  
  for i, off in enumerate(offsets):
      print(f"\n[+] gzip #{i+1} на смещении 0x{off:08X} ({off})")
  
      # Пробуем разные длины чанков для распаковки
      # gzip сам знает где конец (по CRC), так что можно дать с запасом
      for chunk_size in [8192, 16384, 32768, 65536, len(data)-off]:
          chunk = data[off:off+chunk_size]
          try:
              decompressed = gzip.decompress(chunk)
  
              # Определяем имя файла из gzip-заголовка
              fname = f"archive_{i+1}_at_0x{off:04X}.bin"
              if len(chunk) > 10 and chunk[3] & 0x08:  # FNAME flag
                  null_pos = chunk.find(b'\x00', 10)
                  if null_pos != -1:
                      try:
                          fname = chunk[10:null_pos].decode("utf-8")
                      except:
                          pass
  
              out_path = os.path.join(OUTPUT_DIR, fname)
              with open(out_path, "wb") as f:
                  f.write(decompressed)
              print(f"    -> Распаковано: {out_path} ({len(decompressed)} байт)")
  
              if decompressed[:4] == b'PK\x03\x04':
                  print(f"    -> Это ZIP/ODT архив")
                  import zipfile
                  try:
                      zf = zipfile.ZipFile(out_path)
                      print(f"    -> Содержимое: {zf.namelist()}")
                  except:
                      pass
              else:
                  preview = decompressed[:200]
                  try:
                      text = preview.decode('utf-8')
                      print(f"    -> Текст: {text.strip()}")
                  except:
                      print(f"    -> Бинарные данные, первые 32 байта: {preview[:32].hex()}")
              break
  
          except gzip.BadGzipFile:
              continue
          except Exception as e:
              if chunk_size == len(data)-off:
                  print(f"    -> Не удалось распаковать: {e}")
              continue
  
  print(f"\n[Готово] Результаты в папке: {OUTPUT_DIR}/")
```

```
Краткая схема работы:
1. Проверить аргументы
2. Создать папку extracted/
3. Прочитать .img файл в память
4. Найти все сигнатуры 1F 8B 08 (gzip)
5. Для каждого найденного заголовка:
5.1. Перебрать размеры чанка (8KB, 16KB, 32KB, 64KB, до конца)
5.2. Попытаться распаковать как gzip
5.3. Извлечь имя файла из заголовка
5.4. Сохранить распакованные данные
5.5. Проанализировать содержимое (ZIP или текст/hex)
6. Вывести сообщение о завершении
```
