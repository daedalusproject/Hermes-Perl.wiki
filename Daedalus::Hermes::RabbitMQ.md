# Daedalus::Hermes::RabbitMQ

Daedalus::Hermes subclass for sending messages over Rabbitmq

## Queue Format

Each defined queue needs a purpose and a channel, without them Daedalus::Hermes::RabbitMQ cannot be instanced.

```perl
{
    queues   => {
        testqueue  => { purpose => "test_queue", channel => 1 },
        testqueue2 => { purpose => "other_test_queue", channel => 2 },
    }
}
```
## RabbitMQ maintenance

**List queues**
```bash
# rabbitmqctl list_queues
Timeout: 60.0 seconds ...
Listing queues for vhost / ...
test_queue	1
test_work_queue	1
test_queue_send_receive	0
```

