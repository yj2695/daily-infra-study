# Day 3: HTTP/HTTPS

공부한 날: 2027-01-02

## 개념 요약

### HTTP란?
브라우저와 서버가 요청과 응답을 주고받는 규칙. 요청과 응답 모두 **첫 줄 → 헤더 → 빈 줄 → 본문** 순서다.

- **무상태(stateless):** 이전 요청을 기억하지 않는다. 그래서 쿠키의 세션 ID나 토큰(JWT)을 요청마다 보내 누구인지 알린다.

### 메서드

| 메서드 | 용도 | 멱등성 |
|---|---|---|
| GET | 조회 | O |
| POST | 생성, 처리 | X (중복 생성될 수 있음) |
| PUT | 전체 수정 | O |
| PATCH | 일부 수정 | 보장 안 됨 |
| DELETE | 삭제 | O |

멱등성: 같은 요청을 여러 번 보내도 서버의 최종 상태가 같은 성질

### 상태 코드

| 범위 | 뜻 | 자주 보는 것 |
|---|---|---|
| 2xx | 성공 | `200` 성공, `201` 생성됨 |
| 3xx | 다른 곳으로 이동 | `301` 영구 이동, `302` 임시 이동 |
| 4xx | 요청이 잘못됨 | `400` 형식 오류, `401` 로그인 필요, `403` 권한 없음, `404` 없음 |
| 5xx | 서버 쪽 문제 | `500` 코드 오류, `502` 정상 응답을 못 받음, `503` 일시적으로 처리 불가, `504` 기다리다 시간 초과 |

### HTTPS = HTTP + TLS
HTTP는 80번, HTTPS는 443번 포트를 쓴다.

| TLS의 기능 | 막는 것 |
|---|---|
| 암호화 | 훔쳐보기 |
| 변조 확인 | 중간에 내용 바꾸기 |
| 인증서로 서버 신원 확인 | 가짜 서버 |

TLS handshake 과정
1. 서버가 인증서를 보낸다.
2. 브라우저가 믿을 수 있는 기관(CA)이 발급했는지, 도메인과 기간이 맞는지 확인한다.
3. 양쪽이 둘만 아는 암호 키를 만든다.
4. 그 키로 HTTP 내용을 암호화해서 주고받는다.

## 실습 결과

환경: Windows PowerShell

### 1. 접속 과정 보기

```powershell
curl.exe -v -o NUL https://www.naver.com
```

| 단계 | 결과에 나온 줄 |
|---|---|
| DNS | `Host www.naver.com:443 was resolved` |
| TCP | `Trying 223.130.192.248:443...` |
| TLS | `schannel`, `ALPN`으로 시작하는 줄 |
| HTTP | `> GET / HTTP/1.1` → `< HTTP/1.1 200 OK` |

- `>`는 내가 보낸 요청, `<`는 서버가 보낸 응답이다.
- 응답의 `Date`는 GMT 기준이라, 한국 시간은 9시간을 더해야 한다.

### 2. 리다이렉트

```powershell
curl.exe -I http://github.com
# HTTP/1.1 301 Moved Permanently
# Location: https://github.com/
```

암호화되지 않은 `http`로 접속하면 `https`로 다시 오라고 응답한다.

### 3. 404와 인증서 오류 비교

```powershell
curl.exe -I https://github.com/no-such-user-abcxyz/no-such-page
# HTTP/1.1 404 Not Found

curl.exe -v https://expired.badssl.com
# SEC_E_CERT_EXPIRED - 받은 인증서가 만료되었습니다.
```

- 404: HTTP 단계까지 성공했고, 서버가 "그 페이지는 없다"고 응답했다.
- 인증서 만료: TCP까지 성공하고 TLS에서 실패해서, HTTP 요청은 보내지도 않았다.

### 4. 단계별 시간 재기

```powershell
curl.exe -s -o NUL -w "DNS: %{time_namelookup}  TCP: %{time_connect}  TLS: %{time_appconnect}  Total: %{time_total}\n" https://www.naver.com
# DNS: 0.017402  TCP: 0.030670  TLS: 0.043745  Total: 0.121120
```

누적 시간이라 앞 단계를 빼서 계산한다.

| 단계 | 걸린 시간 |
|---|---|
| DNS | 약 17ms |
| TCP | 약 13ms |
| TLS | 약 13ms |
| 요청, 서버 처리, 다운로드 | 약 77ms |

## 주관식 퀴즈

### Q1. HTTP와 HTTPS의 차이는 무엇이고, HTTPS는 무엇을 막아주나요?

HTTP는 내용을 그대로 주고받고, HTTPS는 TLS를 적용해 암호화해서 주고받는다. HTTPS는 내용을 훔쳐보거나 중간에 바꾸는 것을 막고, 인증서로 접속한 서버가 진짜 그 도메인의 서버인지 확인해 가짜 서버를 막는다.

### Q2. Nginx 뒤에 Spring 서버가 있을 때, `502`와 `504`는 각각 어떤 상황이고 무엇부터 확인하나요?

`502`는 Nginx가 Spring에서 정상적인 응답을 받지 못한 상태다. Spring이 실행 중인지, Nginx에 설정한 주소와 포트가 맞는지 확인한다.

`504`는 Nginx가 Spring의 응답을 기다리다 시간이 초과된 상태다. 느린 쿼리, 외부 API 지연, 서버 과부하를 확인한다.

### Q3. 브라우저에 `https://www.naver.com`을 입력하면 무슨 일이 일어나나요?

1. **DNS:** 도메인 이름으로 IP 주소를 찾는다.
2. **TCP:** 그 IP의 443번 포트로 3-way handshake를 해서 연결한다.
3. **TLS:** 서버의 인증서를 확인하고 암호 키를 만든다.
4. **HTTP:** 암호화된 연결로 요청을 보내고 HTML을 응답으로 받는다. 브라우저가 HTML을 읽으며 CSS, JavaScript, 이미지를 추가로 받아 화면을 그린다.
