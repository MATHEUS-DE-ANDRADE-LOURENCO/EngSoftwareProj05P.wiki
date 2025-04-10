# Caso de Uso: Cancelar Agendamento

## Identificação

| Item               | Descrição                                                                 |
|--------------------|---------------------------------------------------------------------------|
| Nome               | Cancelar Agendamento                                                      |
| Ator Principal     | Tutor                                                                     |
| Atores Secundários | Clínica Veterinária                                                       |
| Pré-condições      | O tutor deve estar autenticado no sistema e ter um agendamento ativo.     |
| Pós-condições      | O agendamento é removido do sistema e a clínica veterinária é notificada. |

## Relacionamentos

| Tipo    | Caso de Uso Relacionado | Descrição                           |
|---------|--------------------------|-------------------------------------|
| include | -                        | -                                   |
| extend  | -                        | -                                   |

## Fluxo Principal de Eventos

| Etapa | Descrição                                                                 |
|-------|---------------------------------------------------------------------------|
| 1     | O tutor acessa a lista de agendamentos ativos.                            |
| 2     | O tutor seleciona o agendamento que deseja cancelar.                      |
| 3     | O sistema solicita confirmação da ação.                                   |
| 4     | O tutor confirma o cancelamento.                                          |
| 5     | O sistema remove o agendamento.                                           |
| 6     | O sistema notifica a clínica veterinária sobre o cancelamento.           |
| 7     | O sistema exibe uma mensagem de sucesso para o tutor.                    |

## Fluxos Alternativos

| Referência | Descrição                                                                 |
|------------|---------------------------------------------------------------------------|
| 3A         | O tutor desiste do cancelamento: o sistema retorna à lista de agendamentos. |

## Exceções

| Referência | Descrição                                                                 |
|------------|---------------------------------------------------------------------------|
| 1E         | O sistema não consegue carregar os agendamentos – exibe mensagem de erro. |
| 4E         | O sistema não consegue processar o cancelamento – tenta novamente ou exibe erro. |

## Regras de Negócio

| Código | Descrição                                                                 |
|--------|---------------------------------------------------------------------------|
| RN01   | O cancelamento só é permitido até 24 horas antes da data agendada.        |
| RN02   | O tutor deve estar autenticado para acessar seus agendamentos.            |

## Observações

- Este caso de uso pode ser acessado tanto por aplicativo quanto por interface web.
- Notificações podem ser enviadas por e-mail ou dentro da própria plataforma.
