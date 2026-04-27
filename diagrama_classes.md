# Diagrama de Classes

```mermaid
classDiagram

class Usuario {
  id_usuario
  nome
}

class Pergunta {
  id_pergunta
  texto
  votos
}

class Resposta {
  id_resposta
  texto
}

class Voto {
  id_voto
  tipo
}

class Tag {
  id_tag
  nome
}

Usuario "1" --> "N" Pergunta : cria
Pergunta "1" --> "N" Resposta : possui
Usuario "1" --> "N" Voto : realiza
Pergunta "1" --> "N" Voto : recebe
Pergunta "N" --> "N" Tag : possui