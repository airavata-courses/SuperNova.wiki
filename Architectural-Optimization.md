## Old Architecture
![](https://github.com/airavata-courses/SuperNova/blob/dev-wiki-data/wiki/wiki_images/Architecture.png)
## Improved Architecture
![](https://github.com/airavata-courses/SuperNova/blob/dev-wiki-data/wiki/wiki_images/Project3-ArchitectureDiagram.png)

**Improvements:**
* Implemented Kafka-centric microservice architecture where microservices communicate with each other using Kafka as an intermediary messaging layer.
* Used Kafka’s publish-subscribe model for handling the writing and reading of records.
* This message-driven architecture is more scalable, reliable, and secure than traditional API-driven communication architectures for this use case.