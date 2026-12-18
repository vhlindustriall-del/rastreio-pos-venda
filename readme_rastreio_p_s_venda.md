# Rastreio Pós-Venda — Saída e Chegada

Aplicação web completa para controle de expedição, rastreio de entregas, notas fiscais (NF-e), histórico de etapas, anexos e comunicação rápida via WhatsApp, com sincronização em tempo real na nuvem via **Firebase Firestore**.

## ✨ Funcionalidades

- **Painel de KPIs em tempo real:** Total, Em separação, Despachado, Atrasados, Entregue e Pós-venda concluído.
- **Visualização flexível:** Alterne entre **Cards** e **Lista**, com busca instantânea, filtros por status e ordenação.
- **Sincronização na Nuvem (Firebase Firestore):** Todos os pedidos, históricos e anexos são salvos e atualizados automaticamente em qualquer dispositivo.
- **Controle de Acesso (Login):**
  - **Admin:** Acesso total (criar, editar, excluir, ações em lote, importar/exportar e gerenciar usuários).
  - **Usuário Padrão:** Visualização, busca, filtros, histórico e envio de mensagens via WhatsApp.
- **Gerenciador de Usuários:** Cadastro, edição de senhas/perfis e exclusão de contas (exclusivo para Admin).
- **WhatsApp Integrado:** Envio direto de status atualizado, edição de mensagem personalizada e envio do histórico selecionado.
- **Histórico de Etapas:** Linha do tempo com modelos de mensagem rápidos, filtros (`Todos`, `Por Status`, `Automáticos`) e seleção de itens.
- **Gestão de Anexos:** Upload por clique ou arrastar e soltar (imagens e PDFs de até 2 MB cada) com visualização em lista ou cards.
- **Importação de PDFs:** Leitura automática de pedidos/NF-e em PDF (arquivo único, múltiplos ou pasta inteira) com tela de revisão.
- **Exportações e Backup:** Exportação para **Excel (`.xlsx`)**, **CSV** e backup completo em **JSON**.
- **Atalho como Aplicativo (PWA):** Ícone dedicado (`caminhãozinho azul`) para instalar no Windows, macOS, Android e iOS.

## 🚀 Como Publicar no GitHub Pages

1. Faça upload do arquivo **`index.html`** para a branch **`main`** do repositório.
2. No GitHub, acesse **Settings → Pages**.
3. Em **Build and deployment → Branch**, selecione **`main`** e clique em **Save**.
4. Aguarde cerca de 1 minuto e acesse o link gerado:  
   `https://<seu-usuario>.github.io/<nome-do-repositorio>/`

## ☁️ Configuração do Firebase (Nuvem)

1. Acesse o [Firebase Console](https://console.firebase.google.com) e crie um projeto.
2. Ative o **Firestore Database** (em modo de teste ou com as regras adequadas).
3. Em **Authentication → Método de login**, ative **Anônimo**.
4. Em **Configurações do projeto → Seus apps (`</>` Web)**, copie o objeto `firebaseConfig`.
5. No arquivo `index.html`, preencha o objeto `DEFAULT_FIREBASE_CONFIG` com as chaves do seu projeto.

## 📱 Como Instalar como App

- **Chrome / Edge (PC):** Abra o link do GitHub Pages → clique no ícone de instalação na barra de endereço (ou `⋮` → *Transmitir, salvar e compartilhar* → *Instalar página como aplicativo*).
- **Android (Chrome):** Menu `⋮` → *Adicionar à tela inicial* / *Instalar app*.
- **iPhone / iPad (Safari):** Botão *Compartilhar* → *Adicionar à Tela de Início*.

## 🔐 Acesso Inicial

> Por segurança, os dados de acesso padrão não são exibidos na tela de login. Após o primeiro acesso como **Admin**, utilize o **Menu → Gerenciar Usuários** para alterar senhas ou cadastrar novos colaboradores.