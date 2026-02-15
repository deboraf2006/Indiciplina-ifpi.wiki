# 1. Visão Geral
O modelo de classes foi projetado para representar as principais entidades e seus relacionamentos no processo de gestão de infrações. A estrutura utiliza herança (Generalização) para agrupar papéis de usuários e associações para conectar as diferentes partes do fluxo, desde o registro da infração até sua conclusão.

# 2. Diagrama de Classes
O diagrama abaixo oferece uma representação visual do modelo.
<img width="1010" height="944" alt="Diagrama de classes FINALIZADO 1 drawio" src="https://github.com/user-attachments/assets/8fcb6790-8419-46fe-9445-d4c7c400bc83" />




# 3. Catálogo de Classes
A seguir, uma descrição detalhada de cada classe, suas responsabilidades e atributos principais.

|Classe|Descrição|Atributos Principais|
|------|---------|--------------------|
|Usuário|Superclasse abstrata que representa qualquer pessoa que interage com o sistema.|Nome,senha,cpf, telefone,email, ID|
|Aluno|Subclasse de Usuário. Representa o estudante que cometeu a infração.|matricula, turma,idade|
|Responsável| Subclasse de Usuário. Representa o responsável pelo aluno.|
|Servidor|Subclasse de usuário. Representa os professores, coodenadores e equipe escolar.|Siape, cargo.|
|Curso|Classe  que tem ligação com Aluno e Servidor.|Nome,codigo,coordenador, carga horaria.
|Cargo|Classe que tem ligação com o servidor. |cargo ,id_cargo.
|Infração|Classe que tem ligação com servidor.| Guarda o registro de infração cometido pelo o aluno|Tipo-penalidade,nome_aluno,id_do_registrador,duração.
|Penalidade|Classe que tem relação com infração,e guarda o tipo de penalidade que sera aplicada.|Id, Nome, Nivel, descrição, duração_padrão.
|Notificação|Classe que tem ligação com infração.|Guarda informações sobre o registro de infrações. | Id,data_criacao,data_envio,_destinatario, registrador,mensagem.
|Ata de relatorio|Guarda informações sobre o relato das partes envolvidas em uma reunião.|data,hora, descricao.
|Assinatura|Representa o ato formal de confirmação do processo disciplinar. É o registro da assinatura do usuário e servidor (aluno, responsável e servidor(direção ,etc)) que valida e conclui a penalidade aplicada.|Nome e data.

# 4. Dicionário de Dados
Esta seção detalha os atributos de cada classe, incluindo tipo de dado, descrição e regras de negócio.
OBS: A classe Responsável não esta respresentada aqui , porque ela herda da classe Usuário e não tem atributos especificos.


| Classe| Atributo | Tipo | Descrição | Regras / Restrições |
|---|---|---|---|---|
|**Usuario**| id      | int          | Identificador único do usuário | Chave primária  |
| Usuario | nome    | String(100)  | Nome completo da pessoa        | Obrigatóri    |
| Usuario | senha   | String(60)   | Senha de acesso ao sistema     | Obrigatória   |
| Usuario | cpf     | String(14)   | CPF do usuário                 | Obrigatório, Único        |
| Usuario | telefone| String(15)   | Telefone para contato          | Obrigatório               |
| Usuario | email   | String(100)  | Email para login e notificações| Obrigatório, Único        |

----------------------------------------------------------------------
| Classe | Atributo | Tipo | Descrição | Regras / Restrições |
|---|---|---|---|---|
|**Aluno**| matricula    | String(50)   | Matrícula única do aluno                 | Obrigatório, Único        |
| Aluno      | turma        | String(10)   | Identificador da turma                   | Obrigatória               |
| Aluno      | idade        | int          | Idade do aluno                           | Obrigatória (> 0)         |

----------------------------------------------------------------------
| Classe| Atributo | Tipo | Descrição | Regras / Restrições |
|---|---|---|---|---|
|**Servidor** | siape | String(7) | Identificador do servidor|Obrigatório, Único|
| Servidor | cargo| Cargo| Cargo ocupado pelo servidor | Obrigatório |
----------------------------------------------------------------------

