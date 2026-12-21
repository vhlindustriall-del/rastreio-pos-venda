# Rastreio Pós-Venda — Saída e Chegada

Sistema web leve e responsivo para controle de pedidos, despacho, entrega e pós-venda, hospedado no **GitHub Pages** com sincronização em tempo real via **Firebase (Authentication + Firestore)**.

## Arquitetura e Stack

- **Frontend:** HTML5, CSS (Tailwind CSS) e JavaScript (`index.html`), com suporte a PWA/atalho de aplicativo.
- **Autenticação:** Firebase Authentication (**E-mail/Senha**), sem senhas fixas no código-fonte e com restrição de domínios autorizados no console.
- **Banco de dados:** Cloud Firestore em modo de produção, com regras de segurança exigindo usuário autenticado.
- **Hospedagem:** GitHub Pages (plano gratuito, HTTPS).

## Principais Funcionalidades

- **Gestão de pedidos:** Criação, edição (com campos completos no modal `#orderModal`), busca rápida, filtros por status e ordenação.
- **Filtros por data e período:** Opções **Movimento do dia** (saída, criação ou histórico na data atual) e **Personalizado** (intervalo **De / Até**, atalho **Hoje** e **Limpar**).
- **Visualizações e impressão:**
  - Modo **Cards** com borda lateral colorida por status.
  - Modo **Lista (tabela)** com cabeçalho de alto contraste e linhas divisórias nítidas (`border-b-2 border-slate-300`).
  - **Relatório de impressão** baseado nos filtros, período e ordenação ativos (`@media print`).
- **Importação de PDF com deduplicação:** Extração de dados e validação por **Cliente + Nº do Pedido** (atualiza NF-e, telefone e transportadora sem alterar status ou histórico).
- **Campo `Transportadora / Envio`:** Higienização automática na leitura de PDF para filtrar ruídos financeiros.
- **Anexos e histórico:** Arrastar e soltar (até 2 MB cada), visualização em Lista/Cards, exclusão sincronizada com remoção de campo legado no Firestore e ações em lote.
- **Confirmação de exclusão:** Modal de confirmação (**Cancelar** / **Confirmar Exclusão**) para pedidos, lotes e anexos.

## Segurança e Configuração (Firebase)

1. **Authentication:**
   - Habilite o provedor **E-mail/senha** e desative o acesso **Anônimo**.
   - Cadastre as contas da equipe na aba **Usuários**.
   - Em **Configurações → Domínios autorizados**, mantenha apenas o domínio do GitHub Pages (e `localhost`, se aplicável).
2. **Regras do Firestore:**
   ```javascript
   rules_version = '2';
   service cloud.firestore {
     match /databases/{database}/documents {
       match /artifacts/{appId}/public/data/orders/{orderId} {
         allow read, write: if request.auth != null;
       }
     }
   }