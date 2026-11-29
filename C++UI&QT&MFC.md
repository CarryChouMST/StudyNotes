# MFC相关

- AfxMessageBox是MFC框架提供的全局消息处理函数，有多个重载形式。会类似弹一个这种窗。![image-20250303165233090](/Users/zhoukailei/Desktop/笔记文件/StudyNotes/.C++相关/image-20250303165233090.png)

- 就像基于PyQt写一个应用程序时，使用QApplication创建一个app应用实例，并通过QApplication中提供的exec_方法可以实现启动应用程序，并显示窗口。在使用基于MFC的C++语言写应用程序时，同样首先需要从CWinApp中派生一个类型。

- 【主应用程序】MFC的启动运行流程为：首先启动程序，然后进行CRT（C run-time library C运行时库）初始化（堆区和全局变量等），然后全局变量分配地址，最后调用MFC应用程序的入口程序tWinMain()。在tWinMain中会缓存程序中定义的CWinApp继承类型全局变量的地址，然后调用虚函数InitInstance(); 之后会进入主线程消息循环。

- CRT的作用：CRT在程序入口函数之前就已经初始化所有全局对象，这些对象会被放入数据段或BSS端中，链接器会记录这些全局对象的地址。CRT中进行初始化时，包括分配对战、初始化全局变量（基于确定的地址堆全局变量赋值。）

- 编译器在生成目标文件时，当遇到CMyApp theApp(CMyApp为CWinApp的派生)时，会将这个全局变量放在.data或.bss段中，并为其分配一个符号名(一般是_theApp)。链接器会将多个.obj合并成一个.exe, 同时解决符号引用（比如函数调用、全局变量访问等），以及**确定每个全局变量的最终内存地址。【链接器并不关心类型，只负责符号的地址匹配，此时这个地址分配只是会被记录在exe文件的头部中（有点像走后门保送），但真正的内存分配还是在CRT初始化中】**

- MFC运行机制本质上以来编译器、链接器和可执行文件exe三方的底层写作协议。这个过程是静态的、确定性的，在编译和链接阶段完成的，不是运行时动态查找的。编译时编译器就特殊标记CWinApp继承对象，链接器拿到这个对象的符号并确定地址，最后tWinMain里面找链接器那这个符号并缓存。

- 【窗口】MFC的主窗口在CWinApp::InitInstance中创建，并通过m_pMainWnd成员变量保存，主窗口应该是CDialog的派生类型。在主窗口的构造函数中，可以塞很多个性化的窗口按钮，并提供丰富的槽函数实现功能。

- 【表CListCtrl】CListCtrl::GetFirstSelectedItemPosition()为所有已选项中，第一个选中项的位置；而一般搭配GetNextSelectedItem，该方法提供用来拿到指定位置的索引。

- 【菜单CMenu】在MFC窗口中添加右键相应，本质上可以在.rc资源中添加menu，在menu资源中填写资源ID号和相应函数。另外为了让用户选择的指令起作用，还要在对话框的cpp中添加菜单与响应函数的关联

  ~~~cpp
  ON_COMMAND(ID_32772, &CtestMenuDlg::OnSaveBaseImg)
  ~~~

  同时在管理类中声明和定义响应函数。

- 【MFC添加图片】添加图片一般是指定路径后，使用Window API的LoadImage从指定路径加载一个图像资源，包括位图(bitmap)、图标(icon)和光标(cursor)。该LoadImage会返回一个句柄，MFC的CBitMap对象提供了Detach和Attach方法来管理对象与HBITMAP句柄的联系，具体的Attach建立，Detach取消。

- 【MFC右键】要使用MFC的右键做自定义的事，可以在主窗口的Dialog的给定消息处理函数afx_msg void OnRButtonDown(Guint32 nFlags, CPoint point);，里面处理自己希望处理的事。

- 【添加交互】MFC添加交互资源可以直接用VS的资源视图，点进去.rc文件会有资源编辑器，里面会同步修改.rc和.h资源文件。点开对应的Dialog后，在左边的工具箱可以拖入对应的控件，右键设置其名称等属性。

  然后基于.rc中Button对应的宏添加按钮的槽函数。

  ![image-20251010135055060](C:\Users\zhoukailei\Desktop\StudyNotes\.C++相关\image-20251010135055060.png)

- 【添加dialog后的交互】dialog是一个封装好的对话框样式，到代码中还需要创建以及设置交互行为。因此可以在其他的大dialog或者主初始化中执行创建new出来，同时设置好new出来对象对应的ID，会自动链接上设置的样式。后面在onInitDialog中设置里面要放置的内容，包括表等内容。

# QT相关


- 【QT计时器】 `QTimer` 是 Qt 框架中用于计时的类，用于在指定的时间间隔后触发事件或信号。其用法示例如下：

  ~~~cpp
  // 创建一个 QTimer 对象
  QTimer *timer = new QTimer(this);
  
  // 连接超时信号到相应的槽函数
  connect(timer, &QTimer::timeout, this, &YourClass::onTimeout);
  
  // 启动计时器，每 1000 毫秒（1 秒）触发一次超时信号
  timer->start(1000);
  
  timer->remainingTime();
  
  // 停止计时器
  timer->stop();
  
  // 调用start会开始计时，每间隔一定事件会触发超时信号
  // 调用stop会停止计时
  // remainingTime是距离下次超时的剩余事件
  // setSingleShot用于设置是否单次触发
  ~~~

- 【QT多线程，QThread】QThread是服务于多线程的类，QThread::currentThreadId()拿到当前线程id。

- 【QT多线程】使用move to thread(threadId)可以将对象移动到某个线程里

- 【QT框架】QT采用Model/View架构，分为模型、视图和委托，目的是将数据的存储和显示分离。模型Model与内存上的原始数据交流，视图从View中取数据，委托Delegate定制特殊的显示效果。常用的View控件是QTableView，QTreeView（显示关联层次数据（**树状扩展式，比如不同类型的类型属性**））；常用的Model类型为QStandardItemModel。(model专门管理数据，每个数据包括像QTreeView的表头这些也都由model管理)

- 【基础对象】

  - qDebug()是QT调bug的工具

  - 通过new` `QThread()可以new一个新线程，调用start方法启动

  - QObject::connect(定时器boss1, SIGNAL(timeout()), &w1, SLOT(run()));通过connectxi信号槽可以将定时器和worker连接

  - connect函数

    - static QMetaObject::Connection connect(const QObject *sender, const char *signal, const QObject *receiver, const char *member, Qt::ConnectionType = Qt::AutoConnection);

    - 函数参数详解：第一个参数sender为发送对象；第二个参数为发送对象里面的一个信号；第三个参数为接收对象；第四个参数为接收对象里面的槽函数。一般我们使用发送者触发信号，然后执行接收者的槽函数。

    - e.g. connect(client, SIGNAL(subscribed(const QString&)), this, SLOT(onMQTT_subscribed(const QString&))) 信号参数用SIGNAL包含，槽函数用SLOT包含，然后再头文件中添加槽函数

      ~~~cpp
      private slots:
      	void onMQTT_subscribed(const QString &topic);
      ~~~


    - QTreeView是QT中的树空间，最简单的显示效果如图，[img](.C++相关/image-20241121101045988.png)，首先基于视图构建一个model，`QStandardItemModel* model = new QStandardItemModel(ui->treeView);`一级节点直接使用 appendRow 方法添加到model上，次级节点则是添加到第一个父级节点上，依次构成父子关系树。