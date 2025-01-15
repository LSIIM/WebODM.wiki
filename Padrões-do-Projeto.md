* Padrão de Issue/Task
* Padrão de Review
* Padrão de Testes De Sistema



# 📝 Padrão de Comentário de Funções - JSDoc

Para melhorar a legibilidade, padronização e manutenção do código, adotaremos o **formato JSDoc** para documentar as funções no projeto. Esse padrão permite descrever claramente o propósito das funções, seus parâmetros e os valores de retorno, além de facilitar o uso de ferramentas automatizadas para geração de documentação.

- Padrão de Comentário

  O padrão de comentário de funções seguirá a estrutura abaixo:

```javascript
/**
 * [Descrição breve do que a função faz]
 *
 * @param {Tipo} nomeDoParametro - [Descrição do parâmetro]
 * @param {Tipo} outroParametro - [Descrição do parâmetro, se aplicável]
 * @returns {Tipo} [Descrição do valor retornado, se aplicável]
 *
 * @example
 * [Exemplo breve de como usar a função]
 */
function nomeDaFuncao(param1, param2) {
    // Implementação da função
}
 ```

