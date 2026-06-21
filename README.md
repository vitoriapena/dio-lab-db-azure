# Configuração de uma instância de Banco de Dados no Microsoft Azure

> Desafio prático da DIO para documentar a criação, configuração e utilização de um banco de dados na nuvem com o Microsoft Azure.

## Sobre o projeto

Este repositório reúne anotações, boas práticas e um roteiro de apoio para a criação de um **Banco de Dados SQL do Azure (Azure SQL Database)** pelo portal do Azure.

O laboratório permite praticar conceitos importantes de computação em nuvem, como organização de recursos, escolha de região, configuração de acesso, segurança de rede, acompanhamento de custos e exclusão dos serviços após os testes.

## Objetivos

- Aplicar os conceitos de banco de dados em nuvem em um ambiente prático;
- Criar e configurar um banco de dados SQL no Azure;
- Compreender a relação entre assinatura, grupo de recursos, servidor lógico e banco de dados;
- Registrar o processo de maneira clara e reutilizável;
- Utilizar o GitHub para compartilhar documentação técnica.

## Conceitos principais

| Conceito | Descrição |
| --- | --- |
| Assinatura | Unidade de cobrança e controle de acesso aos recursos do Azure. |
| Grupo de recursos | Contêiner lógico usado para organizar e gerenciar recursos relacionados. |
| Servidor SQL lógico | Ponto administrativo central dos bancos, logins, regras de firewall e políticas. Não representa uma máquina virtual dedicada. |
| Azure SQL Database | Banco de dados relacional gerenciado como serviço (PaaS). |
| Região | Localização geográfica do datacenter no qual os recursos são provisionados. |
| Regra de firewall | Regra que permite o acesso ao servidor a partir de um IP ou intervalo de IPs. |
| Microsoft Entra ID | Serviço de identidade da Microsoft, anteriormente chamado Azure Active Directory. |

## Arquitetura do laboratório

```text
Assinatura do Azure
└── Grupo de recursos
    └── Servidor SQL lógico
        ├── Regras de rede e firewall
        └── Banco de Dados SQL
            ├── Tabelas
            ├── Dados
            └── Consultas
```

## Pré-requisitos

