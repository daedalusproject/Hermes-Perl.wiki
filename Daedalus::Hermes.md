# Hermes (Perl)

**Hermes** was the emissary and messenger of the gods... but in **Daedalus Project** there is no gods, only services.

**Hermes** is the service intended to provide communication to all services of **Daedalus Project**. Since services are not written in the same language there is an **Hermes** implementation for every language required in this project.

**Hermes uses a message broker service to communicate services.

Supported services are:
* RabbitMQ in dev environment and non cloud production environment
* AWS SQS in AWS environment (not written yet)
* Cloud Pub/Sub in gCloud environment (not written yet)

***

## Factory
**Hermes** is a factory which can be instanced depending of the message broker that its using:
* Daedalus::Hermes::RabbitMQ

## Queue Format

Each defined queue needs a purpose, without it Daedalus::Hermes cannot be instanced.
`{
queues   => {
    testqueue  => { purpose => "test_queue" },
    testqueue2 => { purpose => "other_test_queue" },
}
}`