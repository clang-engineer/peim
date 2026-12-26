# FD (File Descriptor) 개념지도

[운영체제 전체지도](../00-전체.md#4-파일입출력-관리)의 파일·입출력 영역에서 Unix/Linux의 열린 I/O 자원 참조 구조를 확대한다.

## 0. 전체 구조

```text
FD
├─ ① 참조 구조 → Process / FD Table / 열린 커널 자원
├─ ② 식별자·수명 → FD / inode / Pointer / open·close
└─ ③ I/O 통합 → File·Socket·Pipe / Redirection / Multiplexing
```

## 1. 참조 구조

```text
Process
  ↓ read(fd) / write(fd) / close(fd)
Kernel
  └─ Process별 FD Table [fd]
       ↓
     Open File Description
       ↓
     File / Socket / Pipe / Device 등
```

**FD:** 열린 커널 I/O 자원을 간접 참조하는 프로세스별 정수형 Handle이다. 커널 내부 객체의 주소를 노출하지 않고 공통 인터페이스로 접근하도록 한다. FD 번호 자체는 메모리 주소나 디스크 주소가 아니다.

예를 들어 Process A의 FD 5는 Socket A, Process B의 FD 5는 File X를 가리킬 수 있다. 스레드는 일반적으로 같은 프로세스의 FD Table을 공유한다.

## 2. 식별자·수명

```text
open / socket / pipe → FD 획득 → read / write 등 → close
                                                         ↓
                                                     번호 재사용 가능
```

| 구분 | 의미 |
|---|---|
| FD | 현재 프로세스의 열린 자원 참조 번호 |
| Open File Description | 열린 상태 정보 (파일 오프셋·상태 플래그 등) |
| inode number | 해당 파일 시스템 내 파일 객체 식별자 |
| Pointer | 메모리 주소를 이용한 참조 |
| Disk Address | 저장장치의 위치 정보 |

일반 파일은 FD Table → Open File Description → inode → Data Block으로 연결된다. 같은 파일을 여러 번 열면 여러 FD가 같은 inode를 참조할 수 있다. FD를 복제하면 동일한 Open File Description을 공유할 수도 있다. Socket·Pipe는 일반 디스크 파일 자체가 아니다.

close()는 해당 참조를 해제한다. 다른 참조가 남아 있다면 열린 자원 자체가 바로 사라지는 것은 아니다.

## 3. I/O 통합

```text
File / Socket / Pipe / Device
      ↕
FD → read / write / close
├─ 표준 입출력 → 0(stdin) / 1(stdout) / 2(stderr)
├─ Redirection → FD의 연결 대상 변경
├─ Pipe → Process 간 바이트 스트림 연결
└─ I/O Multiplexing → 여러 FD의 준비 상태 감시
```

Unix의 "everything is a file"은 서로 다른 자원을 일반 파일처럼 공통 FD 인터페이스로 접근할 수 있다는 관점이다. 모든 운영체제·자원이 반드시 FD 기반인 것은 아니다.

**Redirection:** `command > out.txt 2>&1`은 표준 출력을 파일로 연결하고 표준 오류도 그 대상으로 연결한다. `2>&1`은 현재 FD 1이 가리키는 열린 상태를 FD 2에도 연결한다.

**Pipe:** `cat a.txt | grep hello`는 앞 프로세스의 stdout과 뒤 프로세스의 stdin을 Pipe로 연결한다.

**Socket:** 커널이 관리하는 통신 자원, FD는 이를 참조하는 번호, Thread는 해당 FD로 I/O를 호출하는 실행 주체다.

→ [Socket 서버 I/O](../../03-네트워크/_보충학습/Socket-서버-IO.md), [I/O Multiplexing·Event Loop·Reactor](IO-Multiplexing-EventLoop-Reactor.md): FD를 활용한 통신과 다중 감시.
