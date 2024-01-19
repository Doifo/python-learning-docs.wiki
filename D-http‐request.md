```py
import requests

header = {
  "User-Agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/120.0.0.0 Safari/537.36 Edg/120.0.0.0"
}

response = requests.get("https://movie.douban.com/top250", headers = header)

if response.ok:
  print(response.text)
else:
  print("request error")

```