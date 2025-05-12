**Aula 9 Curso DIO - Azure Databricks **
**CRIANDO OS RECURSOS NA PRATICA E REALIZANDO OPERAÇÕES SIMPLES DE CÓPIA DE ARQUIVOS**

RESUMO AULA:
Após a criação do Data Factory,
Configuração do Linked Service; parte de acesso ao ambiente e criar Integration runtimes.
Opção do Setup automático ou manual, onde é preciso colocar as chaves. manualmente.
Criando conexão com ambiente pricing através do integration runtimes.

_"Para criar uma conexão com um ambiente de pricing (preços) através dos Integration Runtimes, você precisará configurar um Integration Runtime do tipo "Self-Hosted" ou "Azure" no seu ambiente Azure Data Factory ou Purview, dependendo da sua infraestrutura. Em seguida, poderá utilizar este Integration Runtime para interagir com o ambiente de pricing, seja ele um sistema interno, um serviço externo ou uma base de dados. _
_Passos gerais:_
_1. Defina o Tipo de Integration Runtime:_
_Determine se você precisa de um "Self-Hosted" (auto-hospedado) para interagir com um ambiente local ou um "Azure" (em nuvem) para interagir com um serviço Azure. _
_2. Crie o Integration Runtime:_
_Self-Hosted: Baixe e instale o Integration Runtime em uma máquina local e configure-o. _
_Azure: Crie-o diretamente no portal do Azure Data Factory ou Purview. _
_3. Configuração:_
_Self-Hosted: Insira a chave de autenticação fornecida pelo portal. _
_Azure: Defina as configurações necessárias, como a região. " (Criando por IA)_

*PIPELINE*
- Criar um data set, e para cria-lo precisa do liked service criado.

