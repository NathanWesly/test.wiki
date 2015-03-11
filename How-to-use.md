You can use as many threads as you'd and transfer messages between threads using proxies

for example 

    <?php
    $thread = new Thread(new Worker1);
    $thread2 = new Thread(new Wroker2);
 
    $proxy = new ProxyInvocator();
    $proxy->invoke($thread)->share(new Worker);
       

