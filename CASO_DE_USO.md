# Caso de Uso: Votar em Pergunta

## Atores

* Usuário

---

## Pré-condições

* O usuário está utilizando o sistema
* A pergunta existe no banco de dados

---

## Fluxo Principal

1. O sistema exibe a lista de perguntas
2. O usuário visualiza os botões de votação (upvote/downvote)
3. O usuário seleciona uma opção de voto
4. O sistema verifica se o usuário já votou na pergunta
5. O sistema registra o voto
6. O sistema atualiza o total de votos
7. O sistema exibe o resultado atualizado

---

## Fluxo Alternativo: Usuário já votou

4a. O sistema identifica que já existe um voto do usuário
4b. O sistema remove o voto anterior
4c. O sistema registra o novo voto
4d. Retorna ao passo 6 do fluxo principal

---

## Pós-condições

* O voto do usuário está registrado corretamente
* O total de votos da pergunta foi atualizado
