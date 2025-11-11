Welcome to the UNIV_NETWORK_ASSIGNMENT1 wiki!
클라우드 계산기 (Calculator in the Cloud) 구현 보고서
이 문서는 제공된 요구사항을 바탕으로 개발된 클라이언트-서버 기반의 클라우드 계산기 애플리케이션에 대한 GitHub README 형식의 간단한 요약입니다.

1. 프로젝트 개요 (Overview)
프로젝트는 Java Socket을 이용한 네트워크 기반 계산기를 구현하는 것을 목표로 하며, Java Socket, ExecutorService (Thread Pool), Runnable을 주요 기술로 사용합니다. 통신은 ASCII 기반의 사용자 정의 프로토콜을 따르며, 덧셈 (ADD), 뺄셈 (SUB), 곱셈 (MUL), 나눗셈 (DIV)의 사칙연산을 지원합니다.

2. 아키텍처 및 특징
이 애플리케이션의 서버는 여러 클라이언트의 요청을 동시에 처리하는 멀티 클라이언트 구조를 채택했습니다.

멀티스레딩: 서버 (ServerEx.java)는 ExecutorService를 사용하여 새로운 클라이언트 연결을 받을 때마다 ClientHandler 작업을 제출합니다. 이 방식은 클라이언트 요청을 병렬적으로 처리하여 서버의 응답성을 높입니다.
작업 단위 (ClientHandler): ClientHandler는 Runnable을 구현하며, 클라이언트와의 개별 통신, 연산 수행, 예외 처리, 그리고 프로토콜 응답 생성 로직을 담당합니다.
설정 관리: 클라이언트 (ClientEx.java)는 서버의 IP와 Port 정보를 server_info.dat 파일에서 읽어옵니다. 파일이 존재하지 않을 경우, 기본 정보(예: localhost, port 1234)를 지정하여 처리합니다.
3. 통신 프로토콜 (Protocol)
클라이언트와 서버는 사전에 정의된 텍스트 기반 프로토콜을 사용하여 메시지를 교환합니다.

3.1. 클라이언트 요청 (Command) 형식
요청 메시지는 단일 라인으로 연산자와 피연산자를 공백으로 구분합니다.

형식: [OPERATION] [OPERAND_1] [OPERAND_2]
예시: MUL 10 5
3.2. 서버 응답 (Response) 형식
응답은 항상 STATUS: 필드로 시작하며, 성공과 오류에 따라 구조가 달라집니다.

성공 (OK) 응답: 연산이 성공했을 경우 결과 값(Answer)을 RESULT 필드에 담아 전송합니다.

형식: STATUS: OK\nRESULT: [값]
오류 (ERROR) 응답: 연산 오류 시 의미가 정의된 코드와 상세 메시지를 전송합니다.

형식: STATUS: ERROR\nERROR_TYPE: [코드]\nMESSAGE: [설명]
오류 코드 예시: DIV_BY_ZERO, INVALID_COMMAND
4. 실행 방법 (How to Run)
설정 파일 준비: 클라이언트 실행 디렉터리에 server_info.dat 파일을 준비합니다. (IP와 Port를 각각 다른 줄에 작성)
컴파일: 모든 Java 소스 파일을 컴파일합니다.
서버 실행: 서버를 실행하여 클라이언트 연결을 기다립니다.
java ServerEx
클라이언트 실행: 클라이언트를 실행하고, 프롬프트에 연산 표현식을 입력하여 서버와 통신합니다.
java ClientEx
예시 입/출력:
입력: ADD 10 20 
→
 출력: Answer: 30.0
입력: DIV 25 0 
→
 출력: Error message: divided by zero