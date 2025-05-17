### Caso de Uso Central:







### Caso de Teste 4 - Pagamento Não Aprovado

| **Componente do Caso de Teste** | **Descrição** |
|----------------------------------|----------------|
| **ID do Caso de Teste** | CT-004-PAGTO-NAOAPROVADO |
| **Título/Cenário do Teste** | Verificar o comportamento do sistema quando o pagamento do tutor não é aprovado durante o processo de check-in |
| **Passos do Teste** | 1. Acessar a plataforma como tutor<br>2. Selecionar agendamento já existente ou iniciar novo check-in<br>3. Inserir dados de pagamento inválidos (ex: cartão expirado)<br>4. Enviar tentativa de pagamento<br>5. Observar resposta do sistema |
| **Pré-condições** | - Tutor autenticado no sistema<br>- Agendamento previamente criado para a clínica<br>- Integração com sistema de pagamento (gateway) configurada |
| **Dados de Entrada** | - Número de cartão de crédito inválido ou expirado<br>- Data e hora da tentativa<br>- Valor da consulta<br>- ID do tutor e da clínica |
| **Resultado Esperado** | - O sistema deve rejeitar o pagamento e exibir uma mensagem clara de erro ("Pagamento não aprovado. Tente novamente")<br>- Check-in não deve ser concluído<br>- Nenhum valor deve ser cobrado |
| **Status do Teste** | *(Aprovado/Reprovado)* |
| **Pós-condições** | - Nenhuma transação financeira registrada<br>- Possibilidade de nova tentativa de pagamento pelo usuário |
| **Prioridade** | Alta |
| **Módulo** | Módulo de Pagamento / Check-in |
| **Rastreabilidade** | RF-010: O sistema deve impedir a finalização do check-in caso o pagamento não seja aprovado |


### Caso de Teste 5 - Teste de Stress

| **Componente do Caso de Teste** | **Descrição** |
|----------------------------------|----------------|
| **ID do Caso de Teste** | CT-005-STRESS-CHECKIN |
| **Título/Cenário do Teste** | Testar o comportamento do sistema ao receber múltiplas requisições simultâneas de check-in de tutores |
| **Passos do Teste** | 1. Simular 500 usuários (tutores) tentando realizar check-in ao mesmo tempo<br>2. Enviar requisições ao endpoint de check-in<br>3. Monitorar tempo de resposta, taxa de sucesso e eventuais falhas durante o pico de requisições |
| **Pré-condições** | - Servidor de aplicação e banco de dados em execução<br>- Sistema com endpoint de check-in funcional<br>- Dados de tutores previamente cadastrados e válidos no sistema<br>- Ferramenta de stress test configurada |
| **Dados de Entrada** | - Lista de 500 identificadores de tutores simulados<br>- ID da clínica<br>- Dados de horário do check-in (data e hora atual)<br>- Endpoint da API de check-in (/api/checkin) |
| **Resultado Esperado** | - 95% das requisições devem ser processadas com sucesso em até 2 segundos<br>- Nenhum travamento ou crash no backend<br>- Sistema deve manter integridade dos dados sem registros duplicados |
| **Status do Teste** | *(Aprovado/Reprovado)* |
| **Pós-condições** | - Garantir que os dados de check-in foram gravados corretamente<br>- Verificar se o sistema se recupera do pico sem degradação contínua |
| **Prioridade** | Alta |
| **Módulo** | Módulo de Agendamento/Check-in |
| **Rastreabilidade** | RF-007: O sistema deve permitir check-in simultâneo por diferentes tutores sem comprometer a estabilidade |