- Conta Microsoft;
- Assinatura ativa do Azure;
- Acesso ao [Portal do Azure](https://portal.azure.com/);
- Permissão para criar recursos na assinatura;
- Cliente SQL opcional, como SQL Server Management Studio, Azure Data Studio ou a extensão MSSQL do Visual Studio Code.

> **Atenção:** os serviços do Azure podem gerar custos. Antes de confirmar a implantação, revise a estimativa apresentada pelo portal e, ao terminar o laboratório, exclua os recursos que não serão mais utilizados.

## Etapas realizadas

### 1. Acessar o serviço

No Portal do Azure:

1. Pesquisar por `Bancos de dados SQL`;
2. Selecionar **Criar**;
3. Escolher a criação de um banco de dados SQL individual.

### 2. Definir os dados básicos

Na guia **Básico**, informar:

- **Assinatura:** assinatura utilizada no laboratório;
- **Grupo de recursos:** criar um novo ou selecionar um existente;
- **Nome do banco de dados:** utilizar um nome descritivo;
- **Servidor:** criar ou selecionar um servidor SQL lógico;
- **Ambiente de carga de trabalho:** desenvolvimento, para fins de estudo;
- **Computação e armazenamento:** selecionar uma configuração compatível com o laboratório.

Uma convenção simples de nomes ajuda a identificar os recursos:

```text
Grupo de recursos: rg-dio-sql-lab
Servidor lógico:   sql-dio-lab-<identificador-unico>
Banco de dados:    db-dio-lab
```

O nome do servidor precisa ser globalmente exclusivo no Azure.

### 3. Criar o servidor lógico

Para criar o servidor, configurar:

- Nome globalmente exclusivo;
- Região próxima dos usuários ou dos demais recursos da solução;
- Método de autenticação;
- Usuário administrador;
- Senha forte.

As credenciais não devem ser armazenadas neste repositório, em arquivos de código ou em capturas de tela.

### 4. Escolher a capacidade

Para um laboratório, uma opção de desenvolvimento com camada de uso geral e computação sem servidor pode reduzir custos. A escolha exata depende da oferta disponível na assinatura.

Antes de implantar, conferir:

- Modelo de compra;
- Quantidade de vCores ou DTUs;
- Limite de armazenamento;
- Redundância dos backups;
- Pausa automática, quando disponível;
- Previsão de custo mensal.

### 5. Configurar a rede

Para permitir uma conexão local durante o laboratório:

1. Selecionar o método de conectividade apropriado;
2. Se utilizar um ponto de extremidade público, adicionar somente o IP público atual do cliente;
3. Manter a versão mínima de TLS recomendada pelo portal;
4. Evitar liberar intervalos amplos de endereços;
5. Habilitar o acesso de serviços do Azure apenas quando houver necessidade.

Por padrão, o firewall do servidor lógico bloqueia conexões pelo ponto de extremidade público até que uma regra permita o endereço de origem.

### 6. Revisar e criar

Na página **Revisar + criar**:

1. Conferir nomes, região, autenticação, rede e estimativa de custos;
2. Aguardar a validação da configuração;
3. Selecionar **Criar**;
4. Aguardar a conclusão da implantação;
5. Abrir o recurso criado.

### 7. Testar o banco

É possível testar a conexão pelo **Editor de consultas** do portal ou por uma ferramenta cliente. Exemplo de script:

```sql
CREATE TABLE Tarefas (
    Id INT IDENTITY(1,1) PRIMARY KEY,
    Titulo NVARCHAR(100) NOT NULL,
    Concluida BIT NOT NULL DEFAULT 0,
    CriadaEm DATETIME2 NOT NULL DEFAULT SYSDATETIME()
);

INSERT INTO Tarefas (Titulo)
VALUES
    (N'Criar o banco no Azure'),
    (N'Documentar o laboratório no GitHub');

SELECT Id, Titulo, Concluida, CriadaEm
FROM Tarefas
ORDER BY Id;
```

O retorno das duas linhas confirma a criação da tabela, a inserção dos registros e a execução da consulta.

## Evidências do laboratório

Adicione capturas próprias nesta seção após executar o laboratório. Antes de publicar, oculte assinaturas, endereços IP, nomes de usuário, cadeias de conexão e outros dados sensíveis.

Sugestões de evidências:

- Tela de revisão da configuração, sem credenciais;
- Implantação concluída;
- Visão geral do banco de dados;
- Resultado da consulta SQL;
- Exclusão do grupo de recursos ao final.

Exemplo de organização:

```text
images/
├── 01-revisao-configuracao.png
├── 02-implantacao-concluida.png
├── 03-visao-geral-banco.png
└── 04-resultado-consulta.png
```

## Dicas e boas práticas

- Use nomes padronizados e tags para facilitar a identificação dos recursos;
- Mantenha recursos relacionados no mesmo grupo quando eles tiverem o mesmo ciclo de vida;
- Selecione a região considerando latência, disponibilidade do serviço e requisitos legais;
- Conceda somente os acessos necessários;
- Prefira autenticação pelo Microsoft Entra ID em cenários reais;
- Nunca publique senhas, chaves ou cadeias de conexão;
- Restrinja as regras de firewall aos IPs necessários;
- Configure alertas e orçamento no Microsoft Cost Management;
- Exclua o grupo de recursos ao encerrar um laboratório descartável.

## Problemas comuns

| Problema | Possível causa | Verificação |
| --- | --- | --- |
| Falha ao conectar | IP não autorizado | Atualizar a regra de firewall com o IP público atual. |
| Login recusado | Credencial ou método de autenticação incorreto | Confirmar usuário, senha e tipo de autenticação. |
| Servidor indisponível | Nome ou endereço incorreto | Usar o endereço no formato `servidor.database.windows.net`. |
| Conexão bloqueada | Porta de saída fechada | Verificar a liberação da porta TCP 1433 na rede local. |
| Custo acima do esperado | Camada superdimensionada ou recurso ativo | Revisar a capacidade, os alertas e os recursos implantados. |
| Nome de servidor rejeitado | Nome já utilizado | Escolher outro nome, pois ele deve ser globalmente exclusivo. |

## Limpeza dos recursos

Ao terminar:

1. Acessar **Grupos de recursos**;
2. Selecionar o grupo utilizado no laboratório;
3. Conferir se ele contém somente recursos descartáveis;
4. Selecionar **Excluir grupo de recursos**;
5. Informar o nome solicitado e confirmar a exclusão;
6. Verificar posteriormente se os recursos foram removidos.

Excluir o grupo remove os recursos contidos nele. Essa ação deve ser executada com cuidado em ambientes compartilhados.

## Aprendizados

O laboratório demonstra que o Azure SQL Database reduz o trabalho de administração da infraestrutura física e do sistema operacional. Ainda assim, decisões sobre capacidade, autenticação, rede, proteção de dados, monitoramento e custos continuam sendo responsabilidade de quem projeta a solução.

Também ficou evidente que uma boa documentação deve registrar não apenas o caminho seguido no portal, mas as decisões tomadas, os riscos observados e a forma correta de validar e encerrar o ambiente.

## Material complementar

O arquivo [docs/guia-pratico.md](docs/guia-pratico.md) contém um checklist de execução, consultas úteis, recomendações de segurança e comandos opcionais da Azure CLI.

## Referências

- [Criar um banco de dados individual no Azure SQL Database](https://learn.microsoft.com/azure/azure-sql/database/single-database-create-quickstart?view=azuresql)
- [Regras de firewall de IP do Azure SQL Database](https://learn.microsoft.com/azure/azure-sql/database/firewall-configure?view=azuresql)
- [Editor de consultas do Azure SQL Database](https://learn.microsoft.com/azure/azure-sql/database/query-editor?view=azuresql)
- [Visão geral do Azure SQL Database](https://learn.microsoft.com/azure/azure-sql/database/sql-database-paas-overview?view=azuresql)
- [Microsoft Cost Management](https://learn.microsoft.com/azure/cost-management-billing/cost-management-billing-overview)

---

Projeto desenvolvido como parte de um desafio prático de Microsoft Azure da [Digital Innovation One](https://www.dio.me/).
