# Diagrama de Atividades

```mermaid
flowchart TD

A[Inicio] --> B[Exibir perguntas]
B --> C[Usuario vota]
C --> D{Ja votou}

D -- Sim --> E[Remover voto]
D -- Nao --> F[Registrar voto]

E --> F
F --> G[Atualizar votos]
G --> H[Exibir resultado]
H --> I[Fim]