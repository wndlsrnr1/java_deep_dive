# Deep-dive: Spring Boot WebSocket 완벽 가이드

> **저자**: 세계 최고의 교육 공학자 및 백엔드 시스템 권위자
> **대상 독자**: HTTP의 한계를 넘어 리얼타임 웹을 구현하고자 하는 주니어~시니어 개발자
> **목표**: WebSocket의 원리부터 Spring Boot 기반의 프로덕션 레벨 마이크로서비스 아키텍처 구현까지 마스터하기

---

## 📖 목차 (Table of Contents)

### Part 1: Foundations (Theory) - 실시간 통신이 필요한 이유
- **Chapter 1**: 웹 통신의 진화 (Evolution of Web Communication)
- **Chapter 2**: WebSocket 프로토콜 심층 분석 (WebSocket Protocol Deep Dive)

### Part 2: Spring Boot Implementation (Basic) - 기본 구현
- **Chapter 3**: Spring Boot WebSocket 시작하기 (Getting Started)
- **Chapter 4**: STOMP 프로토콜과 메시징 (The Power of STOMP)

### Part 3: Real Application (Intermediate) - 실전 채팅 애플리케이션
- **Chapter 5**: 실전! 리얼타임 채팅룸 만들기 (Building a Real-time Chat Room)

### Part 4: Advanced & Production (Deep Dive) - 프로덕션 레벨 아키텍처
- **Chapter 6**: 외부 메시지 브로커와 스케일 아웃 (External Message Brokers & Scale-out)
- **Chapter 7**: WebSocket 보안 전략 (Security in WebSocket)
- **Chapter 8**: 운영과 최적화 (Production Considerations & Optimization)

---

# Part 1: Foundations (Theory)

## Chapter 1: 웹 통신의 진화 (Evolution of Web Communication)

### 1.1 HTTP: 요청과 응답, 그 영원한 굴레
우리가 아는 웹(Web)은 기본적으로 **'Stateless Request-Response'** 모델입니다. 클라이언트가 "주세요!"(Request)라고 해야만 서버가 "옛다!"(Response)하고 주는 구조죠.

> **비유(Analogy)**:
> 전통적인 HTTP는 **'우편 배달'**과 같습니다. 편지를 보내야만 답장을 받을 수 있습니다. 내가 편지를 보내지 않았는데 갑자기 우체부가 와서 "친구가 너한테 지금 밥 먹자고 했어"라고 알려주지 않습니다.

하지만 주식 차트, 스포츠 중계, 채팅 같은 서비스는 서버가 능동적으로 데이터를 보내야 합니다. HTTP로 이를 어떻게 해결했을까요?

#### 1. Polling (폴링)
가장 무식하지만 단순한 방법입니다. 클라이언트가 주기적으로 "새 소식 있어?"라고 묻는 겁니다.
- **방식**: `setInterval`로 1초마다 요청.
- **문제점**: 불필요한 트래픽 낭비. 서버는 "없어"라는 대답만 수백 번 반복해야 할 수도 있습니다. 빈 편지함을 1초마다 열어보는 것과 같죠.

#### 1.2 Long Polling (롱 폴링)
Polling을 조금 더 똑똑하게 바꿨습니다.
- **방식**: 클라이언트가 요청을 보내면, 서버는 **새 소식이 생길 때까지 응답을 보류(Hold)**합니다.
- **장점**: 불필요한 빈 응답이 줄어듭니다.
- **한계**: 데이터가 빈번하게 발생하면 결국 Polling과 다를 바가 없고, 연결을 유지하기 위한 서버 리소스가 소비됩니다.

#### 1.3 Server-Sent Events (SSE)
- **방식**: 서버가 클라이언트에게 단방향(One-way)으로 스트림을 보냅니다.
- **용도**: 알림 팝업 같은 '서버 -> 클라이언트' 단방향 통신엔 최적입니다.
- **한계**: 채팅처럼 양방향(Bi-directional) 통신이 필요한 곳엔 부적합합니다.

### 1.4 The Hero: WebSocket
이제 **WebSocket**이 등장합니다.
WebSocket은 **"전화 통화"**와 같습니다. 한 번 연결(Handshake)되면, 전화를 끊을 때까지 양쪽에서 누구든 자유롭게 말을 할 수 있습니다. 더 이상 "말해도 돼?"라고 묻지 않아도 됩니다. 이는 HTTP 아키텍처 위에서 동작하지만, 완전히 다른 프로토콜입니다.

