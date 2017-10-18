### Application 실행하기

Crawler Application을 실행하기 위해서는 필수로 3가지 값을 파라메터로 전달해야 한다.
* 로그인ID
* 로그인PWD
* ServiceType : 데이터 적재시 해당 값을 그대로 컬럼값으로 활용하므로, 임의로 변경하면 안된다.
     * L : Live 방송
     * T : 데이터홈쇼핑

#### Live 크롤러 실행하기
``` shell
$ python CrawlerMain.py {사이트로그인ID} {사이트PWD} L
```

#### 데이터홈쇼핑 크롤러 실행하기
``` shell
$ python CrawlerMain.py {사이트로그인ID} {사이트PWD} T
```