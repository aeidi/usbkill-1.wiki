Name :
mutex_unlock — release the mutex

Synopsis :
void __sched mutex_unlock (	struct mutex * lock);
 
Arguments :
struct mutex * lock
the mutex to be released

Description :
Unlock a mutex that has been locked by this task previously.

This function must not be used in interrupt context. Unlocking of a not locked mutex is not allowed.

This function is similar to (but not equivalent to) up.