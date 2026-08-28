Это скрипт для поиска максимального количества одновременных последовательных подключений к разным портам одного IP(Было использовано в rootflag.ru):
```python
  import socket
  import time
  import threading
  
  TARGET = "111.88.248.101"
  PORTS = [17865, 11943, 21345, 28934, 28935]
  ROUNDS = 10
  
  def test_sequential(port, max_attempts=50, timeout=3):
      """Сколько последовательных подключений выдерживает порт"""
      count = 0
      for i in range(max_attempts):
          try:
              s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
              s.settimeout(timeout)
              s.connect((TARGET, port))
              # Пробуем прочитать данные
              data = s.recv(1024)
              s.close()
              count += 1
              time.sleep(0.1)  # небольшая пауза между подключениями
          except Exception as e:
              # Порт упал или перестал отвечать
              break
      return count
  
  def test_concurrent(port, max_threads=10, timeout=3):
      """Сколько одновременных подключений выдерживает порт"""
      results = []
      def connect():
          try:
              s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
              s.settimeout(timeout)
              s.connect((TARGET, port))
              s.recv(1024)
              results.append(1)
              time.sleep(0.5)  # держим соединение
              s.close()
          except:
              pass
      
      threads = []
      for _ in range(max_threads):
          t = threading.Thread(target=connect)
          t.start()
          threads.append(t)
      
      for t in threads:
          t.join(timeout + 2)
      
      return len(results)
  
  # Многокруговой тест
  seq_max = {p: 0 for p in PORTS}
  con_max = {p: 0 for p in PORTS}
  
  for r in range(1, ROUNDS + 1):
      print(f"\n=== ROUND {r} ===")
      for port in PORTS:
          seq = test_sequential(port)
          con = test_concurrent(port)
          
          if seq > seq_max[port]:
              seq_max[port] = seq
          if con > con_max[port]:
              con_max[port] = con
              
          print(f"Port {port}: sequential={seq} (max={seq_max[port]}), concurrent={con} (max={con_max[port]})")
      
      time.sleep(2)  # пауза между раундами
  
  print(f"\n{'='*50}")
  print("FINAL RESULTS:")
  print(f"Sequential max: {seq_max}")
  print(f"Concurrent max: {con_max}")
  print(f"Sequential answer: {''.join(map(str, [seq_max[p] for p in PORTS]))}")
  print(f"Concurrent answer: {''.join(map(str, [con_max[p] for p in PORTS]))}")
```
