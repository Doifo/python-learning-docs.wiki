```py
from bs4 import BeautifulSoup
import requests

def getResponseByUrl(url):
  header = {
    "User-Agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/120.0.0.0 Safari/537.36 Edg/120.0.0.0"
  }

  return requests.get(url, headers = header)


def handleDoubanMovies(htmlContent):
  soup = BeautifulSoup(content, "html.parser")
    
  allTitle = soup.findAll("div", attrs={"class": "hd"})
  
  for title in allTitle:
    a = title.find("a")
    strings = a.find("span")
    
    # title = ''
    # for i in strings:
    #   title += i.string
    print(strings.string)

for start_num in range(0, 250, 25):
  url = f"https://movie.douban.com/top250?start={start_num}"
  # print(url)
  response = getResponseByUrl(url)

  if response.ok:
    content = response.text
    handleDoubanMovies(content)
  else:
    print("request error")
  



```