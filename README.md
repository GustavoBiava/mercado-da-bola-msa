# mercado-da-bola-msa

API de gestão do mercado de transferências de jogadores de futebol, construída em arquitetura de microsserviços (*MSA*).

## Propósito do sistema

O **mercado-da-bola-msa** permite gerenciar o ciclo de vida de um jogador no mercado da bola: cadastrar jogadores e clubes, vincular um jogador a um clube por meio de um contrato (com salário e multa rescisória) e transferi-lo de um clube para outro, mantendo o histórico dessas operações.

O sistema é composto por quatro microsserviços independentes, cada um com seu próprio banco de dados, que se comunicam por HTTP/REST.

## Usuários

| Usuário | Descrição |
|---|---|
| **Operador do mercado** | Pessoa responsável por cadastrar jogadores e clubes, registrar contratos e efetivar transferências, usando a API (por exemplo, via Scalar ou outra ferramenta de requisições). |
| **Aplicações consumidoras** | Front-ends e outros sistemas que consomem a API em nome do operador. |

> **Observação:** atualmente nenhum serviço exige autenticação, então não há distinção de perfis nem controle de acesso.

## Requisitos funcionais

### Jogadores
- **RF01** — Cadastrar jogador (nome, sobrenome, data de nascimento, pé dominante, posição, altura e nacionalidade). Todo jogador novo nasce com status `SemClube`. Regras: nome, sobrenome e nacionalidade obrigatórios; data de nascimento não pode ser futura; altura entre 1 e 300 cm.
- **RF02** — Consultar jogadores, por id ou em lista paginada, com filtros por nome, nacionalidade, pé dominante, posição e status.
- **RF03** — Alterar parcialmente os dados de um jogador (apenas os campos informados, com as mesmas validações do cadastro).
- **RF04** — Excluir um jogador.

### Clubes
- **RF05** — Cadastrar clube (nome, data de fundação, nacionalidade e URL do logo, opcional). Regras: nome e nacionalidade obrigatórios; data de fundação não pode ser futura; o status padrão é `Ativo`.
- **RF06** — Consultar clubes, por id ou em lista paginada, com filtros por nome, nacionalidade e status.
- **RF07** — Alterar parcialmente os dados de um clube.
- **RF08** — Excluir um clube.

### Contratos
- **RF09** — Registrar contrato entre um jogador e um clube (data de início, data de fim estimada, salário mensal, multa rescisória e descrição). Regras: o jogador e o clube precisam existir; um jogador só pode ter um contrato `Vigente` por vez; salário e multa devem ser maiores ou iguais a 1; ao registrar, o status do jogador passa para `Ativo`.
- **RF10** — Consultar contratos, por id ou em lista paginada, com filtros por status, jogador e clube.
- **RF11** — Alterar um contrato vigente (data de fim estimada, salário, multa e descrição). A alteração é feita por versionamento: o contrato anterior passa para `Invalido` e um novo contrato `Vigente` é criado com os dados atualizados.
- **RF12** — Rescindir um contrato vigente. O contrato passa para `Rescindido`, recebe a data de encerramento e o jogador volta ao status `SemClube`.

### Transferências
- **RF13** — Registrar transferência de um jogador para um novo clube (clube de destino, data de efetivação, valor da transferência e dados do novo contrato). Regras: o jogador precisa ter um contrato `Vigente`; o clube de destino deve ser diferente do clube atual; o valor deve ser maior ou igual a 1. A operação rescinde o contrato vigente e cria o novo contrato no clube de destino.
- **RF14** — Consultar transferências, por id ou em lista paginada, com filtros por jogador e clube de destino.

## Descritivo técnico

### Tecnologias

- C# / .NET 10 (ASP.NET Core Web API com controllers)
- Entity Framework Core 10 com SQLite (migrations aplicadas automaticamente na inicialização)
- OpenAPI + Scalar para documentação interativa (`/scalar`)
- Docker (um `Dockerfile` por serviço)
- Deploy no Render

### Arquitetura

```mermaid
flowchart LR
    T[TransferService] --> C[ContractService]
    T --> P[PlayerService]
    T --> K[TeamService]
    C --> P
    C --> K
```

Cada serviço tem seu próprio banco SQLite. A integridade entre serviços é garantida por referências lógicas (`JogadorId`, `ClubeId`), validadas por chamadas HTTP, e não por chaves estrangeiras.

### Microsserviços

