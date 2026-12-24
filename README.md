# Rastreio Pós-Venda — Saída e Chegada

Aplicação web leve e responsiva em arquivo único (`index.html`) para controle de expedição, rastreio de entregas, notas fiscais (NF-e), histórico de etapas, anexos e comunicação rápida via WhatsApp, com sincronização em tempo real na nuvem via **Firebase (Auth + Firestore)** e suporte a **backup local em JSON**.

## ✨ Funcionalidades

- **KPIs interativos como filtros de status:**
  - Cards de **Total**, **Separação**, **Despachado**, **Atrasados**, **Entregue** e **Pós-venda** funcionam diretamente como filtros (sem dropdown redundante de status), com **destaque visual** (anel, fundo colorido suave, elevação e esmaecimento dos inativos) no filtro ativo.
  - No **celular**, os cards ficam em **grade compacta de 3 por linha**.
- **Visualização detalhada ao clicar no pedido:**
  - Ao clicar em um card ou linha da tabela, abre um modal com todos os dados do pedido e os botões **Editar** e **Fechar**.
- **Ordenação por ordem de entrada e critérios múltiplos:**
  - Ordenação padrão por **Último lançamento** (priorizando `createdAt`, com fallback para `updatedAt` e `shipDate`), além de **Mais antigos**, **Cliente (A → Z)**, **Cliente (Z → A)**, **Pedido (maior → menor)** e **Previsão mais próxima**.
- **Barra de filtros compacta e painel retrátil:**
  - Busca geral por cliente, pedido, NF-e, telefone, transportadora e texto do histórico.
  - Botão retrátil **Filtros** (com indicador azul quando há filtro extra ativo) contendo **Movimento do dia**, período personalizado (**De / Até**, **Hoje**, **Limpar datas**), filtros por **Anexos** (*Todos / Com anexo / Sem anexo*), **Transportadora** (*Todas / Com transportadora / Sem transportadora*) e **Filtrar por mensagem no histórico**.
  - Botão **Limpar filtros** sempre acessível na barra principal.
  - Alternância entre **Cards** (espaçamento e bordas reforçadas) e **Lista** (linhas alternadas suaves e divisórias nítidas).
- **Segurança na exclusão e restauração:**
  - Modal de **Confirmação de exclusão** unificado em **todos** os botões de excluir do sistema (pedidos, anexos, modelos de mensagens e usuários), além de fechamento de modais pela tecla `Esc`.
  - Opção **Desfazer** no toast (6 segundos), botão dinâmico em destaque no cabeçalho (`Desfazer #...`), item dedicado no menu superior (exibindo pedido e cliente) e atalho `Ctrl + Z` / `Cmd + Z`, usando o registro do último pedido excluído no `localStorage` para restaurar rapidamente com sincronização no Firestore.
- **Gestão Inteligente de Anexos:**
  - Botão de anexos com ícone SVG e contador quando há arquivos.
  - Suporte a **arrastar e soltar (drag & drop)** e seleção por clique.
  - **Compactação automática de imagens** (máx. `1280px`, JPEG qualidade `0.72` via `<canvas>`).
  - Exibição do tamanho estimado/real em **KB/MB** tanto para **PDFs** quanto para **imagens** (incluindo anexos antigos sem campo `size`).
  - Pré-visualização em modal por índice com conversão para **`Blob URL`** (compatível com **Abrir em nova aba**, **Baixar** e prévia de imagens/PDFs sem bloqueio do navegador), botão **Compartilhar** ao lado de **Visualizar** (via Web Share API nativa para arquivos ou download automático como fallback) e botão **Excluir**.
- **Histórico e WhatsApp:**
  - Compatível com registros legados (`text`, `message`, `note`, `obs`, `description`, `msg`) e datas normalizadas no padrão brasileiro (`dd/mm/aaaa hh:mm`).
  - Ordenação do histórico do **último registro para o mais antigo**.
  - Seleção de mensagens por checkbox no histórico (com **Marcar todas** / **Limpar**) para enviar ou copiar apenas os itens desejados; caso nenhum esteja marcado e o campo de texto esteja vazio, envia todas as mensagens do histórico.
  - Extração automática do **primeiro telefone (à esquerda)** quando houver mais de um contato cadastrado no campo de telefone, evitando erros no envio pelo `wa.me`.
  - Filtro automático de modelos conforme o status selecionado, com botões **Copiar**, **Enviar WhatsApp** e **Registrar Etapa**.
- **Modelos de Mensagens:**
  - **18 modelos padrão** organizados por etapa (*Em separação*, *Despachado*, *Entregue* e *Pós-venda concluído*), com botão **Restaurar 18 padrões**, cadastro de novos modelos, exclusão, **busca por texto** e **filtro por tipo/etapa**.
- **Preenchimento rápido via PDF:**
  - Importação de PDF no topo do modal de pedido por **clique ou arrastar e soltar (drag & drop)** com leitura via `pdf.js`.
  - Extração automática de **Nº Pedido** (com fallback no nome do arquivo), **Data de Saída** (`Data Pedido`), **Cliente** (`Razão Social`), **NF-e**, **Telefone** (priorizando o bloco do cliente e ignorando o telefone do cabeçalho da empresa), **Cidade/UF** (`Município - UF`) e **Transportadora** (`Obs: TRANSP. ...`), mantendo o campo **Observações** em branco e **sem anexar/salvar o PDF** no armazenamento para economizar espaço no Firebase.
- **Autenticação, Usuários, Uso do Firebase e Backup:**
  - Login por **E-mail e senha** e **Recuperar acesso** via Firebase Auth, com opção **Continuar no modo local** (ou fechar com `×` / `Esc`) quando desconectado e badge clicável no cabeçalho.
  - Sincronização em tempo real com o Firestore (incluindo exclusão total de pedidos e validação do limite de ~1 MB por documento).
  - Gerenciamento de **Usuários** (local), **Uso do Firebase** (leituras, escritas, exclusões, espaço estimado em **MB/KB e porcentagem** sobre o limite gratuito de `1 GB` com barra de progresso, além de banner na tela principal e orientações automáticas a partir de **70%** e **90%** de uso), exportação **CSV** e **Backup / Restauração JSON** (com sincronização automática na nuvem quando conectado).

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