# CentralHub

[![CI](https://github.com/KaikyBrener/centralhub/actions/workflows/ci.yml/badge.svg)](https://github.com/KaikyBrener/centralhub/actions/workflows/ci.yml)

Sistema para cadastrar e operar centrais de alarme de fabricantes diferentes (JFL e Intelbras) a partir de uma única interface: prédios, centrais, teste de conexão, eventos, zonas, partições e saídas PGM, com histórico de cada operação.

O ponto central do projeto é a integração com o protocolo de cada fabricante. Cada central é tratada pela mesma interface (`ICentralAdapter`), e cada fabricante tem o seu adapter no SDK.

> MVP em desenvolvimento. A integração com a JFL está implementada e conferida contra capturas reais de uma Active 32 Duo, mas **ainda não foi validada em hardware** nos modelos-alvo. A da Intelbras é parcial. Detalhes em [Estado atual](#estado-atual).

## Funcionalidades

- Cadastro de prédios e das centrais de cada prédio (IP, porta, usuário e senha).
- Teste de conexão com status e latência.
- **JFL (Active 100 Bus e Active 20):** o CentralHub funciona como servidor de monitoramento: a central conecta nele (porta 9090 por padrão), e o sistema recebe eventos Contact ID, mostra o estado de partições e zonas e envia arme/desarme, bypass e comandos de PGM (ligar, desligar e pulso).
- **Intelbras (ISECNet):** autenticação, leitura de modelo e firmware e bypass de zonas.
- Histórico de comandos com o resultado (`sucesso`) e histórico de eventos.
- Verificação periódica de conectividade das centrais cadastradas (a cada 30 s).
- Senha da central criptografada no banco (ASP.NET Core Data Protection), nunca devolvida pela API nem registrada em log.
- Toda a API exige uma chave no header `X-Api-Key`.
- Painel web: Dashboard, Prédios, Centrais, Operação, Eventos, Logs de protocolo, Zonas, Partições, PGMs, Dispositivos e Programação.

## Tecnologias

| Camada | Tecnologia |
|---|---|
| API | C#, ASP.NET Core 9, Entity Framework Core, SQLite, Swagger |
| SDK | Biblioteca .NET 9 com os adapters e os protocolos (ISECNet, quadro binário JFL, Contact ID) |
| Front-end | React, TypeScript, Vite, Bootstrap 5, SweetAlert2, Axios, React Router |
| Testes | xUnit, WebApplicationFactory, SQLite em memória, simulador de central JFL |
| CI | GitHub Actions em push na `main` e em pull requests (build da API e do front, testes) |

## Arquitetura

```
CentralHub/
├── Backend/CentralHub.Api       API: controllers, serviços, EF Core, listener JFL (serviço em segundo plano)
├── SDK/CentralHub.SDK           Adapters: Intelbras, JFL, Fake, NaoIdentificado e AdapterFactory
│   └── Adapters/Jfl/            servidor, sessão, codificador e decodificador do protocolo JFL
├── Tests/CentralHub.SDK.Tests   testes do SDK (inclui capturas reais da Active 32 Duo)
├── Tests/CentralHub.Api.Tests   testes de integração da API
├── Frontend/                    painel React
└── docs/                        guia de uso, front-end e integração JFL
```

A API escolhe o adapter pelo fabricante salvo na central. Para um fabricante novo, basta implementar `ICentralAdapter` e registrá-lo no `AdapterFactory`. O `FakeAdapter` simula uma central para desenvolver sem hardware.

## Como rodar

Requisitos: .NET 9 SDK e Node.js 20 ou superior.

### Chave de API (obrigatória)

A API não sobe sem a configuração `ApiKey`, e toda requisição precisa enviar o mesmo valor no header `X-Api-Key`. A chave não fica em arquivo versionado:

```bash
# User Secrets (desenvolvimento)
cd Backend/CentralHub.Api
dotnet user-secrets set "ApiKey" "uma-chave-longa-e-aleatoria"

# ou variável de ambiente
export ApiKey="uma-chave-longa-e-aleatoria"        # Linux/macOS
$env:ApiKey = "uma-chave-longa-e-aleatoria"        # PowerShell
```

No front, copie `Frontend/.env.example` para `Frontend/.env.local` e preencha `VITE_API_KEY` com a mesma chave. No Swagger, use o botão "Authorize".

### API

```bash
cd Backend/CentralHub.Api
dotnet run
```

Swagger em `http://localhost:5000/swagger`. O banco SQLite (`centralhub.db`) é criado na primeira execução. Em `Development`, o teste de conexão usa o `FakeAdapter` quando a central não responde (`UsarAdapterFake` em `appsettings.Development.json`).

### Front-end

```bash
cd Frontend
npm install
npm run dev
```

Aplicação em `http://localhost:5173`.

## Configuração

| Chave | Uso |
|---|---|
| `ApiKey` | Chave exigida no header `X-Api-Key` (obrigatória, fora do Git) |
| `Jfl:Enabled`, `Jfl:Port`, `Jfl:BindAddress` | Servidor de monitoramento JFL (padrão: ligado, porta 9090) |
| `Jfl:KeepAliveMinutes`, `Jfl:AcceptUnknownPanels`, `Jfl:ReadOnly`, `Jfl:LogRawFrames` | Supervisão, aceite de centrais novas, modo só leitura e log dos quadros brutos |
| `UsarAdapterFake` | Usa o `FakeAdapter` quando a central não responde (só em `Development`) |
| `DataProtection:KeysPath` | Pasta das chaves que criptografam as senhas (padrão: `keys/` ao lado da API) |
| `VITE_API_URL`, `VITE_API_KEY` | Endereço e chave da API no front |

Como configurar a central JFL para apontar para o CentralHub: [docs/INTEGRACAO_JFL.md](docs/INTEGRACAO_JFL.md), seção 5.

## Testes

```bash
dotnet test CentralHub.sln
```

São 106 testes (SDK e API). Os da API sobem a aplicação em memória com SQLite em memória e uma chave própria. Os do protocolo JFL usam capturas reais de uma Active 32 Duo e um simulador de central; **o simulador não substitui hardware**. O front ainda não tem testes automatizados.

## Estado atual

MVP em desenvolvimento, parado desde 04/11/2026.

| Parte | Situação |
|---|---|
| JFL: servidor de monitoramento, eventos, status, zonas, partições, arme/desarme, bypass, PGM | Implementado e testado com capturas e simulador. Sem validação em Active 100 Bus ou Active 20 reais; a lista do que conferir está em [docs/INTEGRACAO_JFL.md](docs/INTEGRACAO_JFL.md), seção 7 |
| Intelbras: autenticação, modelo e firmware, bypass | Implementado com opcodes de fontes não oficiais, sem validação em hardware |
| Intelbras: PGM e consulta de zonas | Não implementado: os comandos de PGM respondem `sucesso = false` com "Protocolo não implementado" |
| Cadastro, histórico, chave de API, criptografia das senhas | Funcionando, com testes de integração |
| Front-end | Telas ligadas à API; sem testes |

## Limitações conhecidas

- **A chave de API é única e vai embutida no JavaScript** (`VITE_API_KEY`): quem abre o front consegue lê-la. Não há usuários, perfis nem auditoria por pessoa. Use só em rede local ou confiável, com HTTPS fora do `localhost`.
- **Chaves do Data Protection em arquivo XML** sem proteção extra. Quem tiver a pasta `keys` e o banco consegue descriptografar as senhas; quem perder a pasta perde as senhas gravadas. Faça backup da pasta e nunca a versione.
- **Sem migrations na `main`:** o banco é criado com `EnsureCreated`, e colunas novas são adicionadas por um ajuste manual (`SchemaUpdater`). A troca por migrations do EF Core está pronta na branch `melhorias-fabricante-keepalive-migrations`, ainda não integrada.
- A escolha do fabricante no teste de conexão é uma heurística de porta seguida de conexão TCP.
- Senhas gravadas antes da criptografia continuam em texto até a central ser salva de novo.

## Pendências

**Altas**

1. **Atualizar para .NET 10.** O .NET 9 deixou de receber correções de segurança em 10/11/2026.
2. Integrar ou encerrar a branch `melhorias-fabricante-keepalive-migrations` (5 commits: migrations do EF Core, keep-alive em paralelo, bloqueio de central sem fabricante reconhecido).
3. Validar a integração JFL em hardware real, seguindo o checklist de `docs/INTEGRACAO_JFL.md`.

**Médias**

4. Substituir a chave de API única por autenticação de usuários antes de qualquer uso fora da rede local.
5. Testes do front-end.
6. Intelbras: obter a documentação oficial do ISECNet para PGM e zonas (há `TODO` no SDK marcando cada ponto sem confirmação).

**Baixas**

7. Remover do repositório `gitignore.txt` (duplicata do `.gitignore`), `Frontend/tsconfig.tsbuildinfo` e `.vscode/`.
8. `AUDITORIA_CENTRALHUB.md` está na raiz; mover para `docs/` junto dos outros documentos.

## Documentação

- [Guia de uso](docs/GUIA_DE_USO.md)
- [Front-end](docs/FRONTEND.md)
- [Integração JFL](docs/INTEGRACAO_JFL.md)
- [Auditoria técnica](AUDITORIA_CENTRALHUB.md)
