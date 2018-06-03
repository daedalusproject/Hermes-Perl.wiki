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