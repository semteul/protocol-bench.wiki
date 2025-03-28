# 1. WebRTC란 무엇인가?
WebRTC(Web Real-Time Communication)는 웹 애플리케이션과 사이트가 별도의 플러그인 없이 실시간 통신(Real-Time Communication)을 가능하게 하는 오픈 소스 프로젝트이자 표준이다. W3C(World Wide Web Consortium)와 IETF(Internet Engineering Task Force)에서 표준화가 진행되고 있으며, 주로 브라우저 간의 오디오, 비디오, 데이터의 직접적인 전송을 목적으로 한다.

WebRTC는 Google이 2011년에 오픈 소스로 공개한 이후 Firefox, Chrome, Safari, Edge 등의 주요 브라우저에 기본적으로 탑재되었으며, 플러그인이나 외부 소프트웨어 설치 없이 실시간 미디어 및 데이터 통신 기능을 제공한다.

기술적으로는 ICE(Interactive Connectivity Establishment), STUN(Session Traversal Utilities for NAT), TURN(Traversal Using Relays around NAT) 등의 네트워크 기술과 SDP(Session Description Protocol), RTP(Real-time Transport Protocol) 등의 미디어 전송 프로토콜을 사용하여, 브라우저 또는 애플리케이션 간의 P2P(Peer-to-Peer) 연결을 수립하고 데이터를 주고받는다.

WebRTC는 낮은 지연 시간과 높은 호환성을 바탕으로 화상 통화, 음성 채팅, P2P 파일 전송, 실시간 협업 툴 등 다양한 분야에서 활용되고 있다. 

# 2. WebRTC의 주요 기능
WebRTC는 웹 환경에서 실시간 통신 기능을 제공하기 위한 다양한 핵심 기능들을 포함하고 있다. 대표적인 기능은 다음과 같다.

## 2.1 P2P 통신
WebRTC는 클라이언트 간의 직접적인 연결, 즉 Peer-to-Peer(P2P) 통신을 지원한다. 이는 서버를 경유하지 않고 데이터를 교환할 수 있도록 하여, 네트워크 지연을 최소화하고 대역폭 사용을 최적화하는 데 기여한다. 다만, 초기 연결 수립을 위한 시그널링(Signaling) 과정에서는 별도의 서버가 필요하다.

## 2.2 오디오 및 비디오 스트리밍
WebRTC는 고품질의 오디오 및 비디오 데이터를 실시간으로 송수신할 수 있도록 지원한다. 내장된 코덱으로는 Opus(오디오), VP8, VP9, H.264(비디오) 등이 있으며, 이러한 코덱을 통해 다양한 네트워크 환경에서도 적응적으로 미디어 품질을 유지할 수 있다. 이를 통해 화상 회의, 원격 교육, 실시간 방송 등 다양한 애플리케이션이 구현 가능하다.

## 2.3 데이터 채널
RTCDataChannel을 활용하면 브라우저 간에 비디오나 오디오 이외의 임의의 데이터를 직접 주고받을 수 있다. 이 기능은 실시간 게임, 파일 전송, 채팅 시스템 등 다양한 애플리케이션에서 사용된다. 데이터 채널은 SCTP(Stream Control Transmission Protocol)를 기반으로 하며, 신뢰성 있는 전송과 순서 보장을 제공할 수 있다.

WebRTC는 이러한 기능들을 통합적으로 제공함으로써, 별도의 네이티브 애플리케이션 없이도 브라우저 환경에서 복잡한 통신 기능을 구현할 수 있도록 지원한다.

# 3. WebRTC 아키텍처
WebRTC는 브라우저 또는 애플리케이션 간의 실시간 통신을 가능하게 하기 위해 다양한 구성 요소와 프로토콜로 구성된 아키텍처를 갖는다. 이 아키텍처는 주요 API와 내부 네트워크 처리 계층을 포함하며, 상호작용을 통해 오디오, 비디오 및 데이터를 전송한다.

