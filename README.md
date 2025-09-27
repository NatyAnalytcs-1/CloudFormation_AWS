# Implementando sua Primeira Stack com AWS CloudFormation

O AWS CloudFormation é um serviço que transforma a criação e o gerenciamento de infraestrutura na nuvem em um processo automatizado, tratando sua infraestrutura como código (IaC - Infrastructure as Code).

## O que é e como funciona?

Em vez de criar recursos manualmente (clicando em botões no console da AWS), você descreve todos os componentes que precisa (como servidores, bancos de dados e redes) em um arquivo de texto chamado **template**. Este arquivo pode ser escrito em formato **JSON** ou **YAML**.

Ao enviar esse template para o CloudFormation, ele lê as instruções e cria todos os recursos na ordem correta, de forma automática. O conjunto de recursos criados a partir de um template é chamado de **Stack**. A grande vantagem é que você pode reutilizar esse template para replicar a mesma infraestrutura em diferentes ambientes (desenvolvimento, teste, produção) de forma rápida e consistente.


## Benefícios Principais

- **Automatize o Gerenciamento:** Elimine a necessidade de criar recursos manualmente. O CloudFormation cuida de todo o ciclo de vida da sua infraestrutura, desde a criação até a exclusão.
- **Escale com Confiança:** Replique sua infraestrutura complexa em minutos. Precisa de um novo ambiente para testes? Basta lançar uma nova stack com o mesmo template.
- **Padronize sua Infraestrutura:** Garanta que todos os ambientes sigam as mesmas configurações e práticas recomendadas, aumentando a segurança e a conformidade.

## Casos de Uso Comuns

- **Gerenciar Infraestrutura com DevOps:** Integre seus templates ao seu pipeline de CI/CD para automatizar a implantação de infraestrutura junto com o código da sua aplicação.
- **Escalar Aplicações em Produção:** Crie e gerencie de forma confiável a infraestrutura para aplicações críticas, garantindo consistência e alta disponibilidade.
- **Compartilhar Boas Práticas:** Crie templates padronizados para sua organização, permitindo que as equipes de desenvolvimento lancem novos projetos rapidamente e com segurança.

---

### Exemplo de Código: Criando um Servidor EC2 Simples

Vamos ver um exemplo prático. O código abaixo é um template em **YAML** que descreve uma **Stack** simples. O objetivo é criar um servidor web (uma instância EC2 do tipo `t2.micro` com Amazon Linux 2).

Este template faz o seguinte:
1.  Define um **parâmetro** para que você possa escolher o tipo de instância ao criar a stack.
2.  Define um **recurso**, que é a instância EC2 em si, especificando a imagem (AMI) e o tipo de instância.

```yaml
# Template CloudFormation para criar uma instância EC2 simples
# Versão do formato do template
AWSTemplateFormatVersion: '2010-09-09'

# Descrição do que o template faz
Description: >
  Este template cria uma instância EC2 simples (servidor virtual)
  com uma imagem Amazon Linux 2.

# Parâmetros de entrada que podem ser personalizados ao criar a Stack
Parameters:
  InstanceType:
    Description: 'Tipo da instância EC2 (ex: t2.micro, t3.small)'
    Type: String
    Default: 't2.micro'
    AllowedValues:
      - t2.micro
      - t3.small
      - t3.medium
    ConstraintDescription: 'Deve ser um tipo de instância válido.'

# A lista de recursos da AWS que serão criados
Resources:
  MyEC2Instance:
    Type: 'AWS::EC2::Instance' # Tipo do recurso: uma instância EC2
    Properties:
      InstanceType: !Ref InstanceType # Usa o valor do parâmetro InstanceType
      ImageId: 'ami-0c55b159cbfafe1f0' # AMI para Amazon Linux 2 na região us-east-1 (pode variar em outras regiões)
      Tags:
        - Key: Name
          Value: Meu-Servidor-Via-CloudFormation

# Saídas (Outputs) que são exibidas após a criação da Stack
Outputs:
  InstanceId:
    Description: 'O ID da instância EC2 criada'
    Value: !Ref MyEC2Instance
  PublicDNS:
    Description: 'O nome DNS público da instância'
    Value: !GetAtt MyEC2Instance.PublicDnsName
```
Para usar este template, você o salvaria em um arquivo (ex: minha-stack.yaml) e o enviaria para o serviço AWS CloudFormation através do console da AWS ou da linha de comando. Em poucos minutos, seu servidor estaria no ar!
