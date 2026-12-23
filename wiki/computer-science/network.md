# CS - Network
네트워크 CS 지식을 채워보자

## 네트워크의 기본 구조
- 노드와 간선으로 이루어진 자료구조, 그래프의 형태를 띔.

![alt text](image.png)

## 네트워크 토폴로지(Network Topology)
- 네트워크에서 노드와 노드 사이의 연결 구조

![alt text](image-1.png)

## 호스트(Host)
- 네트워크 상에서 정보를 **최초로 송신**하고 **최종적으로 수신**하는 노드, 네트워크에서 가장자리 노드
- 참고
  - 중간 노드 - 정보들을 수신지까지 안정적으로 전송하는 역할
  - 예: 스위치, 라우터, 공유기 등...

## 서버(Server)와 클라이언트(Client)
- 클라이언트(client) : 요청(Request)을 보내는 호스트
- 서버(server) : 응답(Response)을 보내는 호스트

![alt text](image-2.png)

## LAN(Local Area Network)과 WAN(Wide Area Network)
- LAN(Local Area Network) : 근거리 통신망
  - 가정이나 기업처럼 비교적 가까운 거리를 연결하는 한정된 네트워크
- WAN(Wide Area Network) : 원거리 통신망
  - 인터넷을 가능하게 만드는 네트워크라 생각해도 무방
  - LAN간 통신을 이루어지게 한다.
  - 일반적으로 ISP(Internet Service Provider) 업체가 관리

![alt text](image-3.png)

## 패킷 교환 네트워크
- 기본적으로 네트워크를 통해 주고받는 데이터는 쪼개져서 송수신된다.
- 패킷(packet) : 네트워크를 통해 송수신되는 데이터의 단위
  - 페이로드(payload) : 패킷을 통해 송수신하고자 하는 **데이터**
  - 헤더(header) : 패킷에 붙는 **부가 정보**
    - 때로는 트레일러(trailer)라는 부가정보가 포함되기도 함

![alt text](image-4.png)

## 네트워크의 전송 방식
- 유니캐스트(unicast)
  - 송신지와 수신지간 일대일 메시지 전송
- 브로드캐스트(broadcast) 
  - 네트워크 상의 모든 호스트에게 메시지 전송
  - 브로드캐스트 도메인 : 브로드캐스트가 전송되는 범위 
- 멀티캐스트(multicast)
  - 네트워크 내의 **동일 그룹에 속한 호스트**에게만 전송
- 애니캐스트(anicast)
  - 동일 그룹 호스트 중 가장 가까운 호스트에게 전송

![alt text](image-5.png)

- 대표적으로 쓰이는 방식은 유니캐스트, 브로드캐스트

## 프로토콜(protocol)
- 네트워크에서 통신을 주고 받는 노드간에 합의된 약속이나 규칙
- 즉, 네트워크의 언어와 같다.
- 프로토콜은 기본적으로 목적과 특징이 다름. ( 아래는 그냥 읽어볼 만한 예시 )
  - `IP` : 네트워크 간의 주소를 지정한다.
  - `ARP` : IP 주소와 MAC 주소를 대응시킨다.
  - `HTTPS` : 보안상 HTTP에 비해 안전하다.
  - `TCP` : UDP에 비해 신뢰성이 높다.

## 네트워크 참조 모델(Network reference moodel)
- 통신이 이루어지는 과정을 계층적으로 표현한 것
- 대표적으로 OSI 모델, TCP/IP 모델이 있다.

## OSI 모델
- 통신 단계를 7개 계층으로 나눠서 OSI 7 계층이라고 부름

![alt text](image-6.png)

- `Layer 1` : 물리 계층(physical Layer)
  - 비트 신호(0과 1로 된 신호)를 주고받는 계층
  - 신호를 유무선 통신 매체를 통해 운반하는 계층
- `Layer 2` : 데이터 링크 계층(Data Link Layer)
  - 같은 LAN에 속한 호스트끼리 올바르게 정보를 주고받기 위한 계층
  - MAC 주소를 통해 호스트를 식별한다.
- `Layer 3` : 네트워크 계층(Network Layer)
  - 네트워크 간 통신을 가능하게 하는 계층 (LAN을 넘어)
  - IP 주소를 통해 호스트를 식별한다.
- `Layer 4` : 전송 계층(Transport Layer)
  - 신뢰성 있는 전송을 가능하게 하는 계층
  - 포트(Port) 정보를 통해 특정 응용 프로그램과의 다리 역할을 수행
- `Layer 5` : 세션 계층(Session Layer)
  - 