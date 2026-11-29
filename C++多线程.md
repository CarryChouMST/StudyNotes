# C++多线程

## 基础方法与工具

- std::thread::hardware_concurrency()——获取硬件支持并发数

- C++使用std::thread提供多线程能力，为了保证线程安全，一般线程在进行执行时，需要申请互斥锁(std::mutex)

- std::mutex，锁是一个对象，该对象提供了lock、unlock等接口实现对数据的锁定保护。为了更方便的管理锁的lock,unlock的时机，提供了std::lock_guard管理，构造时调用mutex.lock，析构时调用std::mutex.unlock.**std::mutex对象将lock和unlock之间的代码变为了全局唯一，一个线程调用到该代码后就拥有了该全局性。**

- std::mutex、std::recursive_mutex这些，等于类似RAII的思想，把锁对象生命周期期间的逻辑总体视为一个大的原子对象。

- `notify_one()`与`notify_all()`常用来唤醒阻塞的线程。***`notify_one()：`***因为只唤醒等待队列中的第一个线程；不存在锁争用，所以能够立即获得锁。其余的线程不会被唤醒，需要等待再次调用`notify_one()`或者`notify_all()`。`**notify_all()**：`会唤醒所有等待队列中阻塞的线程，存在锁争用，只有一个线程能够获得锁。其余未获取锁的线程会继续尝试获得锁(类似于轮询)，而**不会再次阻塞**。

- std::atomic<...> （atomic原子的），`std::atomic`是C++11标准库中提供的一个模板类，用于在多线程编程中进行原子操作。原子操作是指那些在执行过程中不会被中断的操作，它们在多线程环境下能够避免竞态条件。 `std::atomic`提供了一种高效且方便的方法来实现多线程中的原子操作，**避免了显式使用锁的复杂性和潜在的性能开销**。在需要对共享变量进行简单读写或基本算术操作时，`std::atomic`是一个非常有用的工具。

- std::atomic<>模板和volatile的区别与联系：

  - 在其他编程语言中（比如，Java和C#），`volatile`是有并发含义的，即使在C++中，有些编译器（早期的VC++）在实现时也将并发的某种含义加入到了`volatile`关键字中（但仅仅是在用那些编译器时）。

  - 对于并发使用std::atomic，对于特殊内存使用volatile。总的来说，**volatile不保证操作的原子性以及对代码重排顺序没有足够限制**。

  - std::atomic<>的实例化提供了一种在其他线程看来操作是原子性的的保证。一旦`std::atomic`对象被构建，在其上的操作表现得像操作是在互斥锁保护的关键区内，但是通常这些操作是**使用特定的机器指令**实现，这比锁的实现更**高效**。

  - 数据竞争的定义是同时存在多个readers和writers读取没有`std::atomic`或者互斥锁保护的内存。volatile只保证编译器每次取数据都从内存中取，但不保证不同线程对该数据的读写操作的原子性，比如：

    ~~~cpp
    // volatile
    volatile int vi(0);             //初始化vi为0
    vi = 10;                        //设置vi为10 
    std::cout << vi;                //读vi的值
    ++vi;                           //递增vi到11
    --vi;                           //递减vi到10
    // 在A线程读取vi值时，有可能在其他线程已经将vi修改为其他值了，这四条针对vi的读改写操作并没有被包装保证原子性。
    // 每个自增操作包括了读取vi的值，增加读取的值，然后将结果写回到vi。即使是这三个操作对于volatile对象不能保证原子执行，所以可能Thread1读取vc的值，是0。Thread2读取vc的值，还是0。Thread1将读到的0加1，然后写回到vc。Thread2将读到的0加1，然后写回到vc。
    
    // atomic
    std::atomic<int> ai(0);         //初始化ai为0
    ai = 10;                        //原子性地设置ai为10
    std::cout << ai;                //原子性地读取ai的值
    ++ai;                           //原子性地递增ai到11
    --ai;                           //原子性地递减ai到10
    // 保证A线程针对ai的所有操作被包装成为一个原子，不会在操作过程中，被其他线程修改ai的值
    ~~~

  - std::atomic能保证**顺序一致性**。在\<atomic\>中定义了几种内存序模型。

    - memory_order_acquire：获得操作，在读取某原子对象时，当前线程的任何后面的读写操作都不允许重排到这个操作的前面去，并且其他线程在对同一个原子对象释放之前的所有内存写入都在当前线程可见
    - memory_order_release：释放操作，在写入某原子对象时，当前线程的任何前面的读写操作都不允许重排到这个操作的后面去，并且当前线程的所有内存写入都在对同一个原子对象进行获取的其他线程可见
    - memory_order_acq_rel：获得释放操作，一个读‐修改‐写操作同时具有获得语义和释放语义，即它前后的任何读写操作都不允许重排，并且其他线程在对同一个原子对象释放之前的所有内存写入都在当前线程可见，当前线程的所有内存写入都在对同一个原子对象进行获取的其他线程可见
    - memory_order_seq_cst：顺序一致性语义，对于读操作相当于获取，对于写操作相当于释放，对于读‐修改‐写操作相当于获得释放，**是所有原子操作的默认内存序**（除此之外，顺序一致性还保证了多个原子量的修改在所有线程里观察到的修改顺序都相同；我们目前的讨论暂不涉及多个原子量的修改）