---

### 핵심 요약 (Key Takeaways)
1. HTTP는 기본적으로 클라이언트 주도(Client-driven) 방식이라 실시간성에 한계가 있다.
2. Polling과 Long Polling은 오버헤드가 크거나 실시간성이 떨어진다.
3. WebSocket은 한 번의 연결로 양방향(Duplex) 통신을 가능하게 하는 TCP 기반 프로토콜이다.

### 생각해볼 문제 (Review Questions)
Q1. 10초에 한 번 업데이트되는 날씨 위젯을 만든다면 WebSocket과 Polling 중 무엇이 효율적일까요? 그 이유는 무엇입니까?
Q2. 모바일 기기 사용자가 터널을 지나가다 연결이 끊겼습니다. Long Polling과 WebSocket은 각각 재연결 시 어떤 차이가 발생할까요?
Q3. SSE(Server-Sent Events)가 WebSocket보다 유리한 시나리오는 구체적으로 어떤 비즈니스 케이스가 있을까요?

---

## Chapter 2: WebSocket Protocol Deep Dive

### 2.1 Handshake: HTTP에서 WebSocket으로의 승격
WebSocket은 독자적인 포트(Port)를 쓰지 않습니다. 80(HTTP)이나 443(HTTPS)을 그대로 씁니다. 어떻게 이게 가능할까요? 바로 **HTTP Upgrade** 메커니즘 덕분입니다.

#### 시각화 묘사 (Visualization Request)
> (다이어그램 묘사)
> 1. [Client] -> [Server]: `GET /ws HTTP/1.1`, `Upgrade: websocket`, `Connection: Upgrade` 헤더를 포함하여 요청 전송. 이 요청은 마치 "나 HTTP 그만하고 WebSocket으로 갈아탈래"라고 말하는 것과 같습니다.
> 2. [Server]: 이를 수락하면 `101 Switching Protocols` 상태 코드로 응답.
> 3. [Connection]: 이 시점부터 해당 TCP 연결은 HTTP 규칙을 따르지 않고, WebSocket 바이너리 프레임(Binary Frame)을 주고받는 파이프라인으로 변신합니다.

### 2.2 WebSocket Frame 구조
WebSocket은 데이터를 **Frame** 단위로 쪼개서 보냅니다. HTTP처럼 무거운 헤더가 없습니다. 매우 경량화되어 있습니다.
- **Opcode**: 이 프레임이 무슨 타입인지 (Text, Binary, Ping, Pong, Close 등)
- **Payload**: 실제 데이터

### 2.3 Heartbeat: Ping & Pong
연결이 살아있는지 확인하기 위해 주기적으로 Ping을 보내고 Pong을 받습니다. 이는 네트워크 중간의 로드밸런서나 방화벽이 "유휴 상태(Idle)"인 연결을 함부로 끊지 못하게 하는 역할도 합니다.

---

### 핵심 요약 (Key Takeaways)
1. WebSocket은 HTTP 핸드셰이크를 통해 `101 Switching Protocols`로 연결을 업그레이드한다.
2. HTTP 헤더 오버헤드가 제거되어 매우 가벼운 통신이 가능하다.
3. Ping/Pong 프레임을 통해 연결의 건전성(Health)을 주기적으로 체크한다.

### 생각해볼 문제 (Review Questions)
Q1. 만약 서버가 `Upgrade: websocket` 요청을 받았는데 WebSocket을 지원하지 않는다면 어떤 HTTP 응답 코드를 줄까요?
Q2. 프록시 서버나 Nginx가 중간에 있을 때 WebSocket 연결이 자주 끊긴다면, 어떤 설정을 의심해봐야 할까요? (힌트: Timeout)
Q3. WebSocket은 TCP 위에서 동작합니다. TCP의 HOL(Head of Line) Blocking 문제는 WebSocket에도 존재할까요?

---

# Part 2: Spring Boot Implementation (Basic)

## Chapter 3: Spring Boot WebSocket 시작하기 (Getting Started)

이제 이론은 충분합니다. Spring Boot로 'Raw' WebSocket을 구현해봅시다. 이 단계는 **Low-level API**를 다루는 단계입니다.

### 3.1 의존성 추가 (Dependencies)
```groovy
// build.gradle
implementation 'org.springframework.boot:spring-boot-starter-websocket'
```
이 스타터 하나면 충분합니다.

