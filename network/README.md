# 네트워크

[전체 목차](../README.md)

네트워크의 일반 개념을 정리한다. 도커 Part 4(10~13번)와 함께 공부하며, 도커에서 확인한 내용은 [Docker](../docker/) 노트에 남긴다.

## 읽는 순서

1. [IP 주소는 컴퓨터의 어디에 붙을까?](ip-and-interface.md)
   - 패킷과 IP 주소, IP가 붙는 네트워크 인터페이스, loopback과 `localhost`, 커널이 받는 주소를 확인하는 과정을 정리한다. (도커 10번)
2. [패킷은 어떤 길로 상대에게 갈까?](subnet-switch-gateway.md)
   - 서브넷과 CIDR, 스위치와 MAC 주소·ARP, 게이트웨이, 라우팅 테이블, OSI 2계층과 3계층의 차이를 정리한다. (도커 11번)

## 참고 자료

- [Protocol Explorer](https://protocol-explorer-alpha.vercel.app/) (Dilum Sanjaya, 한국어 지원)
  - DNS, TCP, UDP, IP, TLS, HTTP/HTTPS, QUIC, WebSocket, SSH, BGP 등 인터넷 프로토콜 30여 개의 동작을 패킷 단위 애니메이션과 바이트 단위 디코딩으로 직접 눌러 보며 확인할 수 있는 인터랙티브 학습 사이트다.
  - **활용 방법**: 네트워크 단원을 공부하거나 궁금한 프로토콜을 다시 찾아볼 때, 해당 프로토콜 시뮬레이션으로 실제 패킷 흐름과 헤더 구조를 함께 확인한다.
