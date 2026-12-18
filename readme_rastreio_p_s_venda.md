# Rastreio Pós-Venda — Saída e Chegada

Sistema web leve e responsivo para controle de pedidos, despacho, entrega e pós-venda, hospedado no **GitHub Pages** com sincronização em tempo real via **Firebase (Authentication + Firestore)**.

## Arquitetura e Stack

- **Frontend:** HTML5, CSS (Tailwind CSS) e JavaScript (`index.html`), com suporte a PWA/atalho de aplicativo.
- **Autenticação:** Firebase Authentication (**E-mail/Senha**), sem senhas fixas no código-fonte e com restrição de domínios autorizados no console.
- **Banco de dados:** Cloud Firestore em modo de produção, com regras de segurança exigindo usuário autenticado.
- **Hospedagem:** GitHub Pages (plano gratuito, HTTPS).

## Principais Funcionalidades

- **Gestão de pedidos:** Criação, edição, busca rápida, filtros por status e ordenação.
- **Visualizações e impressão:**
  - Modo **Cards** com borda lateral colorida por status.
  - Modo **Lista (tabela)** com cabeçalho de alto contraste e linhas divisórias nítidas (`border-b-2 border-slate-300`).
  - **Relatório de impressão** baseado nos filtros e ordenação ativos (`@media print`).
- **Importação de PDF com deduplicação:** Extração de dados e validação por **Cliente + Nº do Pedido** (atualiza informações como NF-e, telefone e transportadora sem alterar o status ou o histórico).
- **Campo `Transportadora / Envio`:** Higienização automática na leitura de PDF para filtrar ruídos financeiros (ex.: totais, descontos e valores), mantendo apenas transportadoras ou instruções de retirada.
- **Anexos e histórico:** Registro de interações/mensagens, suporte a arquivos anexados e ações em lote (mudança de status e exclusão).
- **Confirmação de exclusão:** Modal de confirmação (**Cancelar** / **Confirmar Exclusão**) para exclusão individual, em lote e de anexos.
- **Mobile-first:** Layout compacto para celular (KPIs em grade reduzida, barra de filtros ajustada e botões otimizados).

## Segurança e Configuração (Firebase)

1. **Authentication:**
   - Habilite o provedor **E-mail/senha** e desative o acesso **Anônimo** (salvo necessidade específica de teste).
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