Этот скрипт нужен поиска всех портов подключения TCP, преимущественно для IP, сервисы которого постоянно то падают, то поднимаются:
```python
  import socket
  import threading
  import time
  from datetime import datetime
  
  TARGET = "111.88.248.101"
  FOUND = set()
  LOCK = threading.Lock()
  
  def scan(port):
      try:
          s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
          s.settimeout(1.5)
          if s.connect_ex((TARGET, port)) == 0:
              with LOCK:
                  if port not in FOUND:
                      FOUND.add(port)
                      try:
                          banner = s.recv(1024).decode(errors='ignore').strip()
                      except:
                          banner = "(no banner)"
                      print(f"[{datetime.now():%H:%M:%S}] NEW: {port} | {banner[:100]}")
          s.close()
      except:
          pass
  
  def scan_all():
      threads = []
      for p in range(1, 65536):
          t = threading.Thread(target=scan, args=(p,))
          t.start()
          threads.append(t)
          if len(threads) >= 400:
              for t in threads: t.join()
              threads = []
      for t in threads: t.join()
  
  print("[*] MOLE hunter started...")
  while True:
      scan_all()
      print(f"[*] Found so far: {sorted(FOUND)}")
      time.sleep(3)
```
