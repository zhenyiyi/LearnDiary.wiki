### 1、ThreadUtil
//注意！！！！！！！！！！！！！！！！！！！！！！！！！！！！！！！！！！！！！！
// 如果在pthread_join途中，其他线程进行pthread_detach, 会出现join函数不能退出的情况

	typedef pthread_t thread_tid;
	
	class ThreadUtil {
	  public:
	    static void yield() {
	        ::sched_yield();
	    }
	
	    static void sleep(unsigned int _sec) {
	        ::sleep(_sec);
	    }
	
	    static void usleep(unsigned int _usec) {
	        ::usleep(_usec);
	    }
	
	    static thread_tid currentthreadid() {
	        return pthread_self();
	    }
	
	    static bool isruning(thread_tid _id) {
	        ASSERT(0 != _id);
	        int ret = pthread_kill(_id, 0);
	
	        if (0 == ret)
	            return true;
	        else if (ESRCH == ret)
	            return false;
	        else if (EINVAL == ret)
	            ASSERT(false);
	        return false;
	    }
	    
	    static int join(thread_tid _id) {
	        if (_id == ThreadUtil::currentthreadid()) return EDEADLK;
	        int ret = pthread_join(_id, 0);
	        ASSERT2(0 == ret || ESRCH == ret, "pthread_join err:%d", ret);
	        return ret;
	    }
	};