# Guia prático e checklist

Este material complementa o README com itens que podem ser conferidos durante a execução do laboratório.

## Checklist antes da criação

- [ ] A assinatura correta foi selecionada;
- [ ] O grupo de recursos tem um nome claro;
- [ ] A região escolhida atende ao objetivo do laboratório;
- [ ] O nome do servidor lógico é globalmente exclusivo;
- [ ] A senha é forte e não será registrada no GitHub;
- [ ] A camada de serviço é adequada para estudo;
- [ ] A estimativa de custo foi revisada;
- [ ] A regra de firewall será limitada ao IP necessário;
- [ ] O recurso poderá ser excluído ao final.

## Checklist depois da criação

- [ ] A implantação foi concluída sem erros;
- [ ] O banco aparece no grupo de recursos esperado;
- [ ] O endereço do servidor foi identificado;
- [ ] A conexão foi testada;
- [ ] Uma tabela foi criada;
- [ ] Dados de teste foram inseridos e consultados;
- [ ] As evidências foram capturadas sem informações sensíveis;
- [ ] O custo do recurso foi consultado;
- [ ] O grupo de recursos foi excluído, caso seja descartável.

## Consultas úteis

### Confirmar o banco atual

```sql
SELECT DB_NAME() AS BancoAtual;
```

### Consultar a data e a versão do mecanismo

```sql
SELECT
    SYSDATETIME() AS DataHoraServidor,
    @@VERSION AS VersaoMecanismo;
```

### Listar tabelas do usuário

```sql
SELECT
    s.name AS Esquema,
    t.name AS Tabela
FROM sys.tables AS t
INNER JOIN sys.schemas AS s
    ON s.schema_id = t.schema_id
ORDER BY s.name, t.name;
```

### Verificar regras de firewall do servidor

Execute no banco `master` com uma conta autorizada:

```sql
SELECT
    name,
    start_ip_address,
    end_ip_address,
    create_date,
    modify_date
FROM sys.firewall_rules
ORDER BY name;
```

## Criação opcional com Azure CLI

Os comandos abaixo são um roteiro. Substitua os valores entre `< >` e não grave senhas no histórico, no código ou no repositório.

```bash
az login
az account set --subscription "<id-ou-nome-da-assinatura>"

az group create \
  --name "rg-dio-sql-lab" \
  --location "brazilsouth"

az sql server create \
  --resource-group "rg-dio-sql-lab" \
  --name "<nome-globalmente-unico>" \
  --location "brazilsouth" \
  --admin-user "<usuario-administrador>" \
  --admin-password "<senha-forte>"

az sql server firewall-rule create \
  --resource-group "rg-dio-sql-lab" \
  --server "<nome-globalmente-unico>" \
  --name "PermitirMeuIP" \
  --start-ip-address "<seu-ip-publico>" \
  --end-ip-address "<seu-ip-publico>"

az sql db create \
  --resource-group "rg-dio-sql-lab" \
  --server "<nome-globalmente-unico>" \
  --name "db-dio-lab" \
  --edition "GeneralPurpose" \
  --compute-model "Serverless" \
  --family "Gen5" \
  --capacity 2
```

As opções e ofertas disponíveis podem variar conforme a região, a assinatura e as atualizações da plataforma. Confirme os parâmetros na documentação oficial e revise o custo antes da criação.

## Remoção opcional com Azure CLI

Primeiro, confirme os recursos existentes:

```bash
az resource list \
  --resource-group "rg-dio-sql-lab" \
  --output table
```

Depois de confirmar que o grupo contém somente recursos descartáveis:

```bash
az group delete \
  --name "rg-dio-sql-lab"
```

## Segurança

- Não use a conta administrativa nas aplicações;
- Crie identidades e usuários com o menor privilégio necessário;
- Prefira Microsoft Entra ID e identidades gerenciadas quando aplicável;
- Use Private Endpoint em ambientes que não devem expor acesso público;
- Mantenha TLS habilitado;
- Revise logs, auditoria e alertas;
- Armazene segredos em um serviço apropriado, como o Azure Key Vault;
- Não inclua dados reais ou pessoais em laboratórios.

## Custos

Antes e depois do laboratório:

1. Consulte a estimativa exibida na configuração do banco;
2. Acesse o Microsoft Cost Management;
3. Filtre os custos pelo grupo de recursos;
4. Configure um orçamento e alertas quando necessário;
5. Verifique se recursos de teste continuam ativos;
6. Exclua o que não será reutilizado.

## Roteiro para as evidências

Cada captura deve mostrar uma etapa relevante e ter uma legenda no README. Uma boa evidência demonstra:

- Qual recurso foi criado;
- Qual configuração foi escolhida;
- Se a implantação foi concluída;
- Se a consulta funcionou;
- Se os recursos descartáveis foram removidos.

Evite mostrar:

- IDs completos de assinatura;
- Endereços IP;
- Usuários administrativos;
- Senhas;
- Cadeias de conexão;
- Tokens e chaves;
- Informações pessoais.
