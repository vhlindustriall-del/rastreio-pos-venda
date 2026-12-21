# Rastreio Pós-Venda — Saída e Chegada

Aplicação web leve e responsiva para controle de expedição, rastreio de entregas, notas fiscais (NF-e), histórico de etapas, anexos e comunicação rápida via WhatsApp, com sincronização em tempo real na nuvem via **Firebase Firestore** e autenticação segura por **Firebase Authentication (E-mail e Senha)**.

## ✨ Funcionalidades

- **Painel de KPIs em tempo real:** Total, Em separação, Despachado, Atrasados, Entregue e Pós-venda concluído.
- **Filtros e visualização avançada:**
  - Contador no topo da barra de filtros (**Exibindo X de Y pedido(s)**) atualizado em tempo real.
  - Filtros por período: **Movimento do Dia** (saída, criação ou histórico na data atual) e **Personalizado** (intervalo **De / Até** com atalhos **Hoje** e **Limpar**).
  - Alterne entre **Cards** (com borda lateral colorida por status) e **Lista (tabela)** de alto contraste e layout compacto — com botões de **Ações** empilhados em duas linhas para caber na tela sem rolagem horizontal.
  - **Relatório de impressão (`@media print`)** baseado nos filtros, período e ordenação ativos.
- **Autenticação Segura na Nuvem:** Login real por **E-mail e Senha** verificado diretamente pelo **Firebase Authentication** — nenhuma senha fica armazenada no código-fonte.
- **Sincronização em Tempo Real (Firebase Firestore):** Todos os pedidos, históricos e anexos são salvos e atualizados automaticamente em qualquer dispositivo.
- **Gestão Inteligente de Anexos:**
  - Upload por clique ou arrastar e soltar (imagens e PDFs de até 2 MB cada) com visualização em **Lista** ou **Cards**.
  - **Compactação automática de imagens** (redimensiona até `1280px` e converte para JPEG qualidade `0.72` via `<canvas>`) antes de salvar no Firestore, evitando estourar o limite de 1 MB por documento.
  - Exibição do **tamanho de cada anexo** (`B`, `KB` ou `MB`) tanto em Cards quanto em Lista.
  - Exclusão sincronizada via `updateDoc` sem duplicar o campo legado `attachment`.
- **Confirmação de exclusão:** Modal de confirmação (**Cancelar** / **Confirmar Exclusão**) para pedidos, lotes e anexos, com feedback visual via Toast em caso de erro.
- **WhatsApp Integrado:** Envio direto de status atualizado, edição de mensagem personalizada e envio do histórico selecionado.
- **Histórico de Etapas:** Linha do tempo com modelos de mensagem rápidos, filtros (`Todos`, `Por Status`, `Automáticos`) e seleção de itens.
- **Importação de PDFs com deduplicação:** Leitura automática de pedidos/NF-e em PDF (arquivo único, múltiplos ou pasta inteira) com tela de revisão e higienização do campo `Transportadora / Envio`.
- **Exportações e Backup:** Exportação para **Excel (`.xlsx`)**, **CSV** e backup completo em **JSON**.
- **Atalho como Aplicativo (PWA):** Ícone vetorial de alto contraste (gradiente azul com caminhão preenchido e borda sutil) para melhor legibilidade tanto na aba do PC quanto na tela inicial do smartphone (Android e iOS).

## 🚀 Como Publicar no GitHub Pages

1. Faça upload dos arquivos **`index.html`** e **`README.md`** para a branch **`main`** do repositório.
2. No GitHub, acesse **Settings → Pages**.
3. Em **Build and deployment → Branch**, selecione **`main`** e clique em **Save**.
4. Aguarde cerca de 1 minuto e acesse o link gerado:  
   `https://<seu-usuario>.github.io/<nome-do-repositorio>/`

## ☁️ Configuração do Firebase (Nuvem e Segurança)

1. Acesse o [Firebase Console](https://console.firebase.google.com) e crie um projeto.
2. Ative o **Firestore Database** e configure a aba **Regras** para exigir autenticação (evita expiração de 30 dias e bloqueia acessos externos):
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
3. Em **Authentication → Método de login**, ative **E-mail/senha** (e desative o provedor **Anônimo**).
4. Em **Authentication → Usuários**, clique em **Adicionar usuário** para cadastrar o e-mail e a senha de cada membro da equipe.
5. Em **Authentication → Configurações → Domínios autorizados**, mantenha apenas o domínio do seu GitHub Pages (ex.: `seu-usuario.github.io`).
6. Em **Configurações do projeto → Seus apps (`</>` Web)**, copie o objeto `firebaseConfig` e cole em `DEFAULT_FIREBASE_CONFIG` no arquivo `index.html`.

## 📱 Como Instalar como App

- **Chrome / Edge (PC):** Abra o link do GitHub Pages → clique no ícone de instalação na barra de endereço (ou `⋮` → *Transmitir, salvar e compartilhar* → *Instalar página como aplicativo*).
- **Android (Chrome):** Menu `⋮` → *Adicionar à tela inicial* / *Instalar app*.
- **iPhone / iPad (Safari):** Botão *Compartilhar* → *Adicionar à Tela de Início*.

## 🔐 Segurança

- Nenhuma credencial de usuário fica salva no código HTML ou no `localStorage`.
- O acesso aos dados no Firestore é liberado apenas para contas autenticadas via **Firebase Authentication**.
- Toda a comunicação entre o navegador, o GitHub Pages e o Firebase trafega via **HTTPS**.