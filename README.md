# ☁️ Projeto Prático: Amazon RDS, PostgreSQL e Alta Disponibilidade na AWS

![AWS](https://img.shields.io/badge/AWS-%23FF9900.svg?style=for-the-badge&logo=amazon-aws&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-%23316192.svg?style=for-the-badge&logo=postgresql&logoColor=white)
![DBeaver](https://img.shields.io/badge/DBeaver-%23382923.svg?style=for-the-badge&logo=dbeaver&logoColor=white)
![Status](https://img.shields.io/badge/Status-Conclu%C3%ADdo-success?style=for-the-badge)
## 📝 Descrição do Projeto
Neste laboratório prático, configuramos e acessamos um banco de dados PostgreSQL no Amazon RDS de forma remota utilizando o DBeaver. O projeto aborda conceitos essenciais de administração e infraestrutura de banco de dados na AWS, incluindo gerenciamento de Segurança de Rede, Backups, Restauração e Alta Disponibilidade.

## 🎯 Objetivo
O objetivo principal deste desafio foi criar uma instância PostgreSQL no Amazon RDS, permitir o acesso remoto com segurança, conectar via ferramenta de administração (DBeaver) e explorar funcionalidades críticas como snapshots, restore e failover. Na prática, este projeto demonstra como a AWS simplifica operações que exigiriam grande esforço operacional em ambientes tradicionais.

## 🛠️ Tecnologias e Serviços Utilizados
- **Amazon Web Services (AWS)**
- **Amazon RDS (Relational Database Service)**
- **PostgreSQL**
- **DBeaver** (Cliente de Banco de Dados)
- **VPC & Security Groups**

## 🚀 Passo a Passo Realizado

### 1. Criação da Instância no RDS
- Provisionamento de uma instância RDS utilizando a engine **PostgreSQL**.
- Configuração das credenciais iniciais (usuário *master* e senha).
- Definição da VPC, opções de armazenamento e tipo de disponibilidade.
<img width="720" height="488" alt="Tela de storage e conectividade" src="https://github.com/user-attachments/assets/bfc978d1-4741-4881-a1fc-289d06cc466a" />

### 2. Configuração de Storage, Backup e Conectividade
- Definição do tipo de armazenamento, capacidade alocada e *autoscaling* de storage.
- Configuração de janelas de manutenção, rotinas de backup automatizado e retenção de dados.
- Ajustes de criptografia e acessibilidade.
<img width="720" height="492" alt="Tela de storage" src="https://github.com/user-attachments/assets/b002e337-bf60-4bba-8314-98fd647f0e22" />

### 3. Ajuste do Security Group
- Edição das regras de entrada (*Inbound Rules*) no Security Group vinculado à instância.
- Liberação do tráfego TCP na porta padrão do PostgreSQL (**5432**) para permitir conexões externas seguras.
<img width="720" height="490" alt="Edição das regras do Security Group" src="https://github.com/user-attachments/assets/e41dac41-9d38-4334-93af-02a6d185d434" />

### 4. Conexão Remota via DBeaver
- Configuração da conexão no DBeaver utilizando o *endpoint* do RDS.
- Teste de conectividade utilizando o usuário *master*.
- Navegação bem-sucedida pelos *schemas* e tabelas do banco de dados provisionado.
<img width="720" height="512" alt="Conexão com DBeaver" src="https://github.com/user-attachments/assets/d7db88f8-c195-41b1-9557-26ba8bc903fc" />

### 5. Criação de Snapshot Manual
- Geração de um *snapshot* manual a partir do console do RDS.
- Criação de um ponto de restauração seguro para fins de backup, migração ou recuperação em caso de erros.
<img width="720" height="487" alt="Snapshot criada" src="https://github.com/user-attachments/assets/7b6b4d08-384d-4aee-8cc8-44ece44c5bdf" />

### 6. Restore a partir de Snapshot
- Execução do processo de *restore* utilizando o *snapshot* previamente criado.
- Provisionamento de uma nova instância baseada no backup, garantindo a continuidade operacional e demonstrando a facilidade de clonagem de ambientes na AWS.
<img width="720" height="492" alt="Tela de storage" src="https://github.com/user-attachments/assets/9021ed72-9be1-4ae8-9d80-33750218b415" />

### 7. Alta Disponibilidade (Multi-AZ) e Failover
- Configuração de arquitetura Multi-AZ, com instância principal e secundária (*standby*).
- Observação e validação do comportamento do banco de dados durante um processo de *failover*, confirmando a resiliência do RDS diante de indisponibilidades.
<img width="720" height="479" alt="failover" src="https://github.com/user-attachments/assets/c788bf8e-d30a-4d73-908e-9db5c00df7e5" />

### 8. Otimização de Custos e Alocação
- Comparação entre os modelos de alocação **Single-AZ** e **Multi-AZ**.
- Estudo sobre o uso de **Reserved Instances** (Instâncias Reservadas) visando previsibilidade e otimização financeira para ambientes de longo prazo.
<img width="720" height="487" alt="Tela de compra de reserved instance" src="https://github.com/user-attachments/assets/5e68c662-727d-47b2-938a-e68c6950738b" />

## 🧠 Principais Aprendizados
- Como provisionar e configurar uma instância PostgreSQL gerenciada pelo Amazon RDS.
- Boas práticas de liberação de acesso remoto via Security Groups.
- Conexão e integração do banco em nuvem com ferramentas locais (DBeaver).
- Gerenciamento de rotinas de backup e restauração via Snapshots.
- Como o modelo Multi-AZ garante alta disponibilidade (HA) e transparência em processos de failover.

## 👨‍💻 Sobre o Autor

**Allan Borges**  
Profissional em transição de carreira para a área de Cloud Computing com foco em AWS.  
🏆 **Certificações AWS:**
- AWS Certified Cloud Practitioner
- AWS Certified Solutions Architect — Associate
- AWS Certified Developer — Associate

---
🔗 **Links Úteis**
- 📖 **Artigo completo:** [Amazon RDS na Prática: Conexão Remota com PostgreSQL, Snapshots e Failover](https://medium.com/@alanborges195/amazon-rds-na-prática-conexão-remota-com-postgresql-snapshots-e-failover-ed715ca88245)
- 💼 **LinkedIn:** [Allan Borges](https://www.linkedin.com/in/allan-fborges/)
