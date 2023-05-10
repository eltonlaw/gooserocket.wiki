```mermaid
graph TD;
    subgraph "AWS VPC";
        jn(Jupyter Notebook) o--o ws
        ws[Web Server] o--o sqs[SQS Queue]
        sqs o--o batch[AWS Batch];
    end;
    
```
