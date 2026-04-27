# Diagrama de Sequencia

```mermaid
sequenceDiagram

participant Usuario
participant Frontend
participant API
participant Banco

Usuario ->> Frontend: votar
Frontend ->> API: enviar voto
API ->> Banco: verificar voto
Banco -->> API: retorno

alt ja votou
    API ->> Banco: remover voto
end

API ->> Banco: salvar voto
Banco -->> API: ok

API -->> Frontend: atualizar votos
Frontend -->> Usuario: mostrar resultado