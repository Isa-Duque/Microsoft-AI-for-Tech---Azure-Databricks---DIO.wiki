Aula 9 Curso DIO - Azure Databricks 
##CRIANDO OS RECURSOS NA PRATICA E REALIZANDO OPERAÇÕES SIMPLES DE CÓPIA DE ARQUIVOS##

RESUMO AULA:
Após a criação do Data Factory,
Configuração do Linked Service; parte de acesso ao ambiente e criar Integration runtimes.
Opção do Setup automático ou manual, onde é preciso colocar as chaves. manualmente.
Criando conexão com ambiente pricing através do integration runtimes.

"Para criar uma conexão com um ambiente de pricing (preços) através dos Integration Runtimes, você precisará configurar um Integration Runtime do tipo "Self-Hosted" ou "Azure" no seu ambiente Azure Data Factory ou Purview, dependendo da sua infraestrutura. Em seguida, poderá utilizar este Integration Runtime para interagir com o ambiente de pricing, seja ele um sistema interno, um serviço externo ou uma base de dados. 
Passos gerais:
1. Defina o Tipo de Integration Runtime:
Determine se você precisa de um "Self-Hosted" (auto-hospedado) para interagir com um ambiente local ou um "Azure" (em nuvem) para interagir com um serviço Azure. 
2. Crie o Integration Runtime:
Self-Hosted: Baixe e instale o Integration Runtime em uma máquina local e configure-o. 
Azure: Crie-o diretamente no portal do Azure Data Factory ou Purview. 
3. Configuração:
Self-Hosted: Insira a chave de autenticação fornecida pelo portal. 
Azure: Defina as configurações necessárias, como a região. " (Criando por IA)