| Serviço | Função | Interage com | Rota base | Porta (dev, http) | Banco |
|---|---|---|---|---|---|
| **PlayerService** | Cadastro e consulta de jogadores e do status de cada um (`Ativo`, `Lesionado`, `Suspenso`, `SemClube`, `Aposentado`). Não depende de outros serviços. | Chamado por **ContractService** (consulta e atualiza o status do jogador) e por **TransferService** (consulta). | `/api/Jogador` | 5298 | `Player.db` |
| **TeamService** | Cadastro e consulta de clubes (`Ativo`, `Inativo`). Não depende de outros serviços. | Chamado por **ContractService** e por **TransferService** (consulta). | `/api/Clube` | 5241 | `Team.db` |
| **ContractService** | Gerencia o vínculo entre jogador e clube (salário, multa, vigência). Valida jogador e clube no PlayerService e no TeamService e atualiza o status do jogador. Status do contrato: `Vigente`, `Invalido`, `Rescindido`. | Chama **PlayerService** e **TeamService**; chamado por **TransferService**. | `/api/Contrato` | 5297 | `Contract.db` |
| **TransferService** | Orquestra a transferência: valida jogador, clube e contrato vigente, rescinde o contrato atual, cria o novo contrato no clube de destino e registra a transferência. | Chama **ContractService**, **PlayerService** e **TeamService**. Não é chamado por outros serviços. | `/api/Transferencia` | 5296 | `Transfer.db` |

### Convenções da API

- Listagens paginadas com `Pagina` (padrão 1) e `TamanhoPagina` (padrão 20, máximo 100). A resposta vem no formato `{ itens, pagina, tamanhoPagina, totalItens, totalPaginas }`.
- Enums são serializados como texto.
- Alterações parciais usam `PATCH`.

### Configuração

Os endereços dos serviços dependentes são configurados no `appsettings.json` (ou por variável de ambiente):

| Serviço | Chaves |
|---|---|
| ContractService | `JogadorUrl`, `ClubeUrl` |
| TransferService | `JogadorUrl`, `ClubeUrl`, `ContratoUrl` |
| Todos | `ConnectionStrings__DefaultConnection`, `Cors__AllowedOrigins__0` |

## Ambiente de produção

| Serviço | URL | Documentação (Scalar) |
|---|---|---|
| PlayerService | https://playerservice-vrg8.onrender.com | https://playerservice-vrg8.onrender.com/scalar |
| TeamService | https://teamservice-iutd.onrender.com | https://teamservice-iutd.onrender.com/scalar |
| ContractService | https://contractservice.onrender.com | https://contractservice.onrender.com/scalar |
| TransferService | https://transferservice.onrender.com | https://transferservice.onrender.com/scalar |

## Como executar

Requisito: [.NET SDK 10](https://dotnet.microsoft.com/download).

Em terminais separados, suba primeiro o PlayerService e o TeamService, depois o ContractService e o TransferService:

```bash
cd PlayerService/PlayerService   && dotnet run --launch-profile http   # http://localhost:5298
cd TeamService/TeamService       && dotnet run --launch-profile http   # http://localhost:5241
cd ContractService/AppTemplate   && dotnet run --launch-profile http   # http://localhost:5297
cd TransferService/AppTemplate   && dotnet run --launch-profile http   # http://localhost:5296
```

Para execução local, aponte `JogadorUrl`, `ClubeUrl` e `ContratoUrl` para `http://localhost:<porta>` (por exemplo, em variáveis de ambiente); caso contrário, serão usadas as URLs do Render.

Com Docker, cada serviço pode ser construído e executado a partir da sua pasta:

```bash
docker build -t playerservice ./PlayerService
docker run -p 8080:8080 -v player-data:/data playerservice
```

## Limitações conhecidas

- **Transferência sem atomicidade:** o `TransferService` rescinde o contrato atual e cria o novo antes de validar o valor e a data da transferência. Se a validação falhar, o contrato antigo permanece rescindido, o novo existe e nenhuma transferência é registrada. O uso de uma **transação** resolveria o problema.
- **Sem autenticação:** nenhum serviço exige login nem controla acesso.
- **Erros viram 400:** qualquer falha, inclusive "não encontrado", retorna `400 Bad Request` com a mensagem em texto (não há `404`).
- **Sem testes e sem docker-compose:** não há testes automatizados nem orquestração local dos quatro serviços.
- **Chamadas síncronas:** a comunicação entre serviços é HTTP síncrona, sem retry nem timeout customizado; se um serviço dependente estiver fora do ar, a operação falha.
