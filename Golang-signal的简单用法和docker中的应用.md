# golang signal的简单用法和docker中的应用
reference:https://gobyexample.com/signals

### 一、介绍

当我们用golang编写daemon程序时，有时候需要让后台进程能够接受unix信号，golang里面的singal包可以给我们提供很好的途径。那么通常使用的信号有:

信号值 符号 行为

2 SIGINT 进程终端，CTRL+C

9 SIGKILL 强制终端

15 SIGTEM 请求中断

more ...

### 二、如何工作

golang signal 通过发送os.Signal到一个channel来提示系统工作，当然你可以自己去编写退出前的工作，举例，推出程序的一些步骤，比如确认资源释放，channel关闭等等。那个这个channel具体是如何工作呢，这就要介绍到一个signal包里重要的function：

    func Notify(c chan<- os.Signal, sig ...os.Signal)

第一个参数就是用来接受signal的channel，后面处理这个channel c 时比如<-c,可以继续执行更多自定义的逻辑代码，这样就实现了捕捉信号后执行你想要执行的逻辑；第二参数是可以触发notification的signal类型，默认情况下是接受所有类型的信号。

### 三、具体的例子

    package main

    import (
        "fmt"
        "os"
        "os/signal"
        "syscall"
    )

    func main() {
        sig_notify := make(chan os.Signal, 1)
        done := make(chan bool, 1)

        //define the Notify function
        signal.Notify(sig_notify, syscall.SIGINT, syscall.SIGTERM)

        //create a goroutine to handle the signal
        go func() {
            sig := <-sig_notify
            fmt.Println()
            fmt.Println(sig)
            //notify the main process done
            done <- true
        }()

        fmt.Println("awiting for signal")
        <-done
        fmt.Println("exiting")

    }

     

result:

    Timothy:signal timothy$ go run signal.go 
    awiting for signal
    ^C
    interrupt
    exiting

### 四、在docker中的扩展

docker1.6.1 版本中在docker Engine完成初始化之后，mainDaemon()中会执行这样一段代码：

    signal.Trap(eng.Shutdown)

那么在./docker/docker/pkg/signal/trap.go中有具体实现，trap（）函数的具体作用就是注册notification channel和信号，并且执行cleanup（）行参函数，具体实现则为传入的eng.Shutdown.

    // * If SIGINT or SIGTERM are received, `cleanup` is called, then the process is terminated.
    // * If SIGINT or SIGTERM are repeated 3 times before cleanup is complete, then cleanup is
    // skipped and the process terminated directly.
    // * If "DEBUG" is set in the environment, SIGQUIT causes an exit without cleanup.
    //
    func Trap(cleanup func()) {
        c := make(chan os.Signal, 1)
        signals := []os.Signal{os.Interrupt, syscall.SIGTERM}
        if os.Getenv("DEBUG") == "" {
            signals = append(signals, syscall.SIGQUIT)
        }
        gosignal.Notify(c, signals...)//Notify method
        go func() {
            interruptCount := uint32(0)
            for sig := range c {
                go func(sig os.Signal) {
                    log.Infof("Received signal '%v', starting shutdown of docker...", sig)
                    switch sig {
                    case os.Interrupt, syscall.SIGTERM:
                        // If the user really wants to interrupt, let him do so.
                        if atomic.LoadUint32(&interruptCount) < 3 {
                            // Initiate the cleanup only once
                            if atomic.AddUint32(&interruptCount, 1) == 1 {
                                // Call cleanup handler
                                cleanup()
                                os.Exit(0)
                            } else {
                                return
                            }
                        } else {
                            log.Infof("Force shutdown of docker, interrupting cleanup")
                        }
                    case syscall.SIGQUIT:
                    }
                    os.Exit(128 + int(sig.(syscall.Signal)))
                }(sig)
            }
        }()
    }


工作学习记录仅供参考，如有问题请联系timothy.xue@hotmail.com