
```md id="dgm002"
# Diagrama de Sequência

```mermaid
sequenceDiagram

participant Usuario
participant Frontend
participant API
participant Banco

Usuario->>Frontend: Clica em votar (up/down)
Frontend->>API: Envia requisição de voto
API->>Banco: Verifica se já existe voto
Banco-->>API: Retorna resultado

alt Usuário já votou
    API->>Banco: Remove voto anterior
end

API->>Banco: Registra novo voto
Banco-->>API: Confirma operação

API-->>Frontend: Retorna novo total de votos
Frontend-->>Usuario: Atualiza interface