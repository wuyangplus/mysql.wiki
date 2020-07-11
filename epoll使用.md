1.epoll_create(int size)
函数签名：int epoll_create(int size);
创建一个epoll实例，linux2.6.8之后，size参数将被忽略，返回一个句柄代表这个epoll实例，后续所有epoll接口都将通过这个句柄进行操作
返回值：如果成功返回句柄，否则返回-1，并且errno is set to indicate the error

2.int epoll_ctl(int epfd， int op， int fd, struct epoll_event *event)
epoll的控制接口，操作epoll实例
op的合法值包括：
EPOLL_CTL_ADD，在epoll实例上注册目标句柄fd，并且将fd关联event事件
EPOL_CTL_MOD, 变更目标句柄fd的event
EPOLL_CTL_DEL,从epoll实例上移除目标句柄fd，此时event参数可以忽略，或者为NULL


struct epoll_event的定义如下：

typedef union epoll_data{
    void *ptr;
    int fd;
    uint32_t u32;
    uint64_t u64;
} epoll_data_t

struct epoll_event{
    uint32_t events;
    epoll_data_t data;
}

events成员是一个bit mask，由以下event type相或组成，

EPOLLIN： fd is available for read
EPOLLOUT: fd is available for write
EPOLLRDHUP：Stream  socket  peer  closed connection, or shut down writing half of connection
EPOLLPRI：There is an exceptional condition on the file descriptor
EPOLLERR: Error condition happened on the associated file descriptor
EPOLLHUP：Hang up happened on the associated file descriptor
EPOLLET：Sets the Edge Triggered behavior for the associated file descriptor

返回值 epoll_ctl() returns zero.  When an error occurs, epoll_ctl() returns -1 and errno is set appropriately

3.epoll_wait()
函数签名 int epoll_wait(int epfd, struct epoll_event *events, int maxevents, int timeout)
等待IO事件发生，通过events返回就绪的IO事件
timeout参数指定了epoll_wait会阻塞的毫秒数，epoll_wait系统调用会阻塞，直到以下三种情况发生：
监听的某一个句柄上发生了IO事件
epoll_wait调用被某一个信号处理函数打断
超时timeout

events的定义同epoll_ctl（）调用

返回值：
如果调用成功，epoll_wait返回就绪的句柄数，如果调用异常返回-1，并且errno被设置为以下值：
EBADF 代表epoll实例的epfd句柄不是一个有效值
EFAULT  events指向的内存区域不可写 
EINTR 系统调用被信号处理函数打断
EINVAL epfd不是一个epoll句柄，或者maxevents小于等于0




