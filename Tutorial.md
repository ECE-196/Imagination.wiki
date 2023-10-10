Let's take a look at the hierarchy of the system we are about to design:

```mermaid
graph TD
    subgraph "Computer (Python)"
        subgraph "Front End"
            A1(UI) --> C1
            B1(Alerts)
        end

        subgraph "Back End"
            C1(Callbacks) --> D1
            D1(Logic) --> A1
            D1 --> E1
            E1(Serial)
            E1 --> A2
            E1 --> B1
            E1 --> D1
        end
    end

    subgraph "Imagination Board"
        subgraph "Front End"
            A2(LED)
        end

        subgraph "Back End"
            B2(Serial) --> C2
            C2(Logic) --> A2
        end
    end
```