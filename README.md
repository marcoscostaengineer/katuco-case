# Katuco IA: estudo de caso

Plataforma gratuita de estudos com trilhas geradas por inteligência artificial, revisões e jogos educativos.

**[Acessar o site](https://katuco.org)** · O código-fonte é privado.

![Página inicial do Katuco IA](assets/tela-inicial.png)

## O problema

Transformar qualquer tema em uma trilha de estudo útil, mesmo quando um modelo de IA fica fora do ar ou responde em formato errado.

## A solução

```mermaid
flowchart LR
    T[Tema do aluno] --> P[Prompt por categoria]
    P --> W[Camada única de IA]
    W --> A[Provedor principal]
    A -. falhou .-> B[Gemini]
    A --> J[Leitura e recuperação do JSON]
    B --> J
    J --> L[Trilha, quiz ou reforço]
```

- Trilhas com conteúdo e quiz a partir de um tema.
- Explicação de reforço quando o aluno erra.
- Chat de ajuda que leva em conta a idade, o histórico e a trilha atual.
- Jogos e desafios entre estudantes.

## Decisões técnicas

- **Troca automática de provedor:** se o provedor principal falha, a mesma camada tenta o Gemini antes de devolver erro.
- **Limite de concorrência:** as chamadas simultâneas são limitadas para não esgotar o servidor.
- **Saída estruturada:** o sistema pede JSON e tenta recuperar respostas malformadas.
- **Validação do quiz:** confere o mínimo de opções, corrige índices inválidos e embaralha a posição da resposta certa.

## Tecnologias

PHP, MySQL, JavaScript, Gemini, API compatível com OpenAI, login Google.

---

Desenvolvido por [Marcos Costa](https://github.com/marcoscostaengineer).
