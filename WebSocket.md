# WebSocket 개요
## WebSocket이란?
WebSocket은 웹 클라이언트(브라우저 등)와 서버 간의 지속적인 양방향 통신을 가능하게 해주는 통신 프로토콜임. HTML5에서 표준으로 채택되었으며, 기본적으로 하나의 TCP 연결을 사용하여 양방향 데이터 스트림을 생성함. 이를 통해 클라이언트와 서버가 실시간으로 데이터를 주고받을 수 있는 통신 환경을 제공함.

기존의 웹 통신은 주로 HTTP를 기반으로 하며, 클라이언트가 요청을 보내야만 서버가 응답을 보내는 구조였음. 하지만 WebSocket은 초기 연결 시 한 번만 HTTP 핸드셰이크를 진행한 후, 연결이 유지되는 동안 클라이언트와 서버가 자유롭게 메시지를 주고받을 수 있음. 이를 통해 실시간성이 필요한 다양한 서비스(예: 채팅, 게임, 주식 시세 전송 등)에서 효과적으로 사용될 수 있음.

## 기존 HTTP 통신 방식과의 차이
기존의 HTTP는 요청/응답 기반의 단방향 통신 구조임. 즉, 클라이언트가 요청(Request)을 보내야만 서버가 응답(Response)을 줄 수 있음. 서버는 클라이언트의 요청 없이는 데이터를 보낼 수 없으며, 이는 실시간 데이터 송수신이 필요한 서비스에는 부적합함.

이를 보완하기 위해 Long Polling, AJAX, SSE(Server-Sent Events)와 같은 다양한 기법이 사용되었지만, 이들은 모두 HTTP 기반이므로 오버헤드가 크고, 실시간성이 부족하거나 비효율적인 연결 유지 방식을 가짐.

WebSocket은 이러한 한계를 극복하기 위해 만들어졌으며, 다음과 같은 차이점이 있음:

* 연결 유지: WebSocket은 초기 연결 이후 지속적으로 TCP 연결을 유지함. HTTP는 요청마다 새로 연결을 생성하거나 재사용함.

양방향 통신: WebSocket은 클라이언트와 서버가 서로 자유롭게 데이터를 보낼 수 있음. HTTP는 클라이언트가 요청해야만 서버가 응답할 수 있음.

* 낮은 오버헤드: WebSocket은 처음만 HTTP를 사용하고, 이후에는 헤더 없이 가볍게 통신함. HTTP는 매 요청마다 헤더 포함.

* 실시간성: WebSocket은 거의 실시간에 가까운 데이터 전송이 가능함. HTTP 기반 기법은 지연(latency)이 발생하기 쉬움.


# WebSocket 동작 원리
## 초기 연결 과정 (Handshake)
WebSocket은 통신을 시작할 때 처음에는 HTTP 프로토콜을 이용한 핸드셰이크(Handshake) 과정을 거침. 이 과정을 통해 클라이언트는 서버에게 WebSocket으로의 프로토콜 업그레이드를 요청하고, 서버가 이를 승인하면 양쪽 간의 지속적인 연결이 성립됨.

클라이언트는 다음과 같은 형태의 HTTP 요청을 보냄:
```
GET /chat HTTP/1.1
Host: example.com
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==
Sec-WebSocket-Version: 13
```
이 요청에는 `Upgrade: websocket`, `Connection: Upgrade`, `Sec-WebSocket-Key` 등의 필드가 포함되어 있어 WebSocket 연결을 원하는 의도를 전달함. 서버는 다음과 같은 형태로 응답함:
```
HTTP/1.1 101 Switching Protocols
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Accept: s3pPLMBiTxaQ9kYGzzhZRbK+xOo=
```
응답 코드 `101 Switching Protocols`는 클라이언트의 요청을 수락하고, HTTP에서 WebSocket으로 프로토콜을 변경하겠다는 의미임. 이후 연결은 더 이상 HTTP가 아닌 WebSocket 프로토콜을 사용하게 됨.

## HTTP → WebSocket 프로토콜 업그레이드
WebSocket은 기본적으로 HTTP 프로토콜을 기반으로 시작하지만, 연결이 성립된 후에는 완전히 별도의 프로토콜로 전환됨.

### 업그레이드 절차

