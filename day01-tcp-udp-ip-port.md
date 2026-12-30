# Day 1: TCP/UDP, IP, 포트

공부한 날: 2026-12-30

## 개념 요약

### IP와 포트
- **IP 주소:** 네트워크에서 어느 컴퓨터인지 찾는 주소
- **포트:** 그 컴퓨터 안에서 어느 프로그램인지 구분하는 번호 (0~65535)
- **사설 IP:** 내부 네트워크에서만 쓰는 주소. `10.x.x.x`, `172.16~31.x.x`, `192.168.x.x`

### TCP와 UDP

| | TCP | UDP |
|---|---|---|
| 연결 | 먼저 연결하고 보냄 | 연결 없이 바로 보냄 |
| 유실되면 | 다시 보냄 | 다시 보내지 않음 |
| 순서 | 보장 | 보장 안 함 |
| 예 | 웹(HTTP/1.1, HTTP/2), DB, SSH | DNS 조회, 실시간 통화, 게임 |

### 3-way handshake
1. 클라이언트 → 서버: `SYN`
2. 서버 → 클라이언트: `SYN + ACK`
3. 클라이언트 → 서버: `ACK`

세 번인 이유: 양쪽 모두 자기가 보낸 것이 상대에게 도착하는지 확인해야 하기 때문이다.

### 외울 포트

| 포트 | 용도 |
|---|---|
| 22 | SSH, SFTP |
| 53 | DNS |
| 80 / 443 | HTTP / HTTPS |
| 3306 | MySQL |
| 6379 | Redis |
| 8080 | Spring Boot(Tomcat) 기본 포트 |

## 실습 결과

환경: Windows PowerShell

### 1. refused와 timeout 비교

```powershell
curl.exe -v http://127.0.0.1:9999
# Failed to connect to 127.0.0.1:9999 after 2 ms (Connection refused)

curl.exe -v --connect-timeout 5 http://10.255.255.1
# Connection timed out after 5007 milliseconds
```

- refused는 거절 응답이 바로 와서 2ms 만에 끝났다.
- timeout은 응답이 없어서 정해둔 5초를 다 기다렸다.

### 2. 포트를 열고 연결하기

```powershell
# 첫 번째 창: 서버
$server = [System.Net.Sockets.TcpListener]::new([System.Net.IPAddress]::Loopback, 9999)
$server.Start()

# 두 번째 창: 클라이언트
$client = [System.Net.Sockets.TcpClient]::new("127.0.0.1", 9999)
netstat -ano | findstr :9999
```

```
TCP    127.0.0.1:2189    127.0.0.1:9999    ESTABLISHED    17596
TCP    127.0.0.1:9999    0.0.0.0:0         LISTENING      9752
TCP    127.0.0.1:9999    127.0.0.1:2189    ESTABLISHED    9752
```

- 클라이언트와 서버가 같은 컴퓨터에 있어서, 연결 하나가 양쪽 입장에서 한 줄씩 보인다.
- `2189`는 운영체제가 클라이언트에 자동으로 골라준 임시 포트다.
- 연결된 뒤에도 `LISTENING`이 남아 있어 다음 연결을 받을 수 있다.

## 장애 구분: refused와 timeout

| | Connection refused | Connection timed out |
|---|---|---|
| 상황 | 거절 응답이 바로 옴 | 응답이 아예 없음 |
| 흔한 원인 | 서버는 켜져 있지만 그 포트에서 듣는 프로그램이 없음 | 방화벽 차단, 잘못된 IP, 서버 꺼짐 |
| 먼저 확인할 것 | 프로그램 실행 여부, 포트 번호 | IP, 방화벽·보안 그룹, 서버 전원 |

## 주관식 퀴즈

### Q1. TCP와 UDP의 차이는 무엇이고, 각각 어디에 쓰나요?

TCP는 먼저 연결을 맺고 통신하며, 유실된 데이터를 다시 보내고 순서를 보장한다. 그래서 웹이나 DB처럼 데이터가 정확히 도착해야 하는 곳에 쓴다.

UDP는 연결 없이 바로 보내고 재전송과 순서를 보장하지 않는 대신, 빠르고 가볍다. 그래서 DNS 조회나 실시간 통화처럼 속도가 중요한 곳에 쓴다.

### Q2. 3-way handshake 과정을 설명하고, 왜 두 번이 아니라 세 번인지 말해보세요.

클라이언트가 `SYN`으로 연결을 요청하면, 서버가 `SYN + ACK`로 수락하고, 클라이언트가 `ACK`로 응답을 받았다고 알린다.

세 번인 이유는 양쪽 모두 자기가 보낸 것이 상대에게 도착하는지 확인해야 하기 때문이다. 두 번으로 끝나면 서버는 자기 응답이 클라이언트에 도착했는지 알 수 없다.

### Q3. DB 접속 중 `Connection timed out`이 났습니다. `Connection refused`와 무엇이 다르고, 각각 무엇부터 확인하나요?

`Connection timed out`은 응답이 아예 없는 상태다. IP가 맞는지, 방화벽이나 보안 그룹이 막고 있는지, 서버가 켜져 있는지 확인한다.

`Connection refused`는 서버까지 도착했지만 거절 응답이 온 상태다. 보통 그 포트에서 듣는 프로그램이 없다는 뜻이므로, DB가 실행 중인지와 포트 번호가 맞는지 확인한다.
