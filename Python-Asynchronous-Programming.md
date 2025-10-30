# 파이썬 비동기 프로그래밍 🐍
## `asyncio` Library, `async`, `await` 
(출처 : https://www.daleseo.com/python-asyncio/)

Javascript 를 다뤄 보았다면 async / await 에 익숙할 텐데요,
파이썬에도 async / await 이 있고, asyncio 라이브러리를 사용합니다.

def 키워드로 선언하는 모든 함수는 파이썬에서 기본적으로 동기 방식으로 동작한다고 생각하시면 됩니다.

예를 들어, 다음과 같이 선언된 함수는 동기 함수입니다.
```python
def do_sync():
    pass
```

기존 def 키워드 앞에 `async` 키워드까지 붙이면 이 함수는 비동기 처리되며, 이러한 비동기 함수를 파이썬에서는 코루틴(coroutine)이라고도 부릅니다.
```python
async def do_async():
    pass
```
이러한 비동기 함수는 일반 동기 함수가 호출하듯이 호출하면 coroutine 객체가 리턴됩니다.
```python
do_async() # <coroutine object do_async at 0x1038de710>
```

따라서 비동기 함수는 일반적으로 `async` 로 선언된 다른 비동기 함수 내에서 `await` 키워드를 붙여서 호출해야 합니다.
(await 는 비동기 함수나 코루틴의 실행을 일시 중단하고 다른 작업을 처리할 수 있도록 합니다.)
```python
async def main_async():
    await do_async()
```

`async` 로 선언되지 않은 일반 동기 함수 내에서 비동기 함수를 호출하려면 `asyncio.run` 을 이용합니다.
```python
asyncio.run(main_async())
```

## Coroutine?
(출처 : https://dojang.io/mod/page/view.php?id=2418)
일반적으로 메인 함수는 서브 루틴을 호출한 뒤 서브 루틴의 작업이 끝날 때까지 기다립니다.
만약 서브 루틴이 파일 I/O 내지 대용량 파일 다운로드와 같은 작업을 수행한다면
우리는 서브 루틴이 작업을 마칠 때까지 기다려야 하죠.

이 기다림을 코루틴 (Coroutine : Cooperative routine) 이 보완해 주는데요,
메인 루틴과 서브 루틴처럼 종속된 관계가 아니라 서로 대등한 관계이며 특정 시점에 상대방의 코드를 실행합니다.

이처럼 코루틴은 함수가 종료되지 않은 상태에서 메인 루틴의 코드를 실행한 뒤 다시 돌아와서 코루틴의 코드를 실행합니다. 따라서 코루틴이 종료되지 않았으므로 코루틴의 내용도 계속 유지됩니다.
일반 함수를 호출하면 코드를 한 번만 실행할 수 있지만, 코루틴은 코드를 여러 번 실행할 수 있습니다.

## Example

### 비동기를 적용하지 않은 경우
`find_users_sync(n)` 함수가 순차적으로 실행됩니다.
```python
import time

def find_users_sync(n):
    for i in range(1, n + 1):
        print(f'{n}명 중 {i}번 째 사용자 조회 중 ...')
        time.sleep(1)
    print(f'> 총 {n} 명 사용자 동기 조회 완료!')

def process_sync():
    start = time.time()
    find_users_sync(3)
    find_users_sync(2)
    find_users_sync(1)
    end = time.time()
    print(f'>>> 동기 처리 총 소요 시간: {end - start}')

if __name__ == '__main__':
    process_sync()
```
#### 실행결과
```python
3명 중 1번 째 사용자 조회 중 ...
3명 중 2번 째 사용자 조회 중 ...
3명 중 3번 째 사용자 조회 중 ...
> 총 3 명 사용자 동기 조회 완료!
2명 중 1번 째 사용자 조회 중 ...
2명 중 2번 째 사용자 조회 중 ...
> 총 2 명 사용자 동기 조회 완료!
1명 중 1번 째 사용자 조회 중 ...
> 총 1 명 사용자 동기 조회 완료!
>>> 동기 처리 총 소요 시간: 6.021384954452515
```

### 비동기를 적용한 경우
- 참고
    - task 를 만드는 함수는 크게 3가지로, 파이썬 공식 문서에서는 
    - 고수준 asyncio.create_task() 함수를 사용하거나
    - 저수준 loop.create_task() 나 ensure_future() 함수를 사용하도록 권고하고 있습니다.

```python
import time
import asyncio

# async -> 비동기 함수로 변경
async def find_users_async(n):
    for i in range(1, n + 1):
        print(f'{n}명 중 {i}번 째 사용자 조회 중 ...')
        # asyncio.sleep 이 비동기 함수이므로 await 추가
        await asyncio.sleep(1)
    print(f'> 총 {n} 명 사용자 비동기 조회 완료!')

# async -> 비동기 함수로 변경
async def process_async():
    start = time.time()
    # asyncio.wait : 함수 호출을 알아서 스케줄링하여 비동기로 호출
    await asyncio.wait([
        # asyncio 모듈의 wait() 함수에 넘겨지는 coroutines(코루틴)이 명시적으로 tasks(태스크)로 전달되어야 하므로
        # asyncio.create_task() 함수를 사용하여 각 코루틴을 태스크로 변환해야 합니다.
        # 태스크 : 코루틴을 동시에 예약하는 데 사용.
        # 코루틴이 asyncio.create_task()와 같은 함수를 사용하여 태스크로 싸일 때 코루틴은 곧 실행되도록 자동으로 예약됨.
        asyncio.create_task(find_users_async(3)),
        asyncio.create_task(find_users_async(2)),
        asyncio.create_task(find_users_async(1)),
    ])
    end = time.time()
    print(f'>>> 비동기 처리 총 소요 시간: {end - start}')

if __name__ == '__main__':
    asyncio.run(process_async())
```

주석을 다시 정리하면,
1. 모든 함수 앞에 async 를 붙여서 비동기 함수로 바꿔 주고
2. 비동기 함수를 호출할 때 함수 앞에 await 를 붙여 주고
3. 코루틴으로 실행할 함수는 asyncio.create_task() 로 감싸서 task 로 변환해 주고
4. task 들을 asyncio.wait([task1, task2...]) 에 넣어서 알아서 스케줄링되어 비동기적으로 호출되게 하고
5. 메인에서 asyncio.run() 를 이용해 가장 먼저 실행되어야 할 비동기 함수를 호출합니다.
(async 로 선언되지 않은 일반 동기 함수, 즉 메인 함수 내에서 비동기 함수를 호출하기 위해.)

#### 실행 결과
```python
3명 중 1번 째 사용자 조회 중 ...
2명 중 1번 째 사용자 조회 중 ...
1명 중 1번 째 사용자 조회 중 ...
3명 중 2번 째 사용자 조회 중 ...
2명 중 2번 째 사용자 조회 중 ...
> 총 1 명 사용자 비동기 조회 완료!
3명 중 3번 째 사용자 조회 중 ...
> 총 2 명 사용자 비동기 조회 완료!
> 총 3 명 사용자 비동기 조회 완료!
>>> 비동기 처리 총 소요 시간: 3.0031800270080566
```
------
참고 사이트 : [python 비동기](https://velog.io/@judy_choi/python-%EB%B9%84%EB%8F%99%EA%B8%B0%EB%A5%BC-%EB%BF%8C%EC%85%94%EB%B3%B4%EC%9E%90)