### 3.2 Handler 구현 (`WebSocketHandler`)
가장 먼저 할 일은 "메시지가 오면 무엇을 할 것인가?"를 정의하는 것입니다.

```java
@Component
@Slf4j
public class MyWebSocketHandler extends TextWebSocketHandler {

    @Override
    protected void handleTextMessage(WebSocketSession session, TextMessage message) throws Exception {
        String payload = message.getPayload();
        log.info("수신된 메시지: {}", payload);
        
        // Echo: 받은 메시지를 그대로 돌려줌
        session.sendMessage(new TextMessage("Echo: " + payload));
    }
    
    @Override
    public void afterConnectionEstablished(WebSocketSession session) throws Exception {
        log.info("연결됨: {}", session.getId());
    }
}
```
- `TextWebSocketHandler`: 텍스트 기반 메시지를 처리하기 좋은 기본 구현체입니다. 바이너리를 다룬다면 `BinaryWebSocketHandler`를 씁니다.

### 3.3 설정 (`WebSocketConfigurer`)
핸들러를 특정 URL(`path`)에 매핑해야 합니다.

```java
@Configuration
@EnableWebSocket
@RequiredArgsConstructor
public class WebSocketConfig implements WebSocketConfigurer {

    private final MyWebSocketHandler myWebSocketHandler;

    @Override
    public void registerWebSocketHandlers(WebSocketHandlerRegistry registry) {
        registry.addHandler(myWebSocketHandler, "/ws/chat")
                .setAllowedOrigins("*"); // CORS 설정 주의!
    }
}
```
> **주의(Caution)**: `setAllowedOrigins("*")`는 개발용입니다. 운영 환경에서는 반드시 도메인을 명시해야 합니다.

### 3.4 한계점
여기까지 하면 간단한 1:1 통신은 돕니다. 하지만 **다자간 채팅**을 만들려면?
`MyWebSocketHandler` 안에서 `CopyOnWriteArrayList` 같은 걸로 `List<WebSocketSession>`을 직접 관리해서 `for-loop`를 돌며 메시지를 뿌려야 합니다.
이건 너무 원시적(Primitive)입니다.

---

### 핵심 요약 (Key Takeaways)
1. `WebSocketHandler`를 상송받아 메시지 처리 로직(`handleTextMessage`)을 구현한다.
2. `WebSocketConfigurer`를 통해 핸들러를 엔드포인트(/ws/chat)에 등록한다.
3. Raw WebSocket은 세션 관리와 메시지 라우팅을 개발자가 직접 구현해야 하는 번거로움이 있다.

### 생각해볼 문제 (Review Questions)
Q1. `WebSocketSession` 객체는 쓰레드 안전(Thread-Safe) 합니까? 동시에 여러 쓰레드가 하나의 세션에 `sendMessage`를 호출하면 어떻게 될까요?
Q2. `setAllowedOrigins` 설정을 누락했을 때, 브라우저와 Postman 각각에서 테스트하면 어떤 차이가 있을까요?
Q3. Raw WebSocket으로 1,000명의 채팅방을 구현한다면 어떤 자료구조로 세션을 관리해야 할까요?

---

## Chapter 4: The Power of STOMP

### 4.1 왜 STOMP인가? (Why STOMP?)
앞서 "세션 관리하기 귀찮다"고 했습니다. 채팅방이 100개라면? 귓속말은?
우리는 **"메시지 프로토콜"**이 필요합니다. "이 메시지는 1번 방으로 보내줘", "이 메시지는 철수에게만 보내줘" 같은 **형식(Format)** 말이죠.

**STOMP (Simple Text Oriented Messaging Protocol)**가 바로 그 해결책입니다.
WebSocket이 고속도로(Transport Layer)라면, STOMP는 그 위를 달리는 트럭의 규격(Application Protocol)입니다.

### 4.2 Pub/Sub 아키텍처 (Observer Pattern)
STOMP는 철저하게 **Publish-Subscribe** 모델을 따릅니다.
- **Subscriber (구독자)**: "/topic/chat/room1" 주소를 구독합니다. "여기 소식 오면 나한테 줘."
- **Publisher (발행자)**: "/topic/chat/room1" 주소로 메시지를 쏘아 보냅니다.
- **Broker (중개자)**: 구독자 명단을 쥐고 있다가, 발행자가 메시지를 주면 구독자들에게 뿌립니다.

### 4.3 Spring에서의 설정
`@EnableWebSocketMessageBroker`를 사용하면 Spring이 알아서 'In-Memory Message Broker'를 띄웁니다.

