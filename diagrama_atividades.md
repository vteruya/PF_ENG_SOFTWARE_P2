
```md id="dgm003"
# Diagrama de Atividades

```mermaid
flowchart TD

A[Início] --> B[Exibir perguntas]
B --> C[Usuário clica em votar]
C --> D{Já votou?}

D -- Sim --> E[Remover voto anterior]
D -- Não --> F[Registrar voto]

E --> F
F --> G[Atualizar total de votos]
G --> H[Exibir resultado]
H --> I[Fim]