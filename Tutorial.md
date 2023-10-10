Let's take a look at the hierarchy of the system we are about to design:

```mermaid
graph LR
    subgraph "Imagination Board"
        subgraph "Front End"
            A2(LED)
        end

        subgraph "Back End"
            B2(Serial)
            C2(Logic)
        end

        B2 <--> C2 --> A2
    end

    subgraph "Computer (Python)"
        subgraph "Front End"
            A1(UI)
            B1(Alerts)
        end

        subgraph "Back End"
            C1(Callbacks)
            D1(Logic)
            E1(Serial)
        end

        A1 --> C1 --> D1 <--> E1
        D1 --> B1
    end

    B2 <--> E1
```