```java
@Configuration
@EnableWebSocketMessageBroker
public class StompConfig implements WebSocketMessageBrokerConfigurer {

    @Override
    public void registerStompEndpoints(StompEndpointRegistry registry) {
        registry.addEndpoint("/ws-stomp") // 연결 URL
                .setAllowedOrigins("*")
                .withSockJS(); // SockJS 지원
    }

    @Override
    public void configureMessageBroker(MessageBrokerRegistry registry) {
        // 메시지를 구독하는 요청의 prefix
        registry.enableSimpleBroker("/sub"); 
        
        // 메시지를 발행하는 요청의 prefix
        registry.setApplicationDestinationPrefixes("/pub"); 
    }
}
```

#### 시각화 묘사: 주소 체계
> - `/pub/message`: 클라이언트가 메시지를 보낼 때 쓰는 주소. (Controller로 라우팅됨)
> - `/sub/room/1`: 클라이언트가 듣고(Listening) 있는 주소. (Broker가 관리함)

---

### 핵심 요약 (Key Takeaways)
1. WebSocket은 메세지 형식이 없지만, STOMP는 Pub/Sub 기반의 명확한 프레임 형식을 제공한다.
2. Spring의 `MessageBroker`가 세션 관리와 메시지 분배를 대신 수행해준다.
3. 클라이언트는 '구독(Subscribe)'하고, 서버나 다른 클라이언트는 '오픈(Publish)'하는 구조로 로직이 단순화된다.

### 생각해볼 문제 (Review Questions)
Q1. STOMP를 쓰면 `WebSocketHandler`를 직접 구현할 필요가 없어집니다. 왜 그럴까요?
Q2. `enableSimpleBroker`는 내장 브로커입니다. 만약 서버가 재시작되면 구독 정보와 메시지는 어떻게 될까요?
Q3. SockJS는 왜 함께 설정하는 경우가 많을까요? WebSocket 미지원 환경에 대한 대비책을 설명해보세요.

---

# Part 3: Real Application (Intermediate)

## Chapter 5: 실전! 리얼타임 채팅룸 만들기

### 5.1 DTO 설계
채팅 메시지는 보통 이런 형태일 겁니다.
```java
public class ChatMessage {
    private String roomId;
    private String sender;
    private String content;
    private MessageType type; // ENTER, TALK, LEAVE
}
```

### 5.2 Controller 구현 (`@Controller`)
Spring MVC와 아주 비슷합니다. `@MessageMapping`이 핵심입니다.

```java
@Controller
@RequiredArgsConstructor
public class ChatController {

    private final SimpMessageSendingOperations messagingTemplate;

    @MessageMapping("/chat/message") // 실제 경로는 /pub/chat/message
    public void message(ChatMessage message) {
        
        if (MessageType.ENTER.equals(message.getType())) {
            message.setContent(message.getSender() + "님이 입장하셨습니다.");
        }
        
        // /sub/chat/room/{roomId} 로 메시지 발행
        messagingTemplate.convertAndSend("/sub/chat/room/" + message.getRoomId(), message);
    }
}
```
- **해설**: 클라이언트가 `/pub/chat/message`로 JSON을 쏘면, 이 메서드가 받습니다. 그리고 로직을 처리한 뒤 `convertAndSend`로 특정 토픽(`/sub/chat/room/1`)을 구독 중인 모든 사람에게 방송합니다.

### 5.3 클라이언트 (JS) 흐름
(개념적 코드)
1. **Connect**: `stompClient.connect('/ws-stomp', callback)`
2. **Subscribe**: `stompClient.subscribe('/sub/chat/room/1', onMessageReceived)`
3. **Send**: `stompClient.send('/pub/chat/message', {}, JSON.stringify({roomId:1, ...}))`

이 3단계면 카카오톡 같은 실시간 채팅방 기능이 뚝딱 만들어집니다. 이전의 Polling 방식에 비하면 혁명적입니다.

---

### 핵심 요약 (Key Takeaways)
1. `@MessageMapping`을 사용하면 일반 Controller 처럼 깔끔하게 메시지를 핸들링할 수 있다.
2. `SimpMessageSendingOperations`는 브로커에게 메시지를 전달(Publish)하는 역할을 한다.
3. 비즈니스 로직(입장 알림 등)은 Controller 내부에서 처리하고 결과만 브로커로 넘긴다.

