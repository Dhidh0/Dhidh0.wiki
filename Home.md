### 1. **Casos de Uso Expandidos para o Sistema de Gerenciamento de Atividades**
1. **Registrar Atividade**
   - **Atores**: Usuário
   - **Propósito**: Permitir que o usuário registre uma nova atividade.
   - **Descrição**: O usuário insere informações da atividade (nome, data, hora, descrição). O sistema valida os dados e armazena a atividade.
   - **Sequência Típica de Eventos**:
     - O usuário insere os detalhes da atividade.
     - O sistema valida os dados fornecidos.
     - O sistema salva a atividade e exibe uma confirmação.
   - **Sequências Alternativas**:
     - Dados inválidos: o sistema exibe mensagens de erro.
     - Falha de conexão: o sistema armazena os dados localmente e notifica o usuário.

2. **Consultar Atividades**
   - **Atores**: Usuário
   - **Propósito**: Facilitar o acesso às atividades registradas.
   - **Descrição**: O usuário seleciona um filtro de busca (data, categoria ou palavra-chave). O sistema retorna a lista correspondente.
   - **Sequência Típica de Eventos**:
     - O usuário escolhe os filtros de consulta.
     - O sistema processa os filtros e exibe os resultados.
   - **Sequências Alternativas**:
     - Nenhuma atividade encontrada: o sistema informa que não há resultados.

3. **Editar Atividade**
   - **Atores**: Usuário
   - **Propósito**: Permitir que o usuário altere detalhes de uma atividade existente.
   - **Descrição**: O usuário seleciona uma atividade e faz alterações. O sistema valida e salva as alterações.
   - **Sequência Típica de Eventos**:
     - O usuário seleciona a atividade a ser editada.
     - O usuário altera os detalhes e confirma.
     - O sistema valida e salva as mudanças.
   - **Sequências Alternativas**:
     - Dados inválidos: o sistema exibe mensagens de erro.
     - Atividade inexistente: o sistema notifica o erro.

---

### 2. **Diagramas de Atividades**
Vou criar os diagramas para os três casos descritos acima. Gerando em sequência:

Os diagramas de atividades para os casos de uso expandidos foram gerados. Você pode baixá-los abaixo:

1. **Registrar Atividade**: [[Download](sandbox:/mnt/data/Diagrama_Registrar_Atividade.png)](sandbox:/mnt/data/Diagrama_Registrar_Atividade.png)
2. **Consultar Atividades**: [[Download](sandbox:/mnt/data/Diagrama_Consultar_Atividades.png)](sandbox:/mnt/data/Diagrama_Consultar_Atividades.png)
3. **Editar Atividade**: [[Download](sandbox:/mnt/data/Diagrama_Editar_Atividade.png)](sandbox:/mnt/data/Diagrama_Editar_Atividade.png)

---

### 3. **Diagramas de Sequência**
Vou criar os diagramas de sequência correspondentes aos três casos de uso descritos. Gerando em seguida:

Os diagramas de sequência para os casos de uso foram gerados. Aqui estão os links para download:

1. **Registrar Atividade**: [[Download](sandbox:/mnt/data/Diagrama_Sequencia_Registrar_Atividade.png)](sandbox:/mnt/data/Diagrama_Sequencia_Registrar_Atividade.png)
2. **Consultar Atividades**: [[Download](sandbox:/mnt/data/Diagrama_Sequencia_Consultar_Atividades.png)](sandbox:/mnt/data/Diagrama_Sequencia_Consultar_Atividades.png)
3. **Editar Atividade**: [[Download](sandbox:/mnt/data/Diagrama_Sequencia_Editar_Atividade.png)](sandbox:/mnt/data/Diagrama_Sequencia_Editar_Atividade.png)

---

### 4. **Operações na Classe Abstrata Sistema**
A classe abstrata `Sistema` incluirá as seguintes operações com base nos casos de uso:

- **Registrar Atividade**:
  - `validarDadosAtividade(dados)`
  - `salvarAtividade(dados)`
  - `exibirConfirmacao()`

- **Consultar Atividades**:
  - `processarFiltros(filtros)`
  - `exibirResultados(listaAtividades)`

- **Editar Atividade**:
  - `validarAlteracoes(dados)`
  - `salvarAlteracoes(dados)`
  - `confirmarEdicao()`

Se precisar de mais algum detalhe ou ajuste, é só pedir!