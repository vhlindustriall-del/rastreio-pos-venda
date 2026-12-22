# Rastreio Pós-Venda — Saída e Chegada

Aplicação web leve e responsiva para controle de expedição, rastreio de entregas, notas fiscais (NF-e), histórico de etapas, anexos e comunicação rápida via WhatsApp, com sincronização em tempo real na nuvem via **Firebase Firestore** e suporte a **backup local em JSON**.

## ✨ Funcionalidades

- **Painel de KPIs em tempo real:** Total, Em separação, Despachado, Atrasados, Entregue e Pós-venda concluído.
- **Filtros e visualização avançada:**
  - **Filtro de Mensagens pesquisável na tela principal:** Dropdown personalizado com campo de busca em tempo real pelo título, texto ou status da mensagem registrada no histórico.
  - **Filtros por período:** **Movimento do Dia** (saída, criação ou histórico na data atual) e **Personalizado** (intervalo **De / Até** com atalhos **Hoje** e **Limpar**).
  - **Busca geral ampliada:** Pesquisa por cliente, pedido, NF-e, telefone, transportadora e texto do histórico.
  - Alterne entre **Cards** e **Lista (tabela)** de alto contraste e layout compacto — com botões de **Ações** empilhados em duas linhas para caber na tela sem rolagem horizontal.
- **Gerenciador de Modelos de Mensagens:**
  - Crie, edite e exclua modelos de mensagens rápidas usados no **Histórico de Etapas** (acessível pelo **Menu → Configurações** ou pelo botão **Editar** dentro do Histórico).
  - Busca por título/texto e filtro por status dentro do gerenciador.
  - **18 modelos prontos** organizados por etapa (*Em separação*, *Despachado*, *Entregue* e *Pós-venda concluído*), incluindo variações para **retirada na loja pelo cliente** e **por terceiro autorizado**.
- **Sincronização em Tempo Real (Firebase Firestore):** Todos os pedidos, históricos e anexos são salvos e atualizados automaticamente em qualquer dispositivo.
- **Gestão Inteligente de Anexos:**
  - Upload por clique ou arrastar e soltar (imagens e PDFs de até 2 MB cada) com visualização em **Lista** ou **Cards**.
  - **Compactação automática de imagens** (redimensiona até `1280px` e converte para JPEG qualidade `0.72` via `<canvas>`) antes de salvar, economizando espaço.
  - Exibição do **tamanho de cada anexo** (`B`, `KB` ou `MB`) tanto em Cards quanto em Lista.
- **Confirmação de exclusão:** Modal de confirmação (**Cancelar** / **Confirmar Exclusão**) para pedidos, lotes, anexos e modelos de mensagens.
- **WhatsApp Integrado:** Envio direto de status atualizado, edição de mensagem personalizada e envio do histórico selecionado.
- **Histórico de Etapas:** Linha do tempo com seleção de itens, filtros (`Todos`, `Por Status`, `Automáticos`) e uso rápido dos modelos de mensagens.
- **Importação de PDFs:** Leitura automática de pedidos/NF-e em PDF (arquivo único, múltiplos ou pasta inteira) com tela de revisão.
- **Exportações e Backup:** Exportação para **Excel (`.xlsx`)**, **CSV**, backup completo em **JSON** e opção de **Vincular Arquivo Local**.

## 🚀 Como Publicar no GitHub Pages

1. Faça upload dos arquivos **`index.html`** e **`README.md`** para a branch **`main`** do repositório.
2. No GitHub, acesse **Settings → Pages**.
3. Em **Build and deployment → Branch**, selecione **`main`** e clique em **Save**.
4. Aguarde cerca de 1 minuto e acesse o link gerado:  
   `https://<seu-usuario>.github.io/<nome-do-repositorio>/`

## ☁️ Configuração do Firebase (Nuvem e Segurança)

1. Acesse o [Firebase Console](https://console.firebase.google.com) e crie um projeto.
2. Ative o **Firestore Database** e configure a aba **Regras** para exigir autenticação:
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
3. Em **Authentication → Método de login**, ative **E-mail/senha** (recomendado para produção) ou **Anônimo** (para testes rápidos).
4. Em **Authentication → Configurações → Domínios autorizados**, adicione o domínio do seu GitHub Pages (ex.: `seu-usuario.github.io`).
5. Em **Configurações do projeto → Seus apps (`</>` Web)**, copie o objeto `firebaseConfig` e cole em `DEFAULT_FIREBASE_CONFIG` no arquivo `index.html`.

## 📱 Como Instalar como App

- **Chrome / Edge (PC):** Abra o link do GitHub Pages → clique no ícone de instalação na barra de endereço (ou `⋮` → *Transmitir, salvar e compartilhar* → *Instalar página como aplicativo*).
- **Android (Chrome):** Menu `⋮` → *Adicionar à tela inicial* / *Instalar app*.
- **iPhone / iPad (Safari):** Botão *Compartilhar* → *Adicionar à Tela de Início*.

## 🔐 Recomendações de Segurança

- Para uso em produção com dados reais de clientes, ative o login por **E-mail/senha** no Firebase Authentication e desative o provedor **Anônimo**.
- Toda a comunicação entre o navegador, o GitHub Pages e o Firebase trafega via **HTTPS**.