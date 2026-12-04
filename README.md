# LegadoCar — Frontend

**Seu carro. Sua história.**

Interface web do LegadoCar, desenvolvida no Projeto Integrador III para organizar veículos, manutenções, comprovantes, alertas e transferências de histórico. A aplicação utiliza Next.js e React, com integração à [API Laravel do projeto](https://github.com/ADS-PI3-2026/PI3-API).

A experiência do usuário prioriza dispositivos móveis e adapta a composição das telas para desktop. O painel administrativo foi organizado para uso principal no computador.

## Funcionalidades

### Aplicativo do usuário

- Cadastro de pessoa física ou jurídica, com validação de CPF/CNPJ, confirmação de e-mail e aceite dos documentos legais.
- Login, renovação de sessão, recuperação de senha e alteração de senha pelo perfil.
- Garagem com até cinco veículos, consulta à Tabela FIPE e gerenciamento de cor, quilometragem e conversão de placa para o padrão Mercosul.
- Registro de manutenções com campos definidos pela categoria, valores, datas e quilometragens.
- Envio de até cinco comprovantes por manutenção, nos formatos JPG, PNG ou PDF, com limite de 10 MB por arquivo.
- Alertas por data e/ou quilometragem, resumo de gastos e exportação do histórico em PDF.
- Transferências iniciadas pelo proprietário ou comprador, com confirmação das partes e convite para destinatários ainda não cadastrados.
- Consulta do perfil, Termos de Uso e Política de Privacidade em modais e exclusão de conta mediante código de confirmação.
- Rascunhos locais para cadastro de veículos e registros de manutenção, além de avisos de atividades pendentes.

No mobile, a navegação flutuante aparece somente em `/garagem` e `/perfil`. As demais rotas utilizam navegação de retorno, mantendo os formulários livres da barra inferior. Os layouts principais de desktop são aplicados a partir de 1200 px.

### Painel administrativo

O painel reúne totalizadores e abas que alternam o conteúdo no mesmo espaço:

| Aba | Recursos |
| --- | --- |
| Administradores | Cadastro, consulta, edição e exclusão de usuários internos. |
| Usuários | Listagem, filtros e consulta dos cadastros e veículos vinculados. |
| Veículos | Listagem, filtros e consulta dos dados e vínculos dos veículos. |
| Tipos de serviço | Gerenciamento do catálogo e dos campos dinâmicos dos formulários de manutenção. |
| Textos legais | Edição dos Termos de Uso e da Política de Privacidade com Lexical, publicação na API e prévia em modal. |
| Mediações | Consulta de transferências e conclusão mediada conforme as regras da API. |
| Auditoria | Consulta de eventos, filtros e comparação dos valores anteriores e posteriores em modal. |

O acesso exige uma conta cujo retorno de autenticação contenha o papel `admin`. O login direciona administradores para `/admin` e os demais usuários para `/garagem`. As permissões e a autorização das operações são verificadas pelo backend.

## Tecnologias

| Tecnologia | Utilização |
| --- | --- |
| Next.js 16 e React 19 | App Router, páginas e componentes da interface. |
| JavaScript e CSS Modules | Implementação das funcionalidades e estilos. |
| Phosphor Icons | Ícones do aplicativo e do painel. |
| Lexical | Editor dos documentos legais. |
| sanitize-html | Sanitização do HTML dos documentos legais. |
| jsPDF | Geração do histórico veicular em PDF. |
| Manifest e Service Worker | Recursos de instalação como PWA e cache dos arquivos estáticos previstos. |
| Node.js Test Runner e ESLint | Testes automatizados e análise estática. |

## Requisitos

- Node.js 22 e npm, alinhados ao ambiente Docker do projeto.
- API Laravel configurada e acessível pelo navegador.
- Banco, migrations, papéis de usuário e demais dependências do backend preparados conforme o README da API.

Os fluxos de confirmação por e-mail dependem do provedor de envio e do processamento da fila no backend. Para registrar manutenções, o catálogo de tipos de serviço e seus campos devem estar configurados.

## Execução local

Na pasta deste repositório, faça a configuração inicial:

```bash
npm ci
cp .env.example .env.local
```

Se já houver um `.env.local`, mantenha as configurações existentes e ajuste somente as variáveis necessárias.

Confira a URL da API em `.env.local`:

```dotenv
NEXT_PUBLIC_API_URL=http://localhost:8000/api
```

Inicie o servidor de desenvolvimento:

```bash
npm run dev
```

Acesse [http://localhost:3000](http://localhost:3000). Alterações nos arquivos da aplicação são refletidas pelo servidor de desenvolvimento.

### Variáveis de ambiente

| Variável | Configuração |
| --- | --- |
| `NEXT_PUBLIC_API_URL` | Obrigatória. URL base da API Laravel, incluindo o prefixo `/api`. |
| `NEXT_PUBLIC_FIPE_API_URL` | Opcional. URL base do serviço FIPE, compatível com a API v2 utilizada pelo frontend. O padrão é `https://fipe.parallelum.com.br/api/v2`. |

As variáveis `NEXT_PUBLIC_*` são disponibilizadas ao navegador. Credenciais de banco, chaves do Resend e configurações de armazenamento de comprovantes pertencem ao backend.

Reinicie o servidor de desenvolvimento após alterar essas variáveis. Em produção, configure os valores antes de executar o build, pois são incorporados ao frontend nessa etapa.

As requisições à API partem do navegador. Ao acessar por outro dispositivo, a URL configurada precisa ser acessível a partir dele; `localhost` aponta para o próprio dispositivo. O backend também deve permitir a origem do frontend na configuração de CORS.

### Execução com Docker

Se estiver utilizando o ambiente `PI3-Docker`, com a API já preparada, execute na raiz desse ambiente:

```bash
docker compose up -d --build frontend
docker compose logs -f frontend
```

O serviço instala as dependências com `npm ci` e inicia o Next.js na porta 3000. A configuração atual do Compose define `NEXT_PUBLIC_API_URL=http://localhost:8000/api` para o frontend.

O código é montado no container, enquanto `node_modules` e `.next` usam volumes próprios. Escolha entre executar o frontend pelo Docker ou pelo Node local na porta 3000.

A configuração completa da API, do banco e dos complementos de e-mail está no README do repositório `PI3-Docker`. O complemento local utiliza Mailpit; o complemento Resend utiliza o provedor configurado no backend.

## Rotas principais

| Rota | Finalidade |
| --- | --- |
| `/` | Login, cadastro e recuperação de senha. |
| `/garagem` | Veículos da conta, gastos e atividades pendentes. |
| `/garagem/novo` | Cadastro de veículo. |
| `/garagem/transferencia` | Solicitação e acompanhamento de transferências. |
| `/garagem/[id]` | Dados do veículo, histórico de manutenções e alertas. |
| `/garagem/[id]/manutencao` | Registro de manutenção realizada ou alerta a realizar. |
| `/garagem/[id]/manutencao/[maintenanceId]` | Detalhes, edição permitida e comprovantes de uma manutenção. |
| `/garagem/[id]/alerta/[alertId]` | Consulta e gerenciamento de um alerta. |
| `/garagem/[id]/gerenciar` | Gerenciamento do veículo. |
| `/garagem/[id]/gerenciar/transferencia` | Transferência iniciada ou confirmada pelo proprietário. |
| `/perfil` | Dados pessoais, acesso à conta, documentos legais e instalação do aplicativo. |
| `/admin` | Painel administrativo. |
| `/admin/tipos-servico/[identifier]` | Gerenciamento de um tipo de serviço e de seus campos. |

As abas do painel podem ser acessadas por `/admin?aba=<identificador>`. Os identificadores disponíveis são `administradores`, `usuarios`, `veiculos`, `servicos`, `textos`, `mediacoes` e `auditoria`.

## Integração e sessão

- `auth-api.js` concentra autenticação, cadastro, recuperação de senha e tratamento das respostas HTTP.
- `account-api.js` executa requisições autenticadas com Bearer, compartilha leituras concorrentes e mantém cache em memória nas consultas que o habilitam.
- `auth-session.js`, `session-api.js` e `session-store.js` controlam armazenamento, validade, renovação e compartilhamento da sessão entre componentes.
- `garagem/_lib/garage-api.js` concentra os contratos de veículos, manutenções, comprovantes, alertas e transferências.
- `admin/admin-api.js` e `admin/operations-api.js` atendem às operações administrativas.
- `legal-api.js` consulta os documentos públicos e gerencia sua leitura e publicação no admin.

A sessão utiliza `localStorage`, com alternativa em `sessionStorage` quando o primeiro não está disponível e migração das sessões antigas. A senha não é armazenada. O frontend acompanha a validade do JWT e solicita sua renovação; o backend valida o token e autoriza cada operação.

As respostas JSON seguem o envelope `{ status, message, data }`, com erros por campo em `errors`. A aplicação depende das respostas reais dos serviços; os mocks dos testes não são utilizados como substitutos da API durante a execução normal.

Os documentos legais exibidos no cadastro e no perfil são obtidos da API. Seu conteúdo pode ser atualizado pela aba **Textos legais** do admin, sem alterar o código do frontend.

## PWA e rascunhos

A aplicação possui manifest, ícones e Service Worker. A instalação depende dos recursos oferecidos pelo navegador e de um contexto seguro, como HTTPS ou localhost no desenvolvimento.

O cache do Service Worker é limitado aos arquivos estáticos listados em `public/sw.js`. Páginas e respostas da API não são armazenadas por ele para navegação completa sem conexão.

Os rascunhos de veículo e manutenção são mantidos em `localStorage`, vinculados à conta e, no caso da manutenção, ao veículo. Registros de manutenção ou alerta enviados sem conexão podem ficar aguardando sincronização pelo formulário quando a conexão retornar. Isso exige sessão válida e o fluxo aberto; não utiliza sincronização em segundo plano pelo Service Worker.

Arquivos de comprovantes não são incluídos nos rascunhos offline e precisam ser selecionados novamente para envio com conexão.

## Estado atual do perfil

A consulta dos dados pessoais, a alteração de senha e a exclusão de conta estão integradas à API. Nome e documento permanecem somente para leitura.

A alteração de e-mail possui a interface e as validações iniciais, mas ainda não envia códigos, não valida OTP e não grava um novo endereço. A confirmação permanece desabilitada até a integração desse fluxo com o backend. Os detalhes estão em [Perfil e alteração de e-mail](docs/PERFIL-EMAIL-OTP.md).

## Comandos e validação

| Comando | Finalidade |
| --- | --- |
| `npm run dev` | Iniciar o servidor de desenvolvimento. |
| `npm test` | Executar os testes de `tests/*.test.js` com o Node.js Test Runner. |
| `npm run lint` | Executar o ESLint. |
| `npm run build` | Gerar o build de produção. |
| `npm start` | Servir um build de produção já gerado. |

Para validar alterações:

```bash
npm test
npm run lint
npm run build
```

Os testes cobrem contratos da API, autenticação, sessão, validações, regras da garagem, rascunhos, documentos legais e operações administrativas. Utilizam respostas controladas e não exigem um backend ativo.

Os roteiros que utilizam a API e o banco local ficam separados em [tests/integration](tests/integration/README.md). Eles não são executados por `npm test` e possuem preparação e limpeza próprias dos dados de teste.

### Produção

Com as variáveis de ambiente de produção configuradas:

```bash
npm ci
npm run build
npm start
```

A API, o envio de e-mails e o armazenamento de comprovantes são serviços configurados separadamente no backend.

## Estrutura do repositório

```text
src/app/
├── admin/                 # Painel, clientes da API e componentes administrativos
├── components/            # Componentes compartilhados e provedores
├── garagem/               # Veículos, manutenções, alertas e transferências
│   ├── _components/       # Formulários e elementos dos fluxos da garagem
│   └── _lib/              # API, validações, rascunhos, gastos e PDF
├── lib/                   # Validações e utilitários compartilhados
├── perfil/                # Perfil e operações de acesso à conta
├── *-api.js               # Clientes HTTP compartilhados
├── auth-session.js        # Persistência e leitura da sessão
├── session-store.js       # Estado compartilhado da sessão
├── layout.js              # Layout principal e provedores
├── manifest.js            # Manifest da PWA
└── page.js                # Acesso, cadastro e recuperação de senha

public/                    # Logos, ícones, fontes e Service Worker
tests/                     # Testes automatizados e roteiros de integração
docs/                      # Documentação complementar
scripts/                   # Utilitários de apoio
```