## 3.1 브라우저와의 통신 흐름
WebRTC는 일반적으로 브라우저 내에서 JavaScript API를 통해 제어된다. 사용자는 getUserMedia() API로 미디어 장치(예: 마이크, 카메라)에 접근하고, 이를 RTCPeerConnection 객체를 통해 다른 피어와 공유한다. 미디어 데이터와 데이터 채널은 P2P 경로를 통해 전송되며, 이 과정에서 네트워크 연결은 ICE 프레임워크를 통해 설정된다.

## 3.2 주요 구성 요소
MediaStream: 사용자 디바이스의 오디오 및 비디오 스트림을 표현하는 객체이다. getUserMedia() 호출을 통해 획득된다.

RTCPeerConnection: 브라우저 간의 오디오, 비디오 및 데이터 채널을 연결하는 핵심 객체이다. P2P 연결을 수립하고, ICE 후보 교환 및 SDP 설정을 통해 연결 상태를 유지한다.

RTCDataChannel: 실시간 데이터 전송을 위한 채널이다. 텍스트, 바이너리 등 다양한 유형의 사용자 정의 데이터를 전달할 수 있으며, 낮은 지연 시간과 높은 신뢰성을 보장한다.

## 3.3 시그널링(Signaling)의 개념과 역할
WebRTC 자체는 시그널링 메커니즘을 정의하지 않으며, 연결을 위한 초기 협상은 애플리케이션 개발자가 별도로 구성해야 한다. 시그널링은 SDP(Session Description Protocol)와 ICE 후보 정보를 교환하는 과정으로 구성되며, 일반적으로 WebSocket, HTTP, MQTT 등의 프로토콜을 통해 수행된다. 이 과정을 통해 두 피어는 네트워크 환경 및 미디어 설정 정보를 교환하고, 이후 RTCPeerConnection을 통해 직접적인 연결을 수립한다.

WebRTC 아키텍처는 다양한 네트워크 환경에 대응하고, 브라우저 간 직접 통신을 가능하게 함으로써 복잡한 실시간 통신을 단순한 인터페이스로 제공한다.

# 4. WebRTC의 동작 원리
WebRTC는 두 클라이언트 간의 실시간 통신을 수립하기 위해 여러 단계를 거쳐 동작한다. 이 과정은 시그널링, 연결 협상, 네트워크 후보 교환, 미디어 전송 등의 절차로 구성된다. WebRTC는 다양한 네트워크 상황에서 안정적인 연결을 보장하기 위해 ICE, STUN, TURN 등의 기술을 통합적으로 활용한다.

## 4.1 연결 수립 과정
WebRTC의 연결 수립은 크게 다음과 같은 단계로 이루어진다.

### 4.1.1 시그널링(Signaling) 단계
WebRTC는 자체적으로 시그널링 프로토콜을 정의하지 않기 때문에, 개발자는 WebSocket, HTTP Polling, MQTT 등 외부 통신 수단을 통해 시그널링 채널을 구성해야 한다. 이 채널을 통해 두 피어는 연결 설정 정보를 주고받는다.

### 4.1.2 ICE 후보 수집 및 교환
각 피어는 자신의 네트워크 환경에 따라 접근 가능한 IP 주소 및 포트 목록(ICE 후보)을 수집한다. 이는 로컬 주소, 공용 주소, 중계 주소 등을 포함할 수 있으며, 각 피어는 수집한 ICE 후보를 시그널링을 통해 상대 피어에 전달한다.

### 4.1.3 SDP(Session Description Protocol)
SDP는 피어 간의 미디어 세션 설정 정보를 정의하는 텍스트 기반 포맷이다. 피어 간에는 Offer/Answer 방식으로 SDP를 주고받아, 사용할 코덱, 미디어 형식, 데이터 전송 방식 등을 협상한다.

### 4.1.4 STUN 및 TURN 서버 사용
STUN (Session Traversal Utilities for NAT): 피어가 자신의 공용 IP 주소와 포트를 확인할 수 있도록 도와주는 서버이다. NAT 환경 하에서 상대 피어와 직접 연결 가능 여부를 확인하는 데 사용된다.