### 생각해볼 문제 (Review Questions)
Q1. 채팅방 입장 시 "이전 대화 내용"을 보여주려면 로직을 어디에 추가해야 할까요? (힌트: DB 조회)
Q2. `@SendTo` 어노테이션은 무엇이며, `messagingTemplate.convertAndSend`와 어떤 차이가 있을까요?
Q3. 클라이언트가 악의적으로 `sender` 이름을 사칭해서 보내면 어떻게 막을 수 있을까요?

---

# Part 4: Advanced & Production (Deep Dive)

## Chapter 6: 외부 메시지 브로커와 스케일 아웃

### 6.1 문제 제기: 서버가 2대라면?
지금까지는 `SimpleBroker`(Spring 내장 메모리 브로커)를 썼습니다.
서버 A와 서버 B가 있고, 로드밸런서가 앞단에 있습니다.
- **철수**는 서버 A에 붙어서 "안녕"이라고 함. (서버 A 메모리의 '1번방' 토픽에 발행됨)
- **영희**는 서버 B에 붙어 있음. (서버 B의 '1번방'을 구독 중)
- **결과**: 영희는 철수의 메시지를 못 받습니다. 서버 A와 B는 서로의 존재를 모르고 메모리도 공유하지 않기 때문입니다.

### 6.2 해결책: RabbitMQ / Redis Pub/Sub
외부 브로커를 둬서 메시지 허브로 사용해야 합니다.
Spring은 **RabbitMQ**나 **ActiveMQ** 같은 **Full-featured Broker**를 STOMP 프로토콜로 직접 지원합니다.

#### RabbitMQ 연동 설정
```java
@Override
public void configureMessageBroker(MessageBrokerRegistry registry) {
    // 메모리 브로커 대신 외부 브로커(Relay) 사용
    registry.setPathMatcher(new AntPathMatcher(".")); // RabbitMQ는 topic 분리자가 . 임
    registry.enableStompBrokerRelay("/topic", "/queue", "/exchange", "/amq/queue")
            .setRelayHost("rabbitmq-host")
            .setRelayPort(61613) // STOMP port
            .setClientLogin("guest")
            .setClientPasscode("guest");
            
    registry.setApplicationDestinationPrefixes("/pub");
}
```
이제 서버 A에 들어온 메시지는 RabbitMQ로 전달되고, RabbitMQ는 이걸 구독하고 있는 모든 서버(A, B, C...)의 세션들에게 뿌려줍니다. 이게 진정한 **'Scale-out'** 가능한 구조입니다.

---

### 핵심 요약 (Key Takeaways)
1. 내장 `SimpleBroker`는 단일 서버 환경에서만 유효하며 스케일 아웃 시 메시지 공유가 안 된다.
2. 멀티 인스턴스 환경에서는 RabbitMQ, Redis, Kafka 같은 외부 브로커가 필수적이다.
3. Spring의 `enableStompBrokerRelay`를 쓰면 손쉽게 외부 브로커로 메시지 처리를 위임할 수 있다.

### 생각해볼 문제 (Review Questions)
Q1. Redis Pub/Sub과 RabbitMQ STOMP Relay 중, 채팅 서비스에 RabbitMQ가 더 선호되는 기술적 이유는 무엇일까요? (힌트: 메시지 지속성, 라우팅 유연성)
Q2. Kafka는 대용량 처리에 좋지만 WebSocket의 Pub/Sub Backplane으로 쓰기에 단점은 무엇일까요?
Q3. 스케일 아웃 환경에서 특정 사용자의 WebSocket 연결을 강제로 끊으려면(강퇴) 어떻게 구현해야 할까요?

---

## Chapter 7: WebSocket 보안 전략 (Security in WebSocket)

WebSocket은 뚫려있는 파이프입니다. 보안이 매우 취약할 수 있습니다.

### 7.1 Handshake 단계의 인증
가장 좋은 타이밍은 **"연결할 때"**입니다. 전화 받을 때 "누구세요?" 하고 신원 확인이 안 되면 바로 끊어버리는 거죠.
보통 HTTP 헤더의 `Authorization: Bearer <token>`을 확인하거나, 쿠키를 확인합니다. Spring Security와 통합하여 `HandshakeInterceptor`에서 검증합니다.

