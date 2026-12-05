# ui-logistic

<p align="center">
  <img src="https://www.controleonline.com/wp-content/uploads/2018/09/logo_cc_sembranco.svg" alt="Controle Online" width="320" />
</p>

<p align="center">
  <a href="https://www.controleonline.com/">
    <img src="https://img.shields.io/badge/Site%20institucional-controleonline.com.br-0B6B3A?style=for-the-badge" alt="Site institucional" />
  </a>
  <a href="https://github.com/sponsors/controleonline">
    <img src="https://img.shields.io/badge/Doa%C3%A7%C3%A3o-GitHub%20Sponsors-FF5E3A?style=for-the-badge" alt="Doação" />
  </a>
  <a href="https://github.com/ControleOnline/app-community/wiki">
    <img src="https://img.shields.io/badge/App-Home-ui%20logistic-5C4D7D?style=for-the-badge" alt="App-Home" />
  </a>
  <a href="https://github.com/ControleOnline/api-community/wiki">
    <img src="https://img.shields.io/badge/API-Home-ui%20logistic-2F855A?style=for-the-badge" alt="API-Home" />
  </a>
  <a href="https://ajuda.controleonline.com/">
    <img src="https://img.shields.io/badge/Documenta%C3%A7%C3%A3o%20para%20clientes-ajuda.controleonline.com-2F855A?style=for-the-badge" alt="Documentação para clientes" />
  </a>
</p>

## 💬 Comunidade de developers

Entre no grupo **Controle Online - Developers** no WhatsApp (comunidade Controle Online) para tirar dúvidas, trocar ideias e contribuir: **[entrar no grupo](https://chat.whatsapp.com/EjMN2VQ8jnf2J02FYtzitq)**

## Objetivo

Home base da wiki tecnica do submodulo `ui-logistic`.

## Acesso rapido

| Destino | Link |
| --- | --- |
| Repositorio | https://github.com/ControleOnline/ui-logistic |
| Wiki principal | https://github.com/ControleOnline/app-community/wiki |
| Wiki complementar | https://github.com/ControleOnline/api-community/wiki |
| Documentação para clientes | https://ajuda.controleonline.com/ |
| read.me | https://read.me/ |
| Linkra | https://linkra.co/ |

## Padrão

1. logo institucional
2. botao de doacao e site
3. resumo do proposito do submodulo
4. links para a wiki principal e para a wiki complementar
5. contratos, integracoes e troubleshooting do proprio modulo

## Contexto

Esta pagina deve ser a porta de entrada do modulo. Quando o modulo precisar de detalhe funcional, a documentacao continua nesta wiki e nao no AGENTS.md.

## Documentação técnica

| Categoria | Página |
| --- | --- |
| Fluxos de negócio / handoff | [Own Delivery Handoff (ON DELIVERY)](Own-Delivery-Handoff) |
| Fiscal / CT-e (backend) | [CT-e — Emissão NFePHP / worker](https://github.com/ControleOnline/api-platform-accounting/wiki/CT-e-Emissao-NFePHP) — UI `/cte` dispara; Closed só após SEFAZ (app-community#689) |
| Fiscal / CT-e (UI detalhe + PDF) | [CT-e — Detalhe e PDF (DACTE)](CT-e-Detalhe-e-PDF) — aba CTE: ações PDF + detalhe read-only (`/cte/detail`); ui-logistic#34 |
| Fiscal / NFC-e (UI detalhe + PDF) | [NFC-e — Detalhe e PDF](NFC-e-Detalhe-e-PDF) — lista `/nfce`: ações Detalhe/PDF e estados inválidos; app-community#722 |

Programa E2E flowchart 1 (hub app): [Flowchart 1 — Venda / produção E2E](https://github.com/ControleOnline/app-community/wiki/Flowchart-1-Venda-Producao-E2E-Smokes)