1. 클라이언트가 HTTP 기반으로 WebSocket 요청을 보냄 (Upgrade 요청 포함).

2. 서버가 해당 요청을 확인하고 업그레이드를 수락함.

3. 클라이언트와 서버는 Sec-WebSocket-Key와 Sec-WebSocket-Accept 값을 통해 서로를 검증함.

4. 검증이 완료되면 연결이 성립되고, 이후부터는 WebSocket 전용 데이터 프레임을 사용하여 통신함.

이제 WebSocket은 기존의 HTTP 포트를 그대로 사용하며, 양방향 통신 채널을 오픈

## 연결 유지 및 종료
WebSocket은 연결이 수동으로 종료되거나 오류가 발생하기 전까지 계속 유지됨. 이 연결은 클라이언트와 서버 중 어느 쪽에서든 종료할 수 있음. 크게 두 가지 방법이 있음.

* Ping/Pong 프레임: 연결이 유효한지를 확인하기 위해 주기적으로 전송됨. 클라이언트 또는 서버가 Ping 프레임을 보내면 상대방은 Pong 프레임으로 응답함.

* Close 프레임: 어느 한쪽이 연결 종료를 원할 경우 Close 프레임을 전송함. 상대방은 이 프레임을 수신한 후 적절한 응답을 보내고 연결을 종료함.

## 텍스트 / 바이너리 프레임
WebSocket은 데이터를 전송할 때 **프레임(Frame)**이라는 단위를 사용함. 클라이언트와 서버는 이 프레임을 통해 메시지를 주고받으며, 텍스트(text) 또는 바이너리(binary) 형식으로 전송이 가능함.

* 텍스트 프레임: UTF-8 형식의 문자열 데이터를 전송함. 채팅 메시지나 JSON 데이터 등에 사용

* 바이너리 프레임: 이진 데이터를 전송함. 이미지, 오디오, 영상 등의 전송에 사용

### 텍스트 프레임과 바이너리 프레임의 정확한 차이
메시지 자체는 텍스트도 바이너리로 표현되기에 별로 차이 없지만, 클라이언트에서 해석을 지시하는 지시자의 역할 정도로 이해하면 될 것 같습니다. WebSocket에서는 UTF-8을 인코딩하기에, UTF-8 인코딩을 사용하는 텍스트의 표준을 정의한 일종의 표준으로 그렇게 정해놓은 것.


# WebSocket 헤더 구조
# WebSocket 헤더 구조

---

## 요청 헤더 (Client → Server)

WebSocket 연결은 초기 단계에서 HTTP 요청을 사용하며, 이 요청에는 WebSocket 업그레이드를 위한 특별한 헤더가 포함됨.

### 예시:
```
GET /chat HTTP/1.1 Host: example.com:80 Upgrade: websocket Connection: Upgrade Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ== Sec-WebSocket-Version: 13 Origin: http://example.com
```

### 주요 필드 설명:

- `Upgrade: websocket`  
  → 클라이언트가 WebSocket으로 프로토콜 업그레이드를 요청함.

- `Connection: Upgrade`  
  → 현재 요청에서 Upgrade 헤더를 적용하겠다는 의미.

- `Sec-WebSocket-Key`  
  → 클라이언트가 임의로 생성한 Base64 인코딩된 값. 서버는 이 값을 기반으로 응답을 생성함.

- `Sec-WebSocket-Version`  
  → 지원하는 WebSocket 프로토콜 버전. 대부분의 브라우저는 `13`을 사용함.

- `Origin`  
  → 요청을 보낸 웹 페이지의 출처 정보. 보안상의 이유로 사용됨.

---

## 응답 헤더 (Server → Client)

서버는 클라이언트의 요청을 확인하고, WebSocket 연결을 수락할 경우 `101 Switching Protocols` 상태 코드를 포함한 응답을 보냄.

### 예시:
```
HTTP/1.1 101 Switching Protocols Upgrade: websocket Connection: Upgrade Sec-WebSocket-Accept: s3pPLMBiTxaQ9kYGzzhZRbK+xOo=
```

### 주요 필드 설명:

- `101 Switching Protocols`  
  → 서버가 프로토콜 업그레이드를 승인했음을 나타내는 상태 코드.