TURN (Traversal Using Relays around NAT): 직접 연결이 불가능한 경우, 중계 서버를 통해 데이터를 전달한다. TURN은 신뢰성과 연결성을 높이지만, 지연 시간이 증가할 수 있다.

## 4.2 NAT 및 방화벽 우회
대부분의 사용자는 NAT(Network Address Translation) 또는 방화벽 뒤에 위치해 있다. WebRTC는 ICE 프레임워크를 통해 여러 네트워크 경로를 탐색하고, 가장 효율적인 경로를 선택하여 NAT 및 방화벽을 우회한다. 이 과정에서 우선순위 기반으로 후보 간 연결을 시도하며, 연결이 가능한 경로가 발견되면 해당 경로를 사용하여 P2P 통신이 이루어진다.

WebRTC의 동작 원리는 다양한 네트워크 환경에서의 통신을 추상화하여, 개발자가 복잡한 연결 과정을 직접 처리하지 않고도 실시간 통신 기능을 구현할 수 있도록 지원한다.

# 5. WebRTC API 개요
WebRTC는 브라우저 환경에서 실시간 통신을 구현할 수 있도록 고수준의 JavaScript API를 제공한다. 주요 API는 미디어 접근, 피어 연결, 데이터 전송 등의 기능을 수행하며, 다음과 같은 핵심 인터페이스들로 구성된다.

## 5.1 MediaDevices.getUserMedia()
getUserMedia()는 사용자의 미디어 입력 장치(예: 마이크, 카메라 등)에 접근하여 오디오 및 비디오 스트림을 획득하는 API이다. 호출 시 권한 요청을 포함하며, 성공적으로 호출되면 MediaStream 객체를 반환한다. 이 객체는 이후 RTCPeerConnection을 통해 전송되거나 HTMLMediaElement에서 직접 출력될 수 있다.

```javascript
navigator.mediaDevices.getUserMedia({ video: true, audio: true })
  .then(stream => {
    // stream은 MediaStream 객체
  })
  .catch(error => {
    // 장치 접근 실패 처리
  });
```
## 5.2 RTCPeerConnection
RTCPeerConnection은 두 피어 간의 오디오, 비디오, 데이터 채널 연결을 관리하는 핵심 인터페이스이다. ICE 후보 수집, SDP 교환, 연결 상태 모니터링 등의 기능을 포함하며, P2P 연결 수립과 유지를 담당한다. 연결 과정은 Offer/Answer 모델과 ICE 후보 교환 절차를 따른다.

주요 메서드 및 속성:

createOffer(), createAnswer()

setLocalDescription(), setRemoteDescription()

addIceCandidate()

addTrack(), ontrack

onicecandidate, onconnectionstatechange

## 5.3 RTCDataChannel
RTCDataChannel은 텍스트 또는 바이너리 데이터를 피어 간에 직접 전송할 수 있는 채널을 제공한다. 실시간 게임, 채팅, 파일 전송 등 다양한 분야에 활용된다. 이 채널은 RTCPeerConnection.createDataChannel() 메서드를 통해 생성되며, TCP와 유사한 신뢰성 있는 전송 또는 UDP와 유사한 낮은 지연의 전송 방식 중 선택이 가능하다.

```javascript
const dataChannel = peerConnection.createDataChannel("chat");
dataChannel.onmessage = event => {
  console.log("수신된 메시지:", event.data);
};
dataChannel.send("메시지 전송");
```
WebRTC API는 복잡한 네트워크 및 미디어 처리 과정을 추상화하여, 간단한 코드로 실시간 통신 기능을 구현할 수 있도록 설계되어 있다. 이러한 인터페이스들은 브라우저 간의 호환성을 고려하여 표준화가 진행되고 있으며, 대부분의 최신 브라우저에서 기본적으로 지원된다.