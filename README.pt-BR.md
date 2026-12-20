# Hiro Protagonist

*[Read in English](README.md)*

> "Condensar fatos a partir de vapores de nuances." — Neal Stephenson, *Snow Crash*

O **Hiro Protagonist** é a casa dos agentes de IA que trabalham sobre o [Librarian](https://github.com/ViniciusSJV/librarian).

Em *Snow Crash*, o Hiro é o hacker que faz as perguntas, e o Librarian é o programa que acha as evidências. Este projeto segue a mesma divisão:

- **O Librarian** lê o código e liga as chamadas como um compilador. Cada ligação sai como **linha cheia** (garantida pelo tipo), **linha tracejada** ("pode ser A ou B") ou **lacuna** (ele não sabe). Depois ele entrega essas evidências, com os selos e com o que ficou de fora. Ele não interpreta, não mede, não executa, não propõe e nunca fala com LLM.
- **O Hiro** é onde moram os agentes. Eles recebem a pergunta, pedem evidências ao Librarian, falam com o LLM e propõem respostas.

## Estado

**Planejado. Nada está implementado ainda.**

O trabalho no Hiro só começa depois que o Librarian fechar o passo 8. Até lá, este repositório guarda só este README.

## O primeiro agente: o léxico

O primeiro agente será o **agente do léxico**, começando por um projeto de ray tracer.

O léxico é a porta de entrada de toda pergunta: ele liga as palavras que a pessoa usa aos termos do código. O fluxo previsto:

1. O Librarian entrega os insumos: os termos do código, o léxico atual e os termos que não acharam nada.
2. O agente propõe grupos, sinônimos e stop words em **claims**, cada uma citando a evidência.
3. O portão de claims do Librarian confere a forma da proposta contra o código.
4. **Uma pessoa valida antes de qualquer coisa ser salva.** Nenhum léxico é salvo automaticamente.
5. O Librarian registra a versão, quem propôs e quem validou.

## Outros agentes (sem ordem decidida)

- **Acervo:** monta os fatos que uma pessoa valida, com um LLM local.
- **Experimentos:** executa o código para observar o que é chamado de fato.
- **Impacto:** acha o que uma mudança afeta.
- **Performance:** acha os caminhos lentos.
- **Documentação:** escreve documentação para pessoas.
- **Testes:** ajuda a escrever e conferir testes.
- **LGPD:** rastreia onde dados pessoais são tratados.
- **Features:** ajuda a construir coisas novas sobre o código.
- **Conversa sobre workflows:** a pessoa escolhe um workflow e conversa sobre ele. Quando a resposta encosta numa tracejada ou numa lacuna, o agente diz isso ou pede mais evidência. Ele nunca completa o buraco pela própria leitura.

## Princípios

- **O agente propõe, a pessoa valida.** Só uma pessoa transforma uma hipótese em fato.
- **Claims, não prosa,** entre os agentes e o Librarian. Cada claim cita `ARQUIVO:linha`.
- **Mais honesto que assertivo.** O que é certo, o que é dúvida e o que não se sabe ficam separados, do Librarian até a resposta final.
- **Auditável.** Tem de dar para ver o que cada agente recebeu, o que ficou de fora e o que ele respondeu.

## Licença

A definir.
