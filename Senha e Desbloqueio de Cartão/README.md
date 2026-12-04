# Senha e Desbloqueio de Cartão

Protótipo navegável, em um único `index.html`, de dois fluxos do app:

1. **Ver senha do cartão** — botão "Ver senha" no detalhe do cartão, validação de identidade (biometria ou senha do app) e exibição mascarada da senha.
2. **Desbloqueio de cartão bloqueado pelo antifraude** — validação de identidade, confirmação dos 4 penúltimos dígitos do cartão, reset da senha e envio da nova por SMS, com a elegibilidade do cartão sendo verificada.

## Como usar

Abrir `index.html`. Painel lateral: lista de telas por fluxo, cenário (biometria ligada ou desligada), "Regras desta tela", "Ver todas as telas", "Ver bench", "Pontos em aberto" e modo apresentação (`P`).

Dados de teste: senha do app `123456`, dígitos do cartão `4444`. Todos os dados são fictícios.

## Estrutura

- `index.html` — página única: painel, telas dentro de um mockup de iPhone, galeria, bench e pontos em aberto (HTML, CSS e JS inline).
- `css/` — `tokens.css`, `base.css` e `device-frame.css`, copiados do projeto [`ComproPay/`](../ComproPay/README.md). As telas usam os componentes e tokens do app.
- `assets/` — ícones do app e as artes dos cartões usadas pelas telas.

## Observações

- Os textos de "Regras desta tela" marcam a origem de cada decisão: Escopo, Segurança, Auditoria, Bench, Tela existente e A confirmar.
- O que não está no escopo recebido fica em "Pontos em aberto", sem tela própria.
- As evidências do bench vêm de busca na web, em boa parte blogs de terceiros; confirmar nas fontes oficiais antes de decidir.
