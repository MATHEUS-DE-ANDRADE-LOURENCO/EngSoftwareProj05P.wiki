## Caso de Uso – Assinatura de Divulgação
Feito por Marcelo Lucas
| **Identificador**    | UC006 - Assinatura de Divulgação |
|----------------------|----------------------------------|
| **Nome**             | Adquirir assinatura de Divulgação |
| **Atores**           | **Primário:** Veterinário, Tutor <br> **Secundário:** Sistema Financeiro |
| **Sumário**          | Permite que o veterinário ou clínica impulsione a divulgação de seus perfis dentro da plataforma, ganhando mais visibilidade para os tutores. Pode incluir destaques visuais e prioridade em buscas e recomendações. |
| **Complexidade**     | Alta                             |
| **Regras de Negócio**| RN05, RN06, RN07                  |
| **Pré-condições**    | 1. Veterinário/clínica está autenticado. <br> 2. O perfil está completo (dados cadastrais, serviços oferecidos). <br> 3. Pelo menos 1 serviço cadastrado no sistema. |
| **Pós-condição**     | 1. Assinatura ativada no sistema. <br> 2. Visibilidade aumentada. |

### Fluxo Principal:

| **Ações do Ator**                          | **Ações do Sistema**                                                                 |
|-------------------------------------------|--------------------------------------------------------------------------------------|
| 1. O Cliente acessa o aplicativo.         | 2. O sistema autentica o login do cliente.                                          |
| 3. Acessa a seção "Assinaturas" no menu.  | 4. Exibe a página de pacotes de divulgação (3, 6, 12 meses).                        |
| 5. Seleciona "Ver Detalhes" em um pacote. | 6. Mostra informações detalhadas (custo, duração, benefícios).                      |
| 7. Escolhe o pacote desejado.             | 8. Valida se o perfil está completo e ativo e solicita a confirmação.              |
| 9. Clica em “assinar”.                    | 10. Exibe formas de pagamento (Cartão Crédito, Pix).                               |
| 11. Seleciona o método de pagamento.      | 12. Envia dados ao Sistema Financeiro para processamento.                          |
| 13. Confirma os dados de pagamento.       | 14. Recebe confirmação do Sistema Financeiro e gera recibo.                        |
| 15. Visualiza o recibo.                   | 16. Ativa a divulgação e atualiza o perfil com selo de "Destaque".                 |
|                                           | 17. Recebe notificação de sucesso.                                                 |
|                                           | 18. Registra a transação no histórico financeiro do usuário.                       |

### Fluxo de Exceção – Falha no Pagamento

| **Ações do Ator**                | **Ações do Sistema**                                                   |
|----------------------------------|-------------------------------------------------------------------------|
| 13. Tenta realizar pagamento.    | 14. Recebe erro do sistema financeiro e exibe erro de pagamento.       |

### Regras de Negócio

| **Código** | **Descrição**                                                                 |
|------------|---------------------------------------------------------------------------------|
| RN05       | Assinaturas possuem validade conforme o pacote que escolher                    |
| RN06       | Não é permitido realizar a assinatura caso já exista uma ativa                |
| RN07       | Apenas perfis com mais de um atendimento podem realizar a assinatura           |

### Requisitos Funcionais

| **Código** | **Descrição**                             |
|------------|---------------------------------------------|
| RF05       | Exibir pacotes de assinatura               |
| RF06       | Permitir pagamento e ativação              |
| RF07       | Mostrar perfis com assinatura em destaque  |

### Requisitos Não Funcionais

| **Código** | **Descrição**                                   | **Tipo**     |
|------------|--------------------------------------------------|--------------|
| RNF05      | Processar pagamentos com segurança              | Segurança    |
| RNF06      | Limitar visualizações simultâneas por impulsionamento | Desempenho |
