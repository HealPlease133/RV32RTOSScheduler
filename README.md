\# RV32RTOSScheduler



RISC-V 기반 소형 선점형 RTOS 스케줄러 구현 프로젝트입니다.



\## 개발 환경

\- \*\*Platform:\*\* CPUlator (RV32 DE10-Lite)

\- \*\*Language:\*\* C

\- \*\*Architecture:\*\* RISC-V



\## 주요 기능



\### 1. EDF (Earliest Deadline First) 스케줄러

\- 태스크의 마감 시간(Deadline)을 기준으로 실행 순서 결정

\- 가장 빠른 마감 시간을 가진 태스크를 우선 실행

\- 주기적인 태스크 생성 및 실행 관리

\- Deadline Miss 감지 및 기록



\### 2. Priority Inversion 해결 (추가 기능)

\- Mutex를 이용한 공유 자원 접근 관리

\- Deadline Inheritance를 통한 우선순위 역전 문제 완화

\- Mutex 대기 태스크의 Deadline을 소유 태스크에 상속

\- Mutex 해제 시 대기 태스크에 소유권 이전



\## 실행 방법



1\. \[CPUlator RV32 DE10-Lite](https://cpulator.01xz.net/?sys=rv32-de10-lite)에 접속합니다.

2\. Editor의 Language를 C로 설정합니다.

3\. `rm\_sched\_hw.c` 파일의 전체 코드를 붙여 넣습니다.

4\. Settings → Debugging Checks에서 다음 항목을 비활성화합니다.

&#x20;  - Interrupt clobbered sp, ra, or bad return

&#x20;  - Interrupt clobbered a register

&#x20;  - Interrupt handler executed too long

&#x20;  - Interrupt nesting too deep

&#x20;  - Memory access to unallocated stack space

5\. Compile and Load (F5)를 실행합니다.

6\. Continue (F3)를 눌러 프로그램을 실행합니다.



\## 실행 결과 확인

\- \*\*VGA Pixel Buffer:\*\* 태스크별 실행 상태 그래프

\- \*\*JTAG UART:\*\* 태스크 생성, 문맥 교환 및 실행 기록

\- \*\*Seven-segment Display:\*\* 태스크별 실행 표시

