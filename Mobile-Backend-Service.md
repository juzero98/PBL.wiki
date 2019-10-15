Mobile Backend Service

1. 로그인(사용자 관리 기능)


firebase는 사용자 로그인을 처리할 때 여러가지 인증방식이 있어서 개발자가 원하는 방식을 골라서 관리할 수 있다.


2. 데이터 저장


firebase는 작업 실행 속도 위주로 설계되어 수백만 사용자가 실시간으로 쾌적하고 원할하게 이용 가능하다. 데이터는 JSON으로 저장되며 모든 클라이언트에게 실시간으로 동기화됨. 그리고, 실시간으로 HTTP 요청이 아닌 동기화를 사용하여 빠르게 업데이트를 수신함


3. push 알림


parse server는 OS, macOS, tvOS 및 Android에 대한 기본 푸시 알림 기능을 제공하지만 클라이언트 push는 지원되지 않는다. masterKey을 사용해야 푸시 알림을 보낼 수 있다. 또 예약된 푸시를 제공하지 않는다는 단점이 있다. firebase에서는 라이브러리를 추가해주면 푸시 알림을 보낼 수 있다.

4. 비용


firebase는 종량제, 호스팅 저장된 크기 $0.026/GB, 데이터베이스 $5/GB
parse는 오픈소스지만 호스팅방법에 따라 비용이 달라질 수 있음.

5. 보안



firebase는 Android 및 iOS 앱을위한 강력한 크로스 플랫폼 API. 또한 매우 유연한 보안 API로 Javascript를 지원. Twitter, Facebook 및 Google을 통한 인증이 확인.