```java
public class StompHandler implements ChannelInterceptor {
    @Override
    public Message<?> preSend(Message<?> message, MessageChannel channel) {
        StompHeaderAccessor accessor = StompHeaderAccessor.wrap(message);
        
        if (StompCommand.CONNECT == accessor.getCommand()) {
            String jwt = accessor.getFirstNativeHeader("Authorization");
            // JWT 검증 로직. 실패 시 예외 던짐 -> 연결 거부
            jwtProvider.validateToken(jwt);
        }
        return message;
    }
}
```

### 7.2 구독 권한 제어
아무나 `/sub/admin-channel`을 구독하면 안 되겠죠?
`@PreAuthorize` 처럼, STOMP 메시지 흐름 중간에 인터셉터를 둬서 "이 유저가 이 토픽을 구독할 권한이 있는가?"를 체크해야 합니다.

### 7.3 CSRF & Origin
브라우저에서 WebSocket 연결은 **SOP(Same Origin Policy)**의 제약을 받지 않습니다. 즉, 악성 사이트에서 내 웹소켓 서버로 연결을 시도할 수 있습니다.
따라서 `setAllowedOrigins` 설정을 엄격하게 관리하는 것이 보안의 첫걸음입니다.

---

### 핵심 요약 (Key Takeaways)
1. WebSocket 연결 후에는 인증 헤더를 매번 보내기 어려우므로, `CONNECT` 프레임 시점(Handshake 혹은 STOMP Connect)에 인증하는 것이 효율적이다.
2. `ChannelInterceptor`를 통해 STOMP 메시지 흐름을 가로채서 토큰 검증 및 권한 체크를 수행한다.
3. Origin 관리는 WebSocket 보안의 필수 사항이다.

### 생각해볼 문제 (Review Questions)
Q1. WebSocket 연결은 길게 유지됩니다. 연결 중에 JWT 토큰이 만료되면 어떻게 처리해야 사용자가 끊김 없이 대화를 이어갈까요?
Q2. 만약 쿠키 기반 인증을 사용한다면 WebSocket 연결 시 어떤 문제가 발생할 수 있을까요? (힌트: 프로토콜 업그레이드 요청 시 쿠키 전송 여부)
Q3. 디도스(DDoS) 공격 관점에서 WebSocket은 HTTP보다 취약할 수 있습니다. 왜 그럴까요?

---

## Chapter 8: 운영과 최적화 (Production Considerations & Optimization)

### 8.1 Connection Management
WebSocket은 **Stateful**입니다. 즉, "연결 = 메모리"입니다.
동시 접속자 10만 명이면, 서버는 10만 개의 열린 TCP 소켓과 세션 객체를 메모리에 들고 있어야 합니다.
- **File Descriptor(FD) Limit**: 리눅스 서버의 기본 파일 오픈 개수 제한을 늘려야 합니다. (`ulimit -n`)
- **Heap Size**: 세션 객체 하나당 메모리를 얼마나 먹는지 계산해서 힙 메모리를 넉넉히 줘야 합니다.

### 8.2 Heartbeat & Zombie Connections
사용자가 와이파이를 끄거나 터널에 들어가면, **TCP 연결은 즉시 끊어지지 않고 'Time_Wait' 상태로 남거나 좀비가 될 수 있습니다.**
서버는 이를 모르고 계속 메시지를 보내려다가 에러가 나거나 메모리만 차지합니다.
Spring STOMP 설정에서 Heartbeat 주기를 적절히(예: 10초) 설정하여 죽은 연결을 적극적으로 정리(Pruning)해야 합니다.

### 8.3 Monitoring
"지금 몇 명 연결돼 있어?"
이 질문에 답이 안 나오면 운영이 불가능합니다.
Spring Actuator를 통해 WebSocket 세션 메트릭을 수집하고, Prometheus + Grafana로 시각화해야 합니다. 특히 **'현재 연결 수(Current Open Sessions)'** 그래프는 필수입니다.

---

## 마무리 (Conclusion)

WebSocket은 리얼타임 웹의 표준입니다. Spring Boot와 STOMP, 그리고 외부 브로커를 조합하면 카카오톡이나 슬랙 같은 대규모 채팅 시스템도 충분히 구축할 수 있습니다.
하지만 **"연결을 유지한다"**는 특성 때문에 트래픽 패턴이 HTTP와는 완전히 다릅니다. 이 차이를 이해하고, 인프라와 보안을 꼼꼼히 챙기는 것이 진정한 백엔드 엔지니어의 실력입니다.

이제 여러분의 서비스에 생명력을 불어넣으러 가십시오. Happy Coding!
