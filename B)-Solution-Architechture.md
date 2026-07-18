# Solution Architecture

## The project follows the Medallion Architecture.

NYC Taxi Dataset 

        │
        ▼
Landing Layer (Lakehouse Files)

        │
        ▼
Data Factory Pipeline

        │
        ▼
Staging Layer

        │
        ▼
Dataflow Gen2

        │
        ▼
Presentation Layer

        │
        ▼
Warehouse

        │
        ▼
Semantic Model

        │
        ▼
Power BI Dashboard