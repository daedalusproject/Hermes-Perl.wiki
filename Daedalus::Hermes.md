# Daedalus::Hermes

## Factory
**Hermes** is a factory which can be instanced depending of the message broker that its using:
* Daedalus::Hermes::RabbitMQ

## Queue Format

Each defined queue needs a purpose, without it Daedalus::Hermes cannot be instanced.

```perl
{
    queues   => {
        testqueue  => { purpose => "test_queue" },
        testqueue2 => { purpose => "other_test_queue" },
    }
}
```