- 单线程和多线程的取舍，是根据硬件资源成本以及程序维护成本的权衡。

  - **单线程**
    -  **简单**：单线程编程更为简单，没有线程同步的问题，代码也更容易理解和维护。
    -  **资源浪费**：在现代多核处理器上，单线程程序只会使用一个CPU核心，而其他核心可能闲置，导致资源浪费。
  - **多线程的资源利用**：
    - **并行执行**：多线程程序可以利用多个CPU核心，提升计算速度和资源利用率。
    - **复杂性**：多线程编程增加了代码复杂性，需要处理线程同步、竞态条件、死锁等问题。

- std::future与async异步编程：

  - std::future是一个类模板（需要类型来实例化），存放了线程入口函数的返回结果。

  - std::promise也是一个类模板，可以基于std::promise实现线程之间的数据传输。

  - std::thread启动的线程不容易获取线程的计算结果；thread启动的线程如果抛出了异常，**且没有被线程本身处理时，会导致整个应用程序终止**；**std::future可以很方便地获取线程的执行结果，如果线程抛出了异常，std::future可以将异常转移到另一个线程中，让另一个线程来处理异常。**

  - [std::promise](https://links.jianshu.com/go?to=https%3A%2F%2Fzh.cppreference.com%2Fw%2Fcpp%2Fthread%2Fpromise) 和 [std::future](https://links.jianshu.com/go?to=https%3A%2F%2Fzh.cppreference.com%2Fw%2Fcpp%2Fthread%2Ffuture) 是 C++ 进行单向数据传递的一种方式。[std::promise](https://links.jianshu.com/go?to=https%3A%2F%2Fzh.cppreference.com%2Fw%2Fcpp%2Fthread%2Fpromise) 是数据的输入端，[std::future](https://links.jianshu.com/go?to=https%3A%2F%2Fzh.cppreference.com%2Fw%2Fcpp%2Fthread%2Ffuture) 是数据的输出端。同一个线程或者另一个线程将线程函数的计算结果放入到std::promise中，而std::future可以获取std::promise中存储的线程计算结果。因此，std::promise是线程计算结果的输入端，std::future是线程计算结果的输出端。

  - 使用std::promise需要注意的是：**`set_value`只能被调用一次，多次调用会抛出`std::future_error`异常**。事实上`std::promise::set_xxx`函数会改变std::promise的状态为ready，再次调用时发现状态已要是reday了，则抛出异常。

    `std::promise`实例是可以`MoveConstructible`(移动构造)和`MoveAssignable`(移动赋值)，但是不能`CopyConstructible`(拷贝构造)和`CopyAssignable`(拷贝赋值)。

  - std::future通过get()获取线程执行结果，如果线程尚未执行结束，对get()的调用将阻塞，直到该结果可以被获取。

    std::future可以先通过调用wait_for()方法，查询结果是否可用来避免阻塞。

    std::future只能调用一次get()成员函数来获取结果，继续调用多次会引发异常。

  - ==std::future这些东西都是主线程调，服务于线程之间的必要的同步，保证线程安全。==

  - ~~~cpp
    #include <iostream>
    #include <future>
    #include <chrono>
    
    // 定义一个异步任务
    std::string fetchDataFromDB(std::string query) {
        // 模拟一个异步任务，比如从数据库中获取数据
        std::this_thread::sleep_for(std::chrono::seconds(5));
        return "Data: " + query;
    }
    
    int main() {
        // std::async 是一个用于异步执行函数的模板函数，它返回一个 std::future 对象，该对象用于获取函数的返回值。
        // 使用 std::async 异步调用 fetchDataFromDB
        std::future<std::string> resultFromDB = std::async(std::launch::async, fetchDataFromDB, "Data");
    
        // 在主线程中做其他事情
        std::cout << "Doing something else..." << std::endl;
    
        // 从 future 对象中获取数据
        std::string dbData = resultFromDB.get();
        std::cout << dbData << std::endl;
    
        return 0;
    }
    ~~~

- std::lock_guard和std::mutex 的用法:

  - 二者均属于C++11的特性, std::mutex表示互斥锁的类, 而std::lock_guard是对锁在作用域内增加和销毁的监视，可以用std::mutex实例化

  - std::mutex属于C++11中对操作系统锁的最常用的一种封装，可以通过lock、unlock等接口实现对数据的锁定保护。

  - std::lock_guard是C++11提供的锁管理器，可以管理std::mutex，也可以管理其他常见类型的锁。

    std::lock_guard的对锁的管理属于RAII风格用法(Resource Acquisition Is **Initialization**)，在**构造函数**中自动绑定它的互斥体并加锁，在**析构函数**中解锁，大大减少了死锁的风险。

  - std::mutex的成员函数

    - 构造函数，std::mutex不允许拷贝构造，也不允许 move 拷贝，最初产生的 mutex 对象是处于 unlocked 状态的。
    - lock()，调用线程将锁住该互斥量。线程调用该函数会发生下面 3 种情况：(1). 如果该互斥量当前没有被锁住，则调用线程将该互斥量锁住，直到调用 unlock之前，该线程一直拥有该锁。(2). 如果当前互斥量被其他线程锁住，则当前的调用线程被阻塞住。(3). 如果当前互斥量被当前调用线程锁住，则会产生死锁(deadlock)。
    - unlock()， 解锁，释放对互斥量的所有权。
    - try_lock()，尝试锁住互斥量，如果互斥量被其他线程占有，则当前线程也不会被阻塞。线程调用该函数也会出现下面 3 种情况，(1). 如果当前互斥量没有被其他线程占有，则该线程锁住互斥量，直到该线程调用 unlock 释放互斥量。(2). 如果当前互斥量被其他线程锁住，则当前调用线程返回 false，而并不会被阻塞掉。(3). 如果当前互斥量被当前调用线程锁住，则会产生死锁(deadlock)。

- 【std::thread detach()与join()】detach和join都可以被用于启动被调线程，区别在于两者是否阻塞主调线程.

- 【生成唯一线程ID】

  ```
  static std::atomic<int32_t> _threadId(LANE_RENDER_THREAD_ID + 1);
  return _threadId.fetch_add(1);
  ```

  


## 线程与CPU核

- CPU核：每个核心一次可以执行一个线程，现在高性能核心可以有超线程技术，但移动soc没有。
- 线程：线程是操作系统调度的执行单位，每个线程不必单独占据核心。CPU会在多个线程之间快速切换执行权，这就是并发和并行的区别。
- 本质上CPU核是设备的计算能力单位，线程是一个子任务，线程数多于CPU核的意义在于，有些线程可能会被网络I/O, 磁盘读写、信号量等阻塞。此时本地的计算能力可以切换任务（线程）继续执行。
- 线程多核少的调度特点：
  - I/O密集型任务(比如网络请求、UI事件)可以用很多线程，因为大部分是被阻塞的状态，
  - CPU密集型任务（比如视频编码、复杂数学计算）即使开很多线程、核也不够，反而可能出现上下文切换开销而变慢。
  - Scheduler会根据优化线(实时、后台、interactive)核Qos(Quality of Service)抢占执行。

## 线程与内存

- 线程间传递资源时，注意不要传递某个栈上拿到的裸指针，因为无法控制资源的释放顺序。
- Std::shared_ptr本身的引用计数增加/减少时原子操作，线程安全。但是对象本身并不线程安全，不能同时多线程读写统一对象的内容。
- 想避免复制资源，但是不想传递shared_ptr后导致生命周期难以追踪
  - 1、用shared_ptr + weak_ptr，主线程管理资源，其他线程只持有weak_ptr，需要用时lock()
  - 主线程拥有唯一所有权，线程间传资源ID，不共享对象本身，其他线程通过ID从一个线程安全的资源池获取
  - 如果对象只读，用shared_ptr。