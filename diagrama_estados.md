```md
# Diagrama de Estados

```mermaid
stateDiagram-v2

[*] --> Criada

Criada --> Respondida : Recebe resposta
Respondida --> Popular : Muitos votos
Popular --> Encerrada : Encerramento
Respondida --> Encerrada : Encerramento

Encerrada --> [*]