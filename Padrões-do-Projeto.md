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
 * @param {Tipo} nomeDoParametro [Descrição do parâmetro, se aplicável]
 * @param {Tipo} outroParametro [Descrição do parâmetro, se aplicável]
 * @returns {Tipo} [Descrição do valor retornado, se aplicável]
 *
 */
function nomeDaFuncao(param1, param2) {
    // Implementação da função
}
 ```
- Campos Explicados:
  - Descrição breve: Uma frase simples explicando o que a função faz.
  - @param: Descreve cada parâmetro da função, incluindo:
    - Tipo: O tipo de dado do parâmetro (e.g., string, number, object).
    - Nome: O nome do parâmetro.
    - Descrição: O propósito ou uso do parâmetro.
  - @returns: Descreve o valor retornado pela função, incluindo o tipo e sua finalidade. Opcional para funções que não retornam nada.

- Exemplo de Aplicação

```javascript
/**
 * Soma dois números fornecidos.
 *
 * @param {number} a - O primeiro número a ser somado.
 * @param {number} b - O segundo número a ser somado.
 * @returns {number} A soma de `a` e `b`.
 *
 */
function somar(a, b) {
    return a + b;
}
```

***

# 🐛 Padrão de Issue

Para manter uma padronização, siga este formato para facilitar a montagem e resolução das issues:

## A descrição deve responder as seguintes perguntas

* O que está acontecendo?
* Como reproduzir o erro?
* Onde possivelmente está o problema?
* Possível abordagem

Também é interessante apresentar prints de código e/ou prints do bug.

***

# 🔀 Pull Requests

Para manter formalizar as reviews utilizaremos o método do pull request pelo Github

1. Após você commitar as alterações da sua branch e der push, abra sua branch no github e clique em Compare & Pull Request
![image](https://github.com/user-attachments/assets/84b11e83-73a7-43bb-b343-d6e1207f4eec)
2. Em compare & pull request selecione a branch que você quer dar merge
![image](https://github.com/user-attachments/assets/571aa73b-1b6d-4d61-9ffc-b5799aecfab2)
3. Por fim selecione um Reviewer
![image](https://github.com/user-attachments/assets/5621bd2e-0909-4507-b3c4-2cc2cd06ddd1)
