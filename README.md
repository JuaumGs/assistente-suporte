# Assistente Virtual de Suporte de TI

Chatbot de triagem de help desk em **JavaScript puro** (sem IA externa, sem bibliotecas): reconhece o problema por palavras-chave — sem depender de acento, caixa ou hífen ("SEM CONEXAO" e "wi fi" também funcionam) — e conduz o usuário por uma **árvore de decisão de troubleshooting** — o mesmo roteiro que um analista N1 segue — resolvendo o simples na hora e escalando o resto já com o diagnóstico feito.

## Como ver

Abra o `index.html` no navegador, ou publique com GitHub Pages (Settings → Pages → branch `main`).

## Fluxos implementados

- **Sem internet** — isola geral × local, cabo × Wi-Fi, roteador, operadora
- **Senha / acesso** — esquecimento × bloqueio de conta
- **Computador lento** — súbito × gradual, Gerenciador de Tarefas, escalação
- **Impressora** — erro no painel, fila presa, driver/rede
- **E-mail / Outlook** — enviar, receber, não abre (modo seguro)

Cada fluxo termina em resolução guiada ou escalação para o N2 com o que já foi testado — que é exatamente como uma boa triagem economiza tempo dos dois lados.

## Contexto

Projeto de portfólio baseado na minha experiência real de suporte: a maioria dos chamados é repetida, e um roteiro bem feito resolve a maior parte sem precisar de técnico. A estrutura de fluxos é declarativa — adicionar um problema novo é adicionar um objeto, sem tocar na lógica do chat.

**Autor:** João Victor Guedes de Souza — Bacharel em Tecnologia da Informação (UNIVESP), suporte de TI em Osasco/SP.
