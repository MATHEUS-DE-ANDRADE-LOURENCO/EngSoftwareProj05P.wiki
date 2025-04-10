## Caso de Uso – Avaliar
Feito por Marcelo Lucas
| **Identificador**    | UC007 - Avaliar                     |
|----------------------|-------------------------------------|
| **Nome**             | Avaliar Serviço         |
| **Atores**           | **Primário:** Tutor <br> **Secundário:** Veterinário, Clínica |
| **Sumário**          | Tutores podem avaliar o atendimento recebido. |
| **Complexidade**     | Baixa                               |
| **Regras de Negócio**| RN08, RN09, RN10                    |
| **Pré-condições**    | 1. Tutor autenticado. <br> 2. Histórico de atendimento ao veterinário. |
| **Pós-condição**     | 1. Avaliação registrada no sistema. |

### Fluxo Principal:

| **Ações do Ator**                       | **Ações do Sistema**                                                              |
|----------------------------------------|-----------------------------------------------------------------------------------|
| 1. O Cliente acessa o aplicativo.      | 2. O sistema autentica o login do cliente.                                        |
| 3. Acessa “Histórico de Atendimentos". | 4. Lista consultas passadas, filtradas por data, veterinário/clínica.            |
| 5. Clica em uma consulta específica.   | 6. Exibe detalhes da consulta (data, profissional, serviço).                     |
| 7. Clica em "Avaliar".                 | 8. Mostra formulário com campos: nota (1-5), comentário opcional.                |
| 9. Preenche nota e comentário.         | 10. Valida se os campos obrigatórios estão preenchidos e solicita confirmação ou exibe erro. |
| 11. Clica em "Confirmar avaliação".    | 12. O sistema envia a avaliação para análise das diretrizes e exibe confirmação de recebimento. |
|                                        | 13. Após análise de diretrizes, o sistema exibe a avaliação no perfil do profissional. |

### Fluxo de Exceção – Campos Obrigatórios Não Preenchidos

| **Ações do Ator**                   | **Ações do Sistema**                                                  |
|------------------------------------|------------------------------------------------------------------------|
| 10. Visualiza mensagem de erro.    | 11. Sistema envia mensagem solicitando o preenchimento dos campos obrigatórios. |

### Fluxo de Exceção – Avaliação Rejeitada

| **Ações do Ator** | **Ações do Sistema**                                 |
|-------------------|------------------------------------------------------|
| 13. —             | 14. Caso a análise seja rejeitada, o sistema desconsidera a avaliação. |

### Regras de Negócio

| **Código** | **Descrição**                                                            |
|------------|---------------------------------------------------------------------------|
| RN08       | Um tutor só pode avaliar uma consulta uma única vez                      |
| RN09       | Avaliações são restritas ao sistema                                      |
| RN10       | Avaliações passam por análise antes de serem exibidas                    |

### Requisitos Funcionais

| **Código** | **Descrição**                                     |
|------------|---------------------------------------------------|
| RF08       | Tutor pode avaliar consultas passadas             |
| RF09       | O sistema deve oferecer campos de nota, comentário|
| RF10       | Avaliações ficam vinculadas ao atendimento e ao veterinário |

### Requisitos Não Funcionais

| **Código** | **Descrição**                                              | **Tipo**       |
|------------|-------------------------------------------------------------|----------------|
| RNF07      | Dados de avaliações internas são criptografados            | Integridade    |
| RNF08      | Avaliações em análise ficam ocultas até o resultado        | Privacidade    |
