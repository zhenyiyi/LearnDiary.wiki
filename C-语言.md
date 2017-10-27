### 1、 atexit函数
      
    #include <stdlib.h>
	void func1()
	{
	    printf("The process is done...\n");
	}
	void func2()
	{
	    printf("Clean up the processing\n");
	}
	void func3()
	{
	    printf("Exit sucessful..\n");
	}
	int main(int argc, const char * argv[]) {
	    atexit(func1);
	    atexit(func2);
	    atexit(func3);
	    printf("AA\n");
	    for (int i=0; i<30000; i++) {
	         usleep(200);
	    }
	    printf("BB\n");
	    return 0;
	}



**我们可以看到atexit函数的调用顺序是和登记顺序相反的.**
> atexit函数的用途也是比较广泛的：可以按照你予设的顺序摧毁全局变量（类），例如有个log类，你在其它的全局类里也有可能调用到Log类写日志。所以log 类必须最后被析构 。假如没有规定析构顺序，那么程序在退出时将有可能首先析构log类，那么其它的全局类在此时将无法正确写日志。 把数据写回文件, 删除临时文件, 这才是真正有用的.

### 2、程序启动的调用函数

	#ifdef _cplusplus
	extern "C" {
	#endif
	
	    inline int boot_run_atstartup(void(*func)(void)){ func(); return 0;}
	    
	    inline int boot_run_atexit(void(*func)(void)){func(); return 0;};
	    
	#ifdef _cplusplus
	}
	#endif
	
	#define BOOT_RUN_ATSTARTUP(func) static int anonymous_boot_run_atstartup##func = boot_run_atstartup(func)
	#define BOOT_RUN_ATEXIT(func) static int anonymous_boot_run_atexit##func = boot_run_atexit(func)


### 3、在 main 之前和之后执行的函数

	//在main函数之前执行
	static  __attribute__((constructor)) void before()
	{
	    
	    printf("Hello\n");
	}
	//在main函数之后执行
	static  __attribute__((destructor)) void after()
	{
	    printf(" World!\n");
	}

### 4、更简洁的App启动和App销毁调用函数 -- 静态变量
	
	static struct App {
	    App(){
	        printf("init");
	    };
	    ~App(){
	        printf("end");
	    };
	}sg_App;