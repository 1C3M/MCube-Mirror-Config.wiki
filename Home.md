Welcome to the MCube-Mirror-Config wiki!

기본 상식
ssh로 접속하여 vnc로 작업하고 있다면
```
export DISPLAY=:0.0
```
을 실행하여 vnc display와 ssh terminal의 display를 동일하게 해줄것 (`:0.0`은 라즈베리파이 기본 디스플레이를 지칭) 
기본 config 파일 설정법
git clone 한 상태의 magic mirror 에서 설정해야할 것
1. config.js 에서 config 변수에 configuration 정보가 있다. 이 때 module 정보를 수정하려면 modules list를 수정해주면 된다.
2. lanugage 값을 "en" 에서 "ko"로 전환한다.
3. modules를 alert, clock만 남기고 지우고, clock의 position을 top_right로 수정한다.

전체 config.js파일을 아래에 기재한다.
```
var config = {
        address: "localhost", 
        port: 8080,
        ipWhitelist: ["127.0.0.1", "::ffff:127.0.0.1", "::1"],
        language: "ko",
        timeFormat: 24,
        units: "metric",

        modules: [
                {
                        module: "alert",
                },
                {
                        module: "clock",
                        position: "top_right"
                },
        ]

};

/*************** DO NOT EDIT THE LINE BELOW ***************/
if (typeof module !== "undefined") {module.exports = config;}
```

이후 수정되면 바로 wiki에 적용한다.