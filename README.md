# Minha Primeira Stack com AWS CloudFormation

Este repositório documenta a conclusão do desafio **Criando minha Primeira Stack com AWS CloudFormation**, da DIO.

## Objetivo

Criar uma stack na AWS usando um template YAML, acompanhar os eventos de provisionamento e excluir os recursos ao final do laboratório.

## O que foi criado

A stack cria um bucket Amazon S3 com:

- criptografia AES-256
- versionamento habilitado
- bloqueio completo de acesso público
- tags para identificação do projeto e do ambiente
- outputs com o nome e o ARN do bucket

O template está em [`template.yaml`](template.yaml).

## Tecnologias e conceitos

- AWS CloudFormation
- Amazon S3
- Templates YAML
- Recursos, parâmetros e outputs
- Infraestrutura como Código (IaC)
- Console da AWS e AWS CLI

## Estrutura do projeto

```text
.
├── template.yaml
└── README.md
```

## Como implantar pelo console da AWS

1. Acesse o console do AWS CloudFormation.
2. Selecione **Criar stack** > **Com novos recursos (standard)**.
3. Em **Especificar um modelo**, envie o arquivo `template.yaml`.
4. Defina o nome da stack, por exemplo `dio-primeira-stack`.
5. Selecione o ambiente desejado no parâmetro **EnvironmentName**.
6. Revise a configuração e finalize em **Enviar**.
7. Aguarde o status `CREATE_COMPLETE`.
8. Consulte a guia **Saída** para obter o nome e o ARN do bucket.

## Como implantar pela AWS CLI

Execute os comandos a partir da raiz deste repositório:

```bash
aws cloudformation validate-template --template-body file://template.yaml
```

No PowerShell, use este formato para os parâmetros:

```powershell
aws cloudformation create-stack `
  --stack-name dio-primeira-stack `
  --template-body file://template.yaml `
  --parameters ParameterKey=EnvironmentName,ParameterValue=dev
```

> Se o bucket ainda não tiver sido criado com os parâmetros informados, aguarde a conclusão da stack antes de executar operações no bucket.

## Atualizar a stack

Depois de alterar o template ou um parâmetro:

```powershell
aws cloudformation update-stack `
  --stack-name dio-primeira-stack `
  --template-body file://template.yaml `
  --parameters ParameterKey=EnvironmentName,ParameterValue=test
```

O CloudFormation mostrará os recursos que serão alterados por meio da ação **Criar conjunto de alterações** no console ou pelo recurso **Change Set** da AWS.

## Verificação

Confirme que:

- a stack terminou com o status `CREATE_COMPLETE`;
- o recurso `DataBucket` está listado com o status `CREATE_COMPLETE`;
- a guia **Saída** apresenta `BucketName` e `BucketArn`;
- a criptografia, o versionamento e o bloqueio de acesso público estão configurados no bucket.

## Excluir os recursos

No console: selecione a stack e clique em **Excluir**.

Pela AWS CLI:

```powershell
aws cloudformation delete-stack --stack-name dio-primeira-stack
aws cloudformation wait stack-delete-complete --stack-name dio-primeira-stack
```

O bucket criado por este template não possui objetos configurados como permanentes. Antes de excluir a stack em uma conta real, remova manualmente eventuais objetos e versões existentes.

## Aprendizados

- Templates CloudFormation são arquivos de infraestrutura como código.
- Recursos podem depender uns dos outros e o CloudFormation gerencia essa ordem.
- O status da stack facilita acompanhar falhas e identificar em qual recurso ocorreu o problema.
- Parameters tornam o template reutilizável entre ambientes.
- Outputs tornam valores importantes disponíveis após a criação dos recursos.
- O tratamento de recursos compartilhados e a exclusão controlada evitam perda acidental de dados.
