```mermaid
graph TD;
    subgraph "AWS VPC";
        jn(Jupyter Notebook) o--o ws[Web Server]
        ws --> batch[AWS Batch]
        batch --> S3;
        S3 o--o ws
    end;
```
