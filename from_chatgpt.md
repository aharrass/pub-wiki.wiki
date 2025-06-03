* question : short url algorithm python 

``` python
import string

# Characters used for Base62 encoding
BASE62 = string.digits + string.ascii_letters  # 0-9, a-z, A-Z

# Simulated database (in-memory dictionary)
url_map = {}
id_counter = 1  # Unique ID generator

def encode_base62(num):
    if num == 0:
        return BASE62[0]
    result = []
    base = len(BASE62)
    while num:
        num, rem = divmod(num, base)
        result.append(BASE62[rem])
    return ''.join(reversed(result))

def decode_base62(s):
    base = len(BASE62)
    num = 0
    for char in s:
        num = num * base + BASE62.index(char)
    return num

def shorten_url(long_url):
    global id_counter
    short_code = encode_base62(id_counter)
    url_map[short_code] = long_url
    id_counter += 1
    return f"http://short.url/{short_code}"

def expand_url(short_url):
    short_code = short_url.rsplit('/', 1)[-1]
    return url_map.get(short_code, "URL not found")

# Example usage
short = shorten_url("https://www.example.com")
print("Shortened:", short)

original = expand_url(short)
print("Original:", original)
```