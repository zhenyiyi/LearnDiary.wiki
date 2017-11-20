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




### 5、pthread_key的使用
  > 函数 pthread_key_create() 用来创建线程私有数据。
  >该函数从 TSD 池中分配一项，将其地址值赋给 key 供以后访问使用。
   第 2 个参数是一个销毁函数，它是可选的，可以为 NULL，为 NULL 时，则系统调用默认的销毁函数进行相关的数据注销。
   如果不为空，则在线程退出时(调用 pthread_exit() 函数)时将以 key 锁关联的数据作为参数调用它，以释放分配的缓冲区，或是关闭文件流等。
 
  >不论哪个线程调用了 pthread_key_create()，所创建的 key 都是所有线程可以访问的，但各个线程可以根据自己的需要往 key 中填入不同的值，相当于提供了一个同名而不同值的全局变量(这个全局变量相对于拥有这个变量的线程来说)。
 
  >注销一个 TSD 使用 pthread_key_delete() 函数。该函数并不检查当前是否有线程正在使用该 TSD，也不会调用清理函数(destructor function)，而只是将 TSD 释放以供下一次调用 pthread_key_create() 使用。在 LinuxThread 中，它还会将与之相关的线程数据项设置为 NULL

  >C++中的explicit关键字只能用于修饰只有一个参数的类构造函数, 它的作用是表明该构造函数是显示的, 而非隐式的, 跟它相对应的另一个关键字是implicit, 意思是隐藏的,类构造函数默认情况下即声明为implicit(隐式).

[pthread_key_create_1](http://www.cnblogs.com/klcf0220/p/5807148.html)
 
[pthread_key_create_2](http://www.jianshu.com/p/d52c1ebf808a)
 
[explicit](http://www.cnblogs.com/ymy124/p/3632634.html)
     
**详见 LearnBoost/tss.cpp**
      
### 6、Apple Mach-O Linker (Id) Error 
> Linker command failed with exit code 1 (use -v to  see invocation)
     

1. .hpp .h 文件define变量  **.h 文件只能声明变量和函数**


### 7、Map 用法

[C++中的STL中map用法详解](http://www.cnblogs.com/fnlingnzb-learner/p/5833051.html)


### 8、C++中inl文件的妙用
  > inl文件介绍 
  
  > inl文件是内联函数的源文件。内联函数通常在C++头文件中实现，但是当C++头文件中内联函数过多的情况下，我们想使头文件看起来简洁点，能不能像普通函数那样将内联函数声明和函数定义放在头文件和实现文件中呢？当然答案是肯定的，具体做法将是：将内联函数的具体实现放在inl文件中，然后在该头文件末尾使用#include引入该inl文件.  [C++中inl文件的妙用](http://hahaya.github.io/inline-file-in-cplusplus/)
  
 **__inl.hpp**
 		
 		#ifndef __inl_hpp
		#define __inl_hpp
		
		#include <stdio.h>
		
		template <typename T>
		T maxValue(T& t1, T& t2);
		
		#include "__inl.inl"
		
		#endif /* __inl_hpp */
		

		
**__inl.inl**


		#include "__inl.hpp"
		
		template <typename T>
		T maxValue(T& t1, T& t2){
		    return t1 > t2 ? t1 : t2;
		}
	
**main.c**

		 int a=5;
	    int b=10;
	    int ret1 = maxValue(a, b);
	    std::cout << ret1 << std::endl;
 
 ### 8、 C++ virtual 的使用
 > 在面向对象的C++语言中，虚函数（virtual function）是一个非常重要的概念。因为它充分体现了面向对象思想中的继承和多态性这两大特性。虚函数最关键的特点是“动态联编”，它可以在运行时判断指针指向的对象，并自动调用相应的函数。
 	
 	class Parent {
	public:
	    void f();
	    virtual void g();
	};

	class Child : public Parent {	    
	public:
	    void f();
	    void g();
	};
	
	
	
	#include "__Virtual.hpp"


	void Parent::f(){
	    printf("Parent %s-%d\n",__FUNCTION__,__LINE__);
	}
	
	void Parent::g(){
	    printf("Parent %s-%d\n",__FUNCTION__,__LINE__);
	}
	
	void Child::f(){
	    printf("Child %s-%d\n",__FUNCTION__,__LINE__);
	}
	
	void Child::g(){
	    printf("Child %s-%d\n",__FUNCTION__,__LINE__);
	}
	
	void testVirtual(){
	    
	    Parent *p;
	    
	    Parent p1;
	    Child c1;
	    
	    if (getchar() == 'c') {
	        p = &c1;
	    }else{
	        p = &p1;
	    }
	    
	    p->f();
	    p->g();
	}

### 9、C++ 扩展 混编 C语言代码
	#include <sys/cdefs.h> 
	
	__BEGIN_DECLS
	void ENABLE_ASSERT();
	__END_DECLS

