Welcome to the ZhengxianLan.github.io wiki!
### nginx
- server_name _;
```
server_name _ ;  
```
Underdash means some non-existant name.
Instead, use 'listen 80 default;' for that virtual host server block. 
[ref](http://nginx.org/en/docs/http/request_processing.html)