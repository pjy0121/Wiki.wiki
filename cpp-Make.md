[참고 블로그](https://www.tuwlab.com/ece/27193)

```bash
./configure
make
sudo make install
```

위 세 줄로 Makefile 안에 있는 내용 빌드 가능<br>
(1) 아주 많은 파일들에 대한 컴파일, 링크 과정을 연속적으로 수행 가능<br>
(2) 자주 사용되는 빌드 규칙(built-in Rule)들은 기술하지 않아도 내부적으로 처리해줌<br>
(3) incremental build(변경된 소스코드에 의존성이 있는 대상들만 rebuild)<br>

>
    <Target>: <Dependencies>
        <Recipe>

    Target : 빌드 대상의 이름. 통상적으로 이 Rule에서 최종적으로 생성해내는 파일명
    Dependencies : 빌드 대상이 의존하는 Target이나 파일 목록. 여기에 나열된 대상들을 먼저 만들고 나서 빌드 대상을 생성
    Recipe : 빌드 대상을 생성하는 명령. 각 줄 시작에 반드시 indent가 있어야 함