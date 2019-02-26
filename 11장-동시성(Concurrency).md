## Item 78 : 공유하는 가변 데이터에 접근 시 동기화하자
 - synchronized 키워드를 사용하면, 어느 한 시점에 하나의 thread만이 메소드나 블록을 실행하게 할 수 있다. 
 - 하나의 thread 가 객체에 대한 조작을 하고 있는 순간에 다른 thread 가 조작을 하면 안 된다.
 - 불안정 상태의 객체를 노출시키지 않아야 한다. -> 그냥 Immutable 가자.
 - long, double 를 제외한 (Primitive Type) 변수는 원자성을 보장한다.
 - synchronized 는 성능비용이 큰 기능이나, 필요 한 곳에서는 사용해야 한다.
 - volatile 키워드는 상호배타(lock)를 수행하지 않게 해 주나, 신중하게 사용해야 한다.
 - volatile은 컴파일러가 특정 변수에 대해 optimizer가 caching을 적용하지 못하도록 하는 키워드.
 - multi-thread에서 while문 이나 for문이 optimizer에 의해 cache를 사용하는데, 변수 변경을 감지하지 못할 수 있습니다. 즉 동기화 문제가 발생 할 수 있습니다.
 - 정책으로 해결하는 방법 : 공유하는 데이터는 불변. 가변 데이터의 사용은 단일 thread Scope 로 제한.
 - 장점만을 취한 강화버젼 atomicLong, atomicDouble -> 그래도 Primitive 보다는....
 
 
## Item 79 : 지나친 동기화는 피하자.
 - 자바의 Lock은 재진입성(reentrant)을 가지므로 주의 해야 한다. 변수의 안정성을 해칠 수 있다.
 - 동시성 지원 컬렉션(concurrent collection) : CopyOnWriteArrayList - 쓰기 연산에 대해, Lock 이 필요없이 매번 새로운 복사본을 만들어 처리한다. (ArrayList보다 느리다)
 - 일반적으로, 동기화된 블록 내부에서는 가능한 적은 양의 일을 처리해야 한다.
 - mulitcore 구동환경에서는 lock 비용이 상대적으로 더욱 높아졌다. lock 잡고 thread 동작을 남발하지 말자.
 - !!!??? ThreadSafe, unSafe 객체 중 어떤것을 사용해야 할지 모호하다면, 일단 unSafe 객체를 사용하자. 작성한 코드가 unSafe 하다고 문서에 명기하자.
 
## Item 80 : thread group 보다는 executor, Task, Stream 을 사용하자.
 - JDK 1.5 부터 Executor Framework 가 추가
 ExecutorService executor = Executors.newSingleThreadExecutor();
 executor.execute(runnable);
 executor.shutdown();
 Executors.newCachedThreadPool(); -> onDemend 방식. 가용 thread가 없으면 추가 생성
 Executors.newFixedThreadPool();
 - Runnable 과 유사한 Callable (반환값을 가진다)
 - java.util.Timer 를 대체하는 ScheduledThreadPoolExecutor
 
## Item 81 : wait 와 notify 대신 동시성 유틸리티를 사용하자.
 - wait 와 notify를 올바르게 사용하기 어렵다면, 그 대신에 고수준 동시성 유틸리티를 사용해야 한다.
 - (뜬금없이) 동시적 컬렉션에는 lock을 걸 필요가 없다.
 - BlockiongQueue - take 메소드는 큐의 맨 위 요소를 반환하며, 큐가 비어 있다면 대기한다. 작업 queue로 활용된다.
 - Synchronizer - Thread 가 다른 Thread를 대기시킬 수 있게 해주는 객체. CountDownLatch, Semaphore, CyclicBarrier, Exchanger
 
## Item 82 : thread-safe를 문서화 하자
 - javaDoc….
 - immutable - 불변. 동기화 필요 없음.
 - unconditionally thread-safe - 가변객체이나, 내부적으로 동기화 처리 잘 하고 있음
 - conditionally thread-safe - 안전한 동시적 사용을 위해 일부 메소드에서 외부 동기화를 필요로 함.
 - not thread-safe - 외부에서 동기화가 필요함
 - therad hostile - 없는 샘 치자.
 
## Item 83 : lazy initialization 를 분별력 있게 사용하자
 - 굳이 lazy initialization 할 필요가 있을까?
 - 초기화 검사 방법에 대한 여러가지 이디엄이 있지만, 싱글턴이 최고다 -_-
 
## Item 84 : thread scheduler에 의존하지 말자.
 - thread scheduler 정확성이나 성능에 대한 보장은 다른 H/W에서는 동일하게 동작하지 않을 가능성이 높다.