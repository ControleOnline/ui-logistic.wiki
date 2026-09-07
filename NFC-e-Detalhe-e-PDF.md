# NFC-e — Detalhe e PDF

**Fluxo:** `outros` (jornada fiscal sem fluxo específico no catálogo central)

**Página de referência do smoke:** esta página publicada na wiki do módulo.

## Jornada

1. Abrir `/nfce` e localizar uma NFC-e emitida.
2. Conferir série, número, status e protocolo reais.
3. Abrir **Detalhe** e confirmar o `InvoiceTax` correspondente.
4. Abrir **PDF**, conferir o nome `NFC-E-SERIE-NUMERO.pdf` e fechar a visualização.
5. Confirmar que Detalhe/PDF ficam indisponíveis quando faltam ID, série ou número.

## Contrato

- As ações usam o ID da `InvoiceTax`, nunca o ID do pedido.
- O PDF é solicitado pela API autenticada `invoice_taxes/{id}/download-nf`.
- Falha ou resposta sem conteúdo deve mostrar uma mensagem acionável.
- A jornada não cria endpoint público nem expõe credenciais no cliente.
