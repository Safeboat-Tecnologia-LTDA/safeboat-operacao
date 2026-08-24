# SAFEBOAT · Operação & Estoque

Sistema integrado ao CRM de Leads (mesmo banco Supabase e mesmo login).
Quando o cliente assina o contrato (proposta aceita), o pedido de kit é criado
automaticamente para o estoque separar, com todas as informações do barco,
cliente, contato e endereço de instalação.

## Primeiro uso
1. Rode `sql/operacao-estoque.sql` no Supabase (Dashboard → SQL Editor → Run) — uma vez só.
2. Abra `index.html` e entre com o mesmo login do CRM.

## O que o sistema faz
- **Pedidos de Kit** — quadro Aguardando → Em separação → Kit pronto → Instalado,
  com checklist de separação, ficha completa e romaneio de impressão.
- **Estoque** — saldo, reserva automática dos pedidos abertos, disponível,
  mínimo com alerta, ajustes com histórico de movimentações.
- **Baixa automática** — ao marcar o kit como pronto, os itens saem do estoque.
- **Alertas antecipados** — falta para pedidos abertos, itens no mínimo e
  previsão de falta se as propostas em aberto fecharem.
- **Composição do Kit (BOM)** — editável: cada componente da proposta consome
  itens do estoque (central com/sem NMEA conforme a rede; sirene 12V/24V
  conforme a elétrica do barco).
