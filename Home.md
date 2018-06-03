# Hermes (Perl)

**Hermes** was the emissary and messenger of the gods... but in **Daedalus Project** there is no gods, only services.

**Hermes** is the service intended to provide communication to all services of **Daedalus Project**. Since services are not written in the same language there is an **Hermes** implementation for every language required in this project.

**Hermes uses a message broker service to communicate services.

Supported services are:
* RabbitMQ in dev environment and non cloud production environment
* AWS SQS in AWS environment (not written yet)
* Cloud Pub/Sub in gCloud environment (not written yet)

***

## Queue Format