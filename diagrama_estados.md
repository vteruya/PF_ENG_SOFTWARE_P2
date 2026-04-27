

```md id="dgm004"
# Diagrama de Estados

```mermaid
stateDiagram-v2

[*] --> Criada

Criada --> Respondida : Recebe resposta
Respondida --> Popular : Recebe muitos votos
Popular --> Encerrada : Encerramento manual
Respondida --> Encerrada : Encerramento manual

Encerrada --> [*]