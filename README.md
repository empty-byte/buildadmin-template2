**后台**

php版本 ≥ 8.3

``` text
http://localhost:1818/#/admin/login

admin / 111111
```

**前端开发**
``` js
cd web

npm run dev
```


**前端打包**
``` text
cd web

npm run build

把打包的web/dist目录上传到服务器 根目录/public目录下
```

**后端队列 - 入列**
``` php
  Queue::push(Test::class, [], 'default-sys');
```

**后端队列执行，记得走supervisor监听**
``` php
php think queue:work --queue=default-sys
```