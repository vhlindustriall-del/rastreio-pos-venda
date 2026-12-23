# Rastreio Pós-Venda — VHL Perfuração

Aplicação web leve e responsiva para controle de expedição, rastreio de entregas, notas fiscais (NF-e), histórico de etapas, anexos e comunicação rápida via WhatsApp, com sincronização em tempo real na nuvem via **Firebase (Auth + Firestore)** e suporte a **backup local em JSON**.

## ✨ Funcionalidades

- **Painel de KPIs em tempo real:** Total, Em separação, Despachado, Atrasados, Entregue e Pós-venda concluído.
  - No **celular**, os cards ficam em **grade compacta de 3 por linha**, otimizando o espaço de tela.
- **Autenticação segura (Firebase Auth):**
  - Login por **E-mail e senha** e opção de **Recuperar acesso** (sem modo demo e sem login anônimo).
  - **Gerenciador de Usuários** integrado ao Menu (cadastro, edição, exclusão, perfis *Admin/Operador* e status).
- **Previsão de Entrega automática (por UF):**
  - Campo de **Destino (`Cidade / UF`)** no cadastro e na visualização dos pedidos.
  - Ao alterar o status para **`Despachado`**, se a **Previsão de Entrega** estiver vazia, o sistema calcula a data automaticamente em **dias úteis** com base na UF de destino (saindo de Goiânia - GO) e registra a observação no histórico.
  - Se você já tiver preenchido uma data manualmente, o sistema mantém a sua previsão.
- **Preenchimento rápido via PDF (no topo de Novo Pedido):**
  - Botão **Importar PDF** posicionado logo no topo do formulário **+ Novo Pedido**.
  - Leitura automática do layout de **Pedido de Venda da VHL**, extraindo:
    - **Cliente** (*Razão Social*)
    - **Nº do Pedido** (formatado automaticamente com **5 dígitos**, ex.: `06523`)
    - **Telefone / WhatsApp** do cliente (ignorando o telefone do cabeçalho da VHL)
    - **Cidade de Destino e UF** (*Município - UF*)
    - **Transportadora** e **Observações** (puxando somente o nome da transportadora e descartando textos fiscais/garantia do rodapé)
  - O PDF importado também é **anexado automaticamente** ao pedido ao salvar.
- **Filtros e visualização avançada:**
  - **Busca geral:** Pesquisa por cliente, pedido, NF-e, telefone, transportadora e texto do histórico.
  - **Filtro de Status** e **Filtro de Mensagens pesquisável** (alinhados corretamente tanto no celular quanto no desktop).
  - **Filtros por período com horário local do Brasil:** **Movimento do dia** e **Período personalizado** (`De / Até` com atalhos **Hoje** e **Limpar datas**).
  - Botão **Limpar filtros** para restaurar todos os filtros de uma vez.
  - Alternância entre **Cards** e **Lista (tabela)**.
- **Gestão Inteligente de Anexos:**
  - **Compactação automática de imagens** (máx. `1280px`, JPEG qualidade `0.72` via `<canvas>`).
  - Lista limpa com **Visualizar** e **Excluir** (clicando na miniatura ou no nome também abre a prévia).
  - **Pré-visualização embutida (modal)** para imagens e PDFs, com os botões **Abrir em nova aba** e **Baixar**.
- **WhatsApp Integrado e Modelos de Mensagens:**
  - **18 modelos prontos** organizados por etapa (*Em separação*, *Despachado*, *Entregue* e *Pós-venda concluído*).
  - **Gerenciador de Modelos** (criar, editar, excluir, buscar e filtrar por status).
  - Botões **Copiar** e **Enviar WhatsApp** direto do histórico.
- **Exportações e Backup:** Exportação para **CSV** e backup/restauração completa em **JSON**.

## 🚀 Como Publicar no GitHub Pages

1. Faça upload dos arquivos **`index.html`** e **`README.md`** para a branch **`main`** do repositório.
2. No GitHub, acesse **Settings → Pages**.
3. Em **Build and deployment → Branch**, selecione **`main`** e clique em **Save**.
4. Aguarde cerca de 1 minuto e acesse o link gerado:  
   `https://<seu-usuario>.github.io/<nome-do-repositorio>/`

## ☁️ Configuração do Firebase (Nuvem e Segurança)

O sistema utiliza o projeto Firebase **`rastreio-s-c`** com a coleção:
`artifacts/rastreio-pos-venda/public/data/orders`

1. No [Firebase Console](https://console.firebase.google.com), ative o **Firestore Database** e configure as **Regras** para exigir autenticação:
   ```javascript
   rules_version = '2';
   service cloud.firestore {
     match /databases/{database}/documents {
       match /artifacts/{appId}/public/data/orders/{orderId} {
         allow read, write: if request.auth != null;
       }
     }
   }
   ```
2. Em **Authentication → Método de login**, mantenha **E-mail/senha** ativo.
3. Em **Authentication → Configurações → Domínios autorizados**, adicione o domínio do seu GitHub Pages (ex.: `seu-usuario.github.io`).

## 📱 Como Instalar como App

- **Chrome / Edge (PC):** Abra o link do GitHub Pages → clique no ícone de instalação na barra de endereço.
- **Android (Chrome):** Menu `⋮` → *Adicionar à tela inicial* / *Instalar app*.
- **iPhone / iPad (Safari):** Botão *Compartilhar* → *Adicionar à Tela de Início*.