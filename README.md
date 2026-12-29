# Rastreio Pós-Venda — Saída e Chegada

Aplicação web leve e responsiva em arquivo único (`index.html`) para controle de expedição, rastreio de entregas, notas fiscais (NF-e), histórico de etapas, anexos e comunicação rápida via WhatsApp, com sincronização em tempo real na nuvem via **Firebase (Auth + Firestore)** e suporte a **backup local em JSON**.

## ✨ Funcionalidades

- **KPIs interativos como filtros de status e foco em pendências:**
  - Cards de **Total**, **Separação**, **Despachado**, **Atrasados**, **Entregue** e **Pós-venda** funcionam diretamente como filtros (sem dropdown redundante de status), com **destaque visual** (anel, fundo colorido suave, elevação e esmaecimento dos inativos) no filtro ativo.
  - **Entregue** e **Pós-venda** contabilizam e filtram por padrão apenas os pedidos **pendentes** (exibindo um resumo discreto de *confirmados* e *encerrados* abaixo do número), mantendo o foco no que ainda precisa de ação.
  - No **celular**, os cards ficam em **grade compacta de 3 por linha**.
- **Subcategorias de Status e Troca Rápida:**
  - Cada status principal possui **subcategorias** opcionais (*Separação e conferência*, *Aguardando NF-e*, *Pronto para coleta*, *Pronto para retirada na loja*, *Retirado na loja (cliente/terceiro)*, *Em trânsito*, *Em rota de entrega*, *Ocorrência / Atraso*, *Aguardando confirmação*, *Entrega confirmada*, *Atendimento encerrado* e *Pesquisa / Recompra*).
  - Badge de status clicável (`▾`) nos cards e na lista para abrir o modal **Alterar Status**, permitindo escolher **Status + Subcategoria** e usar **Confirmar**, **Limpar** ou **Cancelar**.
  - Ao passar um pedido de **Em separação → Despachado**, o modal **Histórico de Processos** abre automaticamente para anexar o canhoto/DACTE/controle de entrega ou enviar a atualização.
- **Visualização detalhada ao clicar no pedido:**
  - Ao clicar em um card ou linha da tabela, abre um modal com todos os dados do pedido e os botões **Editar** e **Fechar**.
- **Seleção e Edição em Lote:**
  - Checkboxes nos **Cards** e na **Lista** (com opção **Selecionar visíveis** e **Limpar seleção** na barra flutuante `#batchSelectionBar`).
  - Modal **Editar Pedidos em Lote** permitindo atualizar de uma só vez **Status**, **Subcategoria**, **Mensagem/Modelo no histórico**, **Transportadora**, **Código de Rastreio**, **Data de Saída**, **Previsão de Entrega** (manual ou automática por UF), **Cidade/UF**, **Cliente**, **NF-e**, **Telefone** e **Observações** (adicionar, substituir ou limpar) — além de **Excluir selecionados** em lote com confirmação.
- **Ordenação por ordem de entrada, critérios múltiplos e títulos clicáveis:**
  - Ordenação padrão por **Último lançamento** (priorizando `createdAt`, com fallback para `updatedAt` e `shipDate`), além de **Mais antigos**, **Cliente (A → Z / Z → A)**, **Pedido (menor/maior)**, **Transportadora (A → Z / Z → A)**, **Status (A → Z / Z → A)** e **Previsão (mais próxima / mais distante)**.
  - No modo **Lista**, clique nos títulos das colunas (**Pedido**, **Cliente / Destino**, **Transportadora / Tel**, **Status**, **Saída / Previsão**) para ordenar em ordem crescente (`↑`) ou decrescente (`↓`).
- **Barra de filtros compacta e painel retrátil:**
  - Busca geral por cliente, pedido, NF-e, telefone, transportadora e texto do histórico.
  - Botão retrátil **Filtros** (com indicador azul quando há filtro extra ativo) contendo **Buscar nos filtros** (com sugestões clicáveis em 1 toque para uso rápido no celular), **Movimento do dia**, período personalizado (**De / Até**, **Hoje**, **Limpar datas**), filtros por **Anexos** (*Todos / Com anexo / Sem anexo*), dropdowns com **busca interna** para **Transportadora** e **Subcategoria**, opção **Incluir concluídos** (para listar também entregas confirmadas e pós-venda encerrados) e **Filtrar por mensagem no histórico**.
  - Botão **Limpar filtros** com destaque visual, contador dinâmico de filtros ativos e **clique duplo** para limpar e fechar o painel de filtros (com legenda ao passar o mouse).
  - Alternância entre **Cards** e **Lista** com destaque azul na opção ativa, exibindo **Data de Saída**, **Previsão** e **Prazo em dias** (dias restantes, *Vence hoje*, dias de atraso ou prazo total nos concluídos).
- **Segurança na exclusão e restauração:**
  - Modal de **Confirmação de exclusão** unificado em **todos** os botões de excluir do sistema (pedidos, anexos, modelos de mensagens e usuários), além de fechamento de modais pela tecla `Esc`.
  - Opção **Desfazer** no toast (6 segundos), botão dinâmico em destaque no cabeçalho (`Desfazer #...`), item dedicado no menu superior (exibindo pedido e cliente) e atalho `Ctrl + Z` / `Cmd + Z`, usando o registro do último pedido excluído no `localStorage` para restaurar rapidamente com sincronização no Firestore.
- **Gestão Inteligente de Anexos:**
  - Botão de anexos com ícone SVG e contador quando há arquivos.
  - Suporte a **arrastar e soltar (drag & drop)** e seleção por clique.
  - **Compactação automática de imagens** (máx. `960px`, JPEG qualidade `0.58` via `<canvas>`) para economizar armazenamento no Firebase.
  - Limpeza opcional de anexos ao concluir um pedido em **Pós-venda concluído**, mantendo dados e histórico intactos.
  - Exibição do tamanho estimado/real em **KB/MB** tanto para **PDFs** quanto para **imagens** (incluindo anexos antigos sem campo `size`).
  - Pré-visualização em modal por índice com conversão para **`Blob URL`** (compatível com **Abrir em nova aba**, **Baixar** e prévia de imagens/PDFs sem bloqueio do navegador), botão **Compartilhar** ao lado de **Visualizar** (via Web Share API nativa para arquivos ou download automático como fallback) e botão **Excluir**.
- **Histórico de Processos e WhatsApp:**
  - Compatível com registros legados (`text`, `message`, `note`, `obs`, `description`, `msg`) e datas normalizadas no padrão brasileiro (`dd/mm/aaaa hh:mm`).
  - Ordenação do histórico do **último registro para o mais antigo**.
  - Seleção de mensagens por checkbox no histórico (com **Marcar todas** / **Limpar**) para enviar ou copiar apenas os itens desejados; caso nenhum esteja marcado e o campo de texto esteja vazio, envia todas as mensagens do histórico.
  - Extração automática do **primeiro telefone (à esquerda)** quando houver mais de um contato cadastrado no campo de telefone, evitando erros no envio pelo `wa.me`.
  - Botão **📎 Anexar foto / canhoto** dentro do próprio modal, com preenchimento automático de texto na coleta, botões de **Textos Rápidos** (1 clique) e **marcação visual clicável** (`📎 Anexo: ...`) no histórico para identificar e abrir diretamente o arquivo vinculado.
  - Exclusão individual de registros do histórico e ação **Excluir selecionadas** em lote, com confirmação explícita (sem alterar status/subcategoria do pedido nem apagar anexos físicos) e sincronização com o Firestore.
  - Filtro automático de modelos conforme o status selecionado, seleção de subcategoria, botões **Copiar**, **Compartilhar**, **Enviar WhatsApp** e **Registrar Etapa**.
- **Modelos de Mensagens, Textos Rápidos e Subcategorias:**
  - Três abas no modal: **Modelos** (cadastro, edição, exclusão, busca e filtro), **Textos Rápidos** (atalhos de 1 clique exibidos no **Histórico de Processos**) e **Subcategorias** (gerenciar subcategorias por status principal, com atalho `+ Gerenciar` direto em **Alterar Status** e proteção em `Atendimento encerrado`).
  - Botões **Tornar padrão** e **Restaurar padrões** (com confirmação) nas três abas, exibindo o selo **`🔒 Padrão`** nos itens salvos como padrão (também incluídos no **Backup / Restauração JSON**).
- **Preenchimento rápido e importação em lote via PDF:**
  - Importação **individual** (clique ou arrastar 1 PDF) ou **em lote / pasta** (selecionar vários PDFs ou **Importar pasta de PDFs**), com leitura via `pdf.js` e proteção contra duplicados (normalizando zeros à esquerda no nº do pedido).
  - Extração automática de **Nº Pedido** (com fallback no nome do arquivo), **Data de Saída** (`Data Pedido`), **Cliente** (`Razão Social`), **NF-e**, **Telefone** (priorizando o bloco do cliente e ignorando o telefone do cabeçalho da empresa), **Cidade/UF** (priorizando `Município:` do bloco do cliente) e **Transportadora** (`Obs: TRANSP. ...`), mantendo **Observações** em branco e **sem anexar/salvar o PDF** no armazenamento para economizar espaço no Firebase.
- **Autenticação, Usuários, Uso do Firebase e Backup:**
  - Login por **E-mail e senha** e **Recuperar acesso** via Firebase Auth, com opção **Continuar no modo local** (ou fechar com `×` / `Esc`) quando desconectado e badge clicável no cabeçalho.
  - Sincronização em tempo real com o Firestore (usando atualização parcial `updateDoc` em trocas rápidas de status/histórico, exclusão total de pedidos e validação do limite de ~1 MB por documento).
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