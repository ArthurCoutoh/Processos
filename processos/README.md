# processos

Projeto Blazor Web App (ASP.NET Core) com MySQL para **listar, cadastrar, editar e excluir processos**, seguindo os materiais de PDS **Listagem de registros, Cadastro, Edição e Exclusão de Processo**.

## Funcionalidades

- `/processos`: lista registros e mostra o botão de lápis para editar.
- `/processos/cadastro`: usa formulário com validação e faz `INSERT`.
- `/processos/editar/{id}`: consulta o processo, preenche o mesmo formulário e faz `UPDATE`.
- ID inexistente: mostra **Processo não encontrado**.
- Cancelar: volta à listagem sem salvar.
- Situação: Aberto, Em análise, Pendente, Concluído ou Arquivado.
- `/processos/excluir/{id}`: mostra os dados do processo e permite confirmar a exclusão ou cancelar.

## Pré-requisitos

- SDK .NET 9 e MySQL ativo.
- IDE compatível com Blazor / C#.

## Executar

1. Execute `Configs/script_banco_processos.sql` no MySQL Workbench.
2. Altere `ConnectionStrings:MySqlConnection` em `appsettings.json` com os dados **locais** do seu banco. Nunca publique senhas reais nesse arquivo.
3. Na pasta do projeto, rode:

```bash
dotnet restore
dotnet build
dotnet run
```

4. Abra a URL mostrada no terminal e entre em `/processos`.

## Arquivos principais

| Arquivo | Finalidade |
| --- | --- |
| `Model/Processo.cs` | Entidade e validação de campos |
| `Configs/Conexao.cs` | Abertura de conexão MySQL |
| `Configs/DAOHelper.cs` | Leitura segura de campos `NULL` |
| `DAO/ProcessoDAO.cs` | `Listar`, `ObterPorId`, `Inserir`, `Atualizar` e `Excluir` |
| `Components/Pages/Processo/Index.razor` | Listagem e links de edição e exclusão |
| `Components/Pages/Processo/Cadastro.razor` | Mesmo formulário para cadastrar/editar |
| `Components/Pages/Processo/Excluir.razor` | Confirmação de exclusão |
| `Program.cs` | Registro de serviços com `AddScoped` |

## Data do processo

O formulário usa `DateOnly?`, conforme o material de cadastro e edição. A data é obrigatória ao salvar. O DAO converte a data do MySQL para `DateOnly` e, ao gravar, utiliza `ToDateTime(TimeOnly.MinValue)`.

## Verificações manuais

1. Cadastro: preencher campos, salvar e verificar nova linha na listagem.
2. Edição: clicar no lápis, conferir campos preenchidos, alterar e atualizar.
3. Obrigatórios: tentar salvar com número, data, interessado, assunto ou situação vazios.
4. ID inexistente: acessar `/processos/editar/999999`.
5. Cancelar: alterar algum campo e voltar sem salvar.
6. Exclusão: clicar na lixeira, cancelar para conferir que o registro permanece e confirmar a exclusão de um registro de teste.

**Observação:** não foi possível executar `dotnet build` neste ambiente, porque o SDK .NET não está instalado. É necessário rodar os testes na sua máquina.
