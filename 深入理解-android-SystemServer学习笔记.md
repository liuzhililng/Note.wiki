有看过关于邓凡平老师的深入理解SystemServer，做下记录。最近想把深入理解android 系列书籍 看一遍，因此做下记录。  
[深入理解SystemServer---邓凡平](https://blog.csdn.net/Innost/article/details/47253091)  
SystemServer是由zygote 进程孵化而来，通过PS命令可以知道进程名称为system_server  
SystemServer的入口函数main方法
```
    /**
     * The main entry point from zygote.
     */
    public static void main(String[] args) {
        new SystemServer().run();
    }
```
接下来看run方法
```
    private void run() {
        try {
            traceBeginAndSlog("InitBeforeStartServices");
            //如果系统时间在1970之前，则将系统时间设置为1970
            if (System.currentTimeMillis() < EARLIEST_SUPPORTED_TIME) {
                Slog.w(TAG, "System clock is before 1970; setting to 1970.");
                SystemClock.setCurrentTimeMillis(EARLIEST_SUPPORTED_TIME);
            }

            //如果没有配置时区，则将时区设置为格林威治时间。0时区
            String timezoneProperty =  SystemProperties.get("persist.sys.timezone");
            if (timezoneProperty == null || timezoneProperty.isEmpty()) {
                Slog.w(TAG, "Timezone not set; setting to GMT.");
                SystemProperties.set("persist.sys.timezone", "GMT");
            }

            //设置系统语言
            if (!SystemProperties.get("persist.sys.language").isEmpty()) {
                final String languageTag = Locale.getDefault().toLanguageTag();

                SystemProperties.set("persist.sys.locale", languageTag);
                SystemProperties.set("persist.sys.language", "");
                SystemProperties.set("persist.sys.country", "");
                SystemProperties.set("persist.sys.localevar", "");
            }
            ......
            Looper.prepareMainLooper();//初始化looper
            Looper.getMainLooper().setSlowLogThresholdMs(
                    SLOW_DISPATCH_THRESHOLD_MS, SLOW_DELIVERY_THRESHOLD_MS);

            // Initialize native services. 加载动态lib库 libandroid_servers.so
            System.loadLibrary("android_servers");
            ......
            //初始化 systemContext.
            // Initialize the system context.
            createSystemContext();

            // Create the system service manager.
            mSystemServiceManager = new SystemServiceManager(mSystemContext);
            mSystemServiceManager.setStartInfo(mRuntimeRestart,
                    mRuntimeStartElapsedTime, mRuntimeStartUptime);
            LocalServices.addService(SystemServiceManager.class, mSystemServiceManager);
            // Prepare the thread pool for init tasks that can be parallelized
            SystemServerInitThreadPool.get();
        } finally {
            traceEnd();  // InitBeforeStartServices
        }

        // Start services.
        //#ifdef VENDOR_EDIT
        //RunSheng.Pei@PSW.AD.Ams.Broadcast.Optimize.1051046, 2016/09/13, Add for boot complete state record.
        SystemProperties.set("sys.oppo.boot_completed", "0");
        //#endif /* VENDOR_EDIT */
        try {
            traceBeginAndSlog("StartServices");
            startBootstrapServices();//启动关服务，如ActivityManagerServer，8.0之前应该是在startCoreServices中启动
            startCoreServices();//启动核心服务
            startOtherServices();//启动其他服务，比如systemUI ,NetworkService,WindowMangerService等
            SystemServerInitThreadPool.shutdown();
        } catch (Throwable ex) {
            Slog.e("System", "******************************************");
            Slog.e("System", "************ Failure starting system services", ex);
            throw ex;
        } finally {
            traceEnd();
        }
        ......
        // Loop forever.
        Looper.loop();//通过loop 不断循环处理消息
        throw new RuntimeException("Main thread loop unexpectedly exited");
    }
```
接下来对run方法中的几个核心方法进行分析，首先来看createSystemContext();该方法中对systemContex以及SystemUIContext进行了初始化，并且对context设置Theme ,我们也可以在此处将默认的Theme 指定为我们自己的Theme
```
    private void createSystemContext() {
        ActivityThread activityThread = ActivityThread.systemMain();
        mSystemContext = activityThread.getSystemContext();
        mSystemContext.setTheme(DEFAULT_SYSTEM_THEME);

        final Context systemUiContext = activityThread.getSystemUiContext();
        systemUiContext.setTheme(DEFAULT_SYSTEM_THEME);
    }
```
startBootstrapServices 该方法中主要是启动AMS 。
```
    /**
     * Starts the small tangle of critical services that are needed to get
     * the system off the ground.  These services have complex mutual dependencies
     * which is why we initialize them all in one place here.  Unless your service
     * is also entwined in these dependencies, it should be initialized in one of
     * the other functions.
     */
    //翻译： 此处会启动一些小批量的核心服务，由于这些服务都具有较强的相互依赖性，所以我们放在一个地方初始化他们，如果你的服务跟这里的其他服务没有相互依赖性，则他应该在startotherServices 方法中
    private void startBootstrapServices() {
        ......
        // Wait for installd to finish starting up so that it has a chance to
        // create critical directories such as /data/user with the appropriate
        // permissions.  We need this to complete before we initialize other services.
        //等待installd 服务启动，这样就会创建一些核心的目录，例如/data/user 我们需要在启动其他服务前启动完成
        Installer installer = mSystemServiceManager.startService(Installer.class);
        traceEnd();
        ......
        //启动ActivityManagerService ，通过startService(ActivityManagerService.Lifecyle.class).getService（）得到ActivityManagerService 对象。
        //ActivityManagerService.Lifecycle 继承自SystemService ，Lifecycle中持有ActivityManagerService的对象。并且在构造方法中对mService进行初始化，我们也可以通过继承AMS ，然后在初始化的时候调用new AMS的子类将AMS进行解耦
        mActivityManagerService = mSystemServiceManager.startService(
                ActivityManagerService.Lifecycle.class).getService();
        mActivityManagerService.setSystemServiceManager(mSystemServiceManager);
        mActivityManagerService.setInstaller(installer);
        traceEnd();
        //启动powerManagerService
        mPowerManagerService = mSystemServiceManager.startService(PowerManagerService.class);
        traceEnd();

        // Now that the power manager has been started, let the activity manager
        // initialize power management features.
        traceBeginAndSlog("InitPowerManagement");
        mActivityManagerService.initPowerManagement();
        traceEnd();
        ......
        // Start Carrier regionalization service
        //启动PackageManagerService
        traceBeginAndSlog("StartPackageManagerService");
        mPackageManagerService = PackageManagerService.main(mSystemContext, installer,
                mFactoryTestMode != FactoryTest.FACTORY_TEST_OFF, mOnlyCore);
        mFirstBoot = mPackageManagerService.isFirstBoot();
        mPackageManager = mSystemContext.getPackageManager();
        

        // Set up the Application instance for the system process and get started.
        将SytemServer进程加入到AMS中，由AMS来管理
        traceBeginAndSlog("SetSystemProcess");
        mActivityManagerService.setSystemProcess();
        traceEnd();
        .....
        //还有其他的一些服务，感兴趣的可以自行阅读源码
    }
```
startCoreService（）方法中启动的服务较少，暂不做分析。
startOtherServices()方法中会启动大部分服务。
```
    private void startOtherServices() {
        VibratorService vibrator = null;//振动
        IStorageManager storageManager = null;//存储管理
        NetworkManagementService networkManagement = null;//网络管理
        IpSecService ipSecService = null;
        NetworkStatsService networkStats = null;//网络状态
        NetworkPolicyManagerService networkPolicy = null;//网络策略管理
        ConnectivityService connectivity = null;//connect 
        NsdService serviceDiscovery= null;
        WindowManagerService wm = null;//窗口管理
        SerialService serial = null;
        NetworkTimeUpdateService networkTimeUpdater = null;
        CommonTimeManagementService commonTimeMgmtService = null;
        InputManagerService inputManager = null;//输入法
        TelephonyRegistry telephonyRegistry = null;
        ConsumerIrService consumerIr = null;
        MmsServiceBroker mmsService = null;
        HardwarePropertiesManagerService hardwarePropertiesService = null;
        Object wigigP2pService = null;
        Object wigigService = null;

        //初始化看门狗，后面会专门写一篇关于watchDog 
            final Watchdog watchdog = Watchdog.getInstance();
            watchdog.init(context, mActivityManagerService);
            wm = WindowManagerService.main(context, inputManager,
                    mFactoryTestMode != FactoryTest.FACTORY_TEST_LOW_LEVEL,
                    !mFirstBoot, mOnlyCore, new PhoneWindowManager());
            //#endif // COLOROS_EDIT
            ServiceManager.addService(Context.WINDOW_SERVICE, wm, /* allowIsolated= */ false,
                    DUMP_FLAG_PRIORITY_CRITICAL | DUMP_FLAG_PROTO);
            ServiceManager.addService(Context.INPUT_SERVICE, inputManager,
                    /* allowIsolated= */ false, DUMP_FLAG_PRIORITY_CRITICAL);
            traceEnd();

            traceBeginAndSlog("SetWindowManagerService");
            mActivityManagerService.setWindowManager(wm);//将wm加入AMS管理
           //调用Ams 的systemReady函数，参数为匿名函数。在该匿名函数中调用了其他服务的systeReady方法，AMS是核心服务，只有AMS准备好，才能调用其他service的systemReady方法
           mActivityManagerService.systemReady(() -> {
            //启动systemUI
            try {
                startSystemUi(context, windowManagerF);
            } catch (Throwable e) {
                reportWtf("starting System UI", e);
            }

           }，BOOT_TIMINGS_TRACE_LOG）;
           在AMS systemReady 方法中会调用 startHomeActivityLocked(currentUserId, "systemReady");方法，这时候就是启动我们的launcher界面了。
      }  
```
