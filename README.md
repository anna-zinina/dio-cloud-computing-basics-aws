# RELATÓRIO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS

**Data:** 18/01/2026  
**Empresa:** Abstergo Industries  
**Responsável:** Anna Zinina  

---

## Introdução

Este relatório apresenta o processo de implementação de ferramentas em nuvem na empresa **Abstergo Industries**, realizado por **Anna Zinina**.  
O objetivo do projeto foi elencar **três serviços da AWS** com a finalidade de promover a **redução imediata de custos operacionais**, considerando o contexto de uma empresa tradicional e com baixo nível de digitalização.

---

## Descrição do Projeto

O projeto de implementação foi dividido em **três etapas**, cada uma com objetivos específicos. A seguir, são descritas as etapas do projeto e os respectivos serviços selecionados.

---

### Etapa 1

**Nome da ferramenta:** Amazon S3  

**Foco da ferramenta:** Armazenamento de objetos com alta durabilidade e baixo custo  

**Descrição de caso de uso:**  

O **Amazon S3** foi selecionado para armazenar arquivos corporativos, backups e documentos que anteriormente eram mantidos em servidores locais ou em volumes de armazenamento acoplados a instâncias EC2.

Com o uso do S3, a empresa reduz custos relacionados a:
- Manutenção de servidores de armazenamento;
- Escalabilidade manual de disco;
- Risco de perda de dados.

Além disso, o serviço permite o pagamento apenas pelo volume efetivamente armazenado, oferecendo alta durabilidade e eliminando a necessidade de infraestrutura dedicada para armazenamento.

---

### Etapa 2

**Nome da ferramenta:** Amazon EC2  

**Foco da ferramenta:** Computação em nuvem para substituição de servidor local  

**Descrição de caso de uso:**  

Considerando o contexto de uma distribuidora farmacêutica tradicional, presume-se a existência de ao menos um **servidor local** utilizado para centralizar arquivos, executar rotinas internas e apoiar processos administrativos e operacionais.

O **Amazon EC2** foi selecionado como alternativa a esse servidor físico, permitindo que a empresa migre sua infraestrutura básica para a nuvem, reduzindo custos relacionados a:
- Aquisição e manutenção de hardware;
- Consumo de energia elétrica;
- Espaço físico dedicado a servidores;
- Suporte técnico local e riscos de indisponibilidade.

Com o EC2, a empresa passa a utilizar um servidor virtual sob demanda, com possibilidade de redimensionamento conforme a necessidade, pagando apenas pelos recursos efetivamente utilizados. Essa abordagem contribui para a redução de custos operacionais imediatos e representa um primeiro passo realista na digitalização da infraestrutura da empresa.

---

### Etapa 3

**Nome da ferramenta:** AWS Lambda  

**Foco da ferramenta:** Automação de tarefas operacionais sem necessidade de servidores dedicados  

**Descrição de caso de uso:**  

Em um ambiente de distribuição farmacêutica, é comum a existência de **tarefas operacionais repetitivas**, como organização de documentos, validação de arquivos, geração de relatórios simples e conferência de padrões de informação (por exemplo, datas, lotes e formatos).

O **AWS Lambda** foi escolhido para automatizar esse tipo de tarefa, permitindo a execução de pequenas rotinas de processamento de forma automática, sem a necessidade de manter servidores em funcionamento contínuo.

A utilização do Lambda contribui para a redução de custos ao:
- Eliminar a necessidade de servidores dedicados para tarefas pontuais;
- Reduzir esforço manual e retrabalho operacional;
- Cobrar apenas pelo tempo de execução das funções.

Dessa forma, o serviço apoia a otimização de processos internos, melhora a eficiência operacional e reduz custos associados a atividades repetitivas, sem exigir uma transformação tecnológica complexa ou imediata.

---

## Conclusão

A implementação dos serviços **Amazon S3**, **Amazon EC2** e **AWS Lambda** na empresa *Abstergo Industries* tem como resultado esperado a **redução imediata de custos operacionais**, ao mesmo tempo em que estabelece uma base inicial para a digitalização de processos internos.

O uso de serviços gerenciados da AWS permite que a empresa foque em suas atividades principais, reduzindo a complexidade técnica e aumentando a eficiência operacional. Recomenda-se a continuidade da utilização das ferramentas implementadas e a avaliação gradual de novas tecnologias, conforme a maturidade tecnológica da empresa evolua.

---

## Anexos

- Documentação introdutória dos serviços AWS utilizados;  
- Diagramas conceituais simples de arquitetura;  
- Materiais de apoio do curso.

---

**Assinatura do Responsável pelo Projeto:**  

Anna Zinina
