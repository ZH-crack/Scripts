Данный скрипт использовался для решений CTF заданий Misk, на поиск нужных данных в больших архивах и директориях:
```python
  #!/usr/bin/env python3
  """
  CTF Misc Game Analyzer
  Универсальный сканер для поиска флагов в файлах игр/архивов
  """
  
  import os
  import re
  import sys
  import json
  import zipfile
  import tarfile
  import struct
  import binascii
  from pathlib import Path
  from collections import defaultdict
  
  # === КОНФИГУРАЦИЯ ===
  TARGET_DIR = sys.argv[1] if len(sys.argv) > 1 else "."
  FLAG_PATTERNS = [
      r'flag\{[^}]+\}',
      r'FLAG\{[^}]+\}',
      r'ctf\{[^}]+\}',
      r'CTF\{[^}]+\}',
      r'HTB\{[^}]+\}',
      r'picoCTF\{[^}]+\}',
      r'\{[^}]{5,50}\}',  # generic {something}
  ]
  SUSPICIOUS_EXTS = ['.txt', '.md', '.json', '.xml', '.yaml', '.yml', '.cfg', '.ini', '.log', '.dat', '.bin', '.save', '.db', '.sqlite']
  INTERESTING_STRINGS = ['password', 'secret', 'key', 'admin', 'hidden', 'easter', 'cheat', 'debug', 'flag', 'token']
  
  results = {
      'flags_found': [],
      'suspicious_files': [],
      'interesting_strings': [],
      'hidden_files': [],
      'large_files': [],
      'corrupted_extensions': [],
      'metadata': {}
  }
  
  def is_text_file(filepath, blocksize=512):
      """Определяет, является ли файл текстовым"""
      try:
          with open(filepath, 'rb') as f:
              block = f.read(blocksize)
          if b'\x00' in block:
              return False
          return True
      except:
          return False
  
  def extract_strings(filepath, min_len=4):
      """Извлекает printable strings из бинарного файла"""
      try:
          with open(filepath, 'rb') as f:
              data = f.read()
          strings = []
          current = []
          for byte in data:
              if 32 <= byte < 127:
                  current.append(chr(byte))
              else:
                  if len(current) >= min_len:
                      strings.append(''.join(current))
                  current = []
          if len(current) >= min_len:
              strings.append(''.join(current))
          return strings
      except Exception as e:
          return []
  
  def check_file(filepath):
      """Анализирует один файл"""
      rel_path = os.path.relpath(filepath, TARGET_DIR)
      size = os.path.getsize(filepath)
  
      # Скрытые файлы
      if os.path.basename(filepath).startswith('.'):
          results['hidden_files'].append(rel_path)
  
      # Очень большие файлы (возможно, стеганография)
      if size > 10 * 1024 * 1024:
          results['large_files'].append((rel_path, size))
  
      # Проверка "неправильных" расширений (magic bytes)
      check_magic_bytes(filepath, rel_path)
  
      # Читаем содержимое
      if is_text_file(filepath):
          try:
              with open(filepath, 'r', errors='ignore') as f:
                  content = f.read()
          except:
              return
      else:
          # Бинарный файл — извлекаем строки
          strings = extract_strings(filepath)
          content = '\n'.join(strings)
  
      # Ищем флаги
      for pattern in FLAG_PATTERNS:
          matches = re.findall(pattern, content, re.IGNORECASE)
          for match in matches:
              results['flags_found'].append({
                  'file': rel_path,
                  'flag': match,
                  'pattern': pattern
              })
  
      # Ищем интересные строки
      for keyword in INTERESTING_STRINGS:
          if keyword.lower() in content.lower():
              lines = [l for l in content.split('\n') if keyword.lower() in l.lower()]
              for line in lines[:3]:  # максимум 3 строки на файл
                  results['interesting_strings'].append({
                      'file': rel_path,
                      'keyword': keyword,
                      'line': line.strip()[:200]
                  })
  
  def check_magic_bytes(filepath, rel_path):
      """Проверяет, не переименован ли файл (например, картинка как .txt)"""
      magic_signatures = {
          b'\x89PNG': '.png',
          b'\xff\xd8\xff': '.jpg',
          b'GIF8': '.gif',
          b'PK\x03\x04': '.zip',
          b'Rar!': '.rar',
          b'\x1f\x8b\x08': '.gz',
          b'BM': '.bmp',
          b'%PDF': '.pdf',
          b'\x49\x44\x33': '.mp3',
          b'\x66\x74\x79\x70': '.mp4',
      }
      try:
          with open(filepath, 'rb') as f:
              header = f.read(16)
          actual_ext = Path(filepath).suffix.lower()
          for magic, real_ext in magic_signatures.items():
              if header.startswith(magic) and actual_ext != real_ext:
                  results['corrupted_extensions'].append({
                      'file': rel_path,
                      'claimed_ext': actual_ext,
                      'real_ext': real_ext
                  })
                  break
      except:
          pass
  
  def scan_directory(directory):
      """Рекурсивное сканирование"""
      for root, dirs, files in os.walk(directory):
          # Игнорируем системные директории
          dirs[:] = [d for d in dirs if not d.startswith('.') or d == '.git']
  
          for filename in files:
              filepath = os.path.join(root, filename)
              try:
                  check_file(filepath)
              except Exception as e:
                  print(f"[!] Ошибка при обработке {filepath}: {e}")
  
  def print_report():
      """Выводит отчёт"""
      print("=" * 60)
      print("         CTF MISC GAME ANALYZER - ОТЧЁТ")
      print("=" * 60)
  
      if results['flags_found']:
          print("\nФЛАГИ НАЙДЕНЫ:")
          for item in results['flags_found']:
              print(f"   [{item['file']}]")
              print(f"   >>> {item['flag']} <<<\n")
      else:
          print("\nФлаги по стандартным паттернам не найдены")
  
      if results['corrupted_extensions']:
          print("\nПЕРЕИМЕНОВАННЫЕ ФАЙЛЫ (возможно, стеганография):")
          for item in results['corrupted_extensions']:
              print(f"   {item['file']} — на самом деле {item['real_ext']}")
  
      if results['hidden_files']:
          print("\nСКРЫТЫЕ ФАЙЛЫ:")
          for f in results['hidden_files']:
              print(f"   {f}")
  
      if results['interesting_strings']:
          print("\nИНТЕРЕСНЫЕ СТРОКИ:")
          seen = set()
          for item in results['interesting_strings']:
              key = (item['file'], item['line'])
              if key not in seen:
                  print(f"   [{item['file']} | keyword: {item['keyword']}]")
                  print(f"   {item['line']}\n")
                  seen.add(key)
  
      if results['large_files']:
          print("\nБОЛЬШИЕ ФАЙЛЫ (>10MB, проверь на стеганографию):")
          for f, size in results['large_files']:
              print(f"   {f} ({size/1024/1024:.1f} MB)")
  
      print("\n" + "=" * 60)
      print("Совет: если флаг не найден, попробуй:")
      print("  1. binwalk -e <file>  — извлечь вложенные архивы")
      print("  2. steghide extract -sf <image>  — проверить картинки")
      print("  3. zsteg <png>  — LSB стеганография")
      print("  4. strings <file> | grep -i flag")
      print("  5. Проверить .git папку на наличие удалённых коммитов")
      print("=" * 60)
  
  if __name__ == "__main__":
      if not os.path.exists(TARGET_DIR):
          print(f"Папка {TARGET_DIR} не существует!")
          sys.exit(1)
  
      print(f"[*] Сканирование: {os.path.abspath(TARGET_DIR)}")
      scan_directory(TARGET_DIR)
      print_report()
```

```plain
  Краткий алгоритм:
  1. Обойти все файлы
  2. Определить текстовый/бинарный
  3. Извлечь строки из бинарников
  4. Искать флаги по regexp
  5. Искать ключевые слова
  6. Проверить заголовки и расширения
  7. Запомнить скрытые и большие файлы
  8. Вывести отчёт с рекомендациями
```