- `Upgrade: websocket`  
  → WebSocket 프로토콜로의 전환을 승인함.

- `Connection: Upgrade`  
  → Upgrade 헤더 적용 승인.

- `Sec-WebSocket-Accept`  
  → 서버가 `Sec-WebSocket-Key` 값을 기반으로 생성한 응답 키.  
    클라이언트는 이를 통해 서버 응답이 유효한지 검증할 수 있음.  
    구체적으로는 `Sec-WebSocket-Key + magic string` 값을 SHA-1 해시 후 Base64 인코딩한 값임.

---

## 참고: Sec-WebSocket-Accept 생성 과정

클라이언트가 보낸 `Sec-WebSocket-Key` 값에 다음의 Magic String을 붙임:

258EAFA5-E914-47DA-95CA-C5AB0DC85B11

예:
```  
Base64Encode(SHA1("dGhlIHNhbXBsZSBub25jZQ==258EAFA5-E914-47DA-95CA-C5AB0DC85B11"))
```

이 값을 `Sec-WebSocket-Accept` 필드로 응답에 포함함. 이 과정을 통해 클라이언트는 해당 서버가 WebSocket 프로토콜을 정확히 지원하는지 확인할 수 있음.

---

## 보안과 인증

WebSocket은 기본적으로 TCP 위에서 작동하기 때문에, 보안이 적용되지 않으면 데이터가 암호화되지 않은 채 전송될 수 있음. 이를 방지하기 위해 WebSocket은 HTTPS와 유사한 **보안 버전인 WSS (WebSocket Secure)**를 제공함. WSS는 TLS(또는 SSL)를 기반으로 하며, `wss://`로 시작하는 URL을 통해 연결함.

### WSS (WebSocket Secure)

- `ws://`는 일반 WebSocket 연결이고, `wss://`는 TLS가 적용된 보안 WebSocket 연결임.
- HTTPS와 동일한 방식으로 암호화되기 때문에 **중간자 공격(Man-in-the-Middle)**, **패킷 스니핑**, **데이터 위·변조** 등의 위협으로부터 데이터를 보호할 수 있음.
- 일반적으로 로그인 세션, 금융 데이터, 개인정보 등 민감한 데이터를 다루는 경우에는 반드시 WSS를 사용해야 함.

### 인증 방식

wss로 연결했다고 바로 소켓이 열리는 것은 아니고, 최초로 HTTP 핸드셰이크 시 인증 헤더를 포함하는 방식을 많이 사용한다. WebSocket 연결 전에는 HTTP 요청을 사용하므로 이때 `Authorization` 헤더를 통해 토큰을 보낼 수 있다. 과정은 다음과 같음

1. 로그인 요청 (HTTP POST)

2. 서버가 인증 후 토큰 발급 (대표적으로 JWT)

3. 클라이언트가 토큰을 저장 (localStorage 등)

4. WebSocket 연결 시 토큰 함께 전

- 예시:
```
GET /ws HTTP/1.1 
  Host: example.com 
  Upgrade: websocket 
  Connection: Upgrade 
  Authorization: Bearer {access_token}
```
/ws 경로에 HTTP GET 요청을 보내기


---

### 주의사항 및 보안 권장사항

- WSS를 기본으로 사용하고, 서버 측에서도 TLS 인증서를 적용하여 암호화된 통신을 강제할 것.
- 인증 토큰은 URL이 아닌 **헤더나 메시지 본문**으로 전달하는 것을 권장함.
- WebSocket 연결이 장시간 유지되므로, 서버 측에서 **타임아웃**, **Ping/Pong 메시지**, **비정상 접근 차단 로직** 등을 함께 구현해야 함.
- 인증이 완료되지 않은 상태에서 중요한 데이터를 주고받지 않도록 클라이언트/서버 모두에서 인증 확인 절차를 두는 것이 바람직함.

---

결론적으로 WebSocket은 HTTP처럼 요청마다 인증 정보를 포함할 수 없기 때문에 **초기 연결 시의 인증 처리 방식이 매우 중요하며**, 연결 이후에도 **보안 유지, 타임아웃 설정, Ping/Pong 처리 등 세심한 관리가 필요함**. 특히 민감한 데이터를 다룬다면 WSS를 통해 반드시 암호화된 통신을 구성해야 함.


## 