| Classe| Atributo | Tipo | Descrição | Regras / Restrições |
|---|---|---|---|---|
|**Cargo**| id_cargo | int | Identificador do cargo                   | Chave primária |
| Cargo      | nome         | String(30)   | Nome do cargo                            | Obrigatório|

----------------------------------------------------------------------
| Classe| Atributo | Tipo | Descrição | Regras / Restrições |
|---|---|---|---|---|
|**Curso**| nome | String(50 | Nome do curso | Obrigatório |
| Curso      | codigo         | String(10)   | Código identificador                     | Obrigatório, Único        |
| Curso      | coordenador    | Servidor     | Servidor responsável pelo curso          | Obrigatório               |
| Curso      | carga_horaria  | int          | Carga horária total em horas             | Obrigatória (> 0)         |

----------------------------------------------------------------------
| Classe| Atributo | Tipo | Descrição | Regras / Restrições |
|---|---|---|---|---|
|**Notificacao **| id | int| Identificador da notificação| Chave primária|
| Notificacao  | data_criacao  | DateTime     | Data e hora de criação                   | Obrigatória               |
| Notificacao  | data_envio    | DateTime     | Data e hora de envio                     | Obrigatória               |
| Notificacao  | destinatario  | Usuario      | Usuário que recebe                       | Obrigatório               |
| Notificacao  | registrador   | Servidor     | Servidor que registrou                   | Obrigatório               |
| Notificacao  | mensagem      | String(255)  | Texto da notificação                     | Obrigatória   |

----------------------------------------------------------------------
| Classe| Atributo | Tipo | Descrição | Regras / Restrições |
|---|---|---|---|---|
|**Infracao**| id | int | Identificador da infração| Chave primária            |
| Infracao   | data_hora    | DateTime     | Data e hora da ocorrência                | Obrigatório               |
| Infracao   | descricao    | String(500)  | Descrição da infração                    | Obrigatório               |
| Infracao   | aluno        | Aluno        | Aluno envolvido                          | Obrigatório               |
| Infracao   | servidor     | Servidor     | Servidor que registrou                   | Obrigatório               |
| Infracao   | penalidade   | Penalidade   | Penalidade aplicada                      | Obrigatório               |
----------------------------------------------------------------------
| Classe| Atributo | Tipo | Descrição | Regras / Restrições |
|---|---|---|---|---|
|**Penalidade**| id             | int          | Identificador da penalidade              | Chave primária            |
| Penalidade | nome           | String(50)   | Nome da penalidade                       | Obrigatório               |
| Penalidade | nivel          | int          | Nível da penalidade (1,2,3)              | Obrigatório (1-3)         |
| Penalidade | descricao      | String(300)  | Descrição da penalidade                  | Obrigatório               |
| Penalidade | duracao_padrao | int          | Duração padrão em dias                   | Obrigatório               |

----------------------------------------------------------------------

| Classe| Atributo | Tipo | Descrição | Regras / Restrições |
|---|---|---|---|---|
|**AtaRelatorio**| id               | int          | Identificador da ata                     | Chave primária            |
| AtaRelatorio | data_hora        | DateTime     | Data e hora do registro                  | Obrigatório               |
| AtaRelatorio | descricao        | String(1000) | Relato detalhado da reunião              | Obrigatório               |

----------------------------------------------------------------------
| Classe| Atributo | Tipo | Descrição | Regras / Restrições |
|---|---|---|---|---|
|**Assinatura**| id               | int          | Identificador da assinatura              | Chave primária            |
| Assinatura  | data_assinatura  | DateTime     | Data e hora da assinatura                | Obrigatório               |
| Assinatura  | assinante        | Usuario      | Usuário que assinou                      | Obrigatório               |
| Assinatura  | infracao         | Infracao     | Processo disciplinar relacionado         | Obrigatório               |
