# UNIVERSIDADE FEEVALE
**Curso:** Ciência da Computação, Sistemas de Informação e Engenharia da Computação  
**Disciplina:** Sistemas Operacionais – 2025/2  
**Profa. Dra.** Blanda Helena de Mello  

## Exercícios Práticos – Threads

### 1. Criando e executando uma Thread em Java

Implemente uma classe chamada `NovaThread` que herde da classe `Thread`. Essa classe deverá:
* Receber um nome no construtor (por exemplo, `"Thread A"`);
* Sobrescrever o método `run()` para exibir uma mensagem simples indicando que a thread iniciou e finalizou sua execução.

Em seguida, evolua o arquivo chamado `AnatomiaThread` de modo que:
* Mostre uma mensagem inicial do programa principal;
* Crie duas instâncias de `NovaThread` com nomes diferentes;
* Inicie as threads usando o método `start()`;
* Observe no console a ordem de execução das mensagens, ela pode mudar a cada execução.

**Exemplo esperado da sua saída:**
```text
Olá Mundo das Threads!
Thread A está executando...
Thread B está executando...
Thread A finalizou!
Thread B finalizou!
```

> **Atenção!**  
> E o que pode acontecer se, ao invés de vocês utilizarem o `run()` vocês chamarem diretamente o `start()`? *(Nota: ou vice-versa, chamar `run()` diretamente em vez de `start()`)*

---

### 2. Execução paralela de tarefas com Threads

Crie um programa em Java que simule duas tarefas simples sendo realizadas em paralelo:
* **Thread A:** conta de 1 até 5, exibindo os números no console.
* **Thread B:** exibe letras de A até E no console.

As duas threads devem:
* Herdar da classe `Thread`;
* Sobrescrever o método `run()`;
* Utilizar `Thread.sleep(500)` entre as mensagens, para que a execução fique visível;
* Ser iniciadas a partir do método `main()` da classe principal.

**A prova real:** observe na saída, os números e letras devem aparecer intercalados, mostrando que as threads estão rodando ao mesmo tempo.

**Código Java para ir de A até E:**
```java
for (char c = 'A'; c <= 'E'; c++)
```

**Exemplo esperado da sua saída:**
```text
=== Início do Programa Principal ===
As threads foram iniciadas!
Thread A -> 1
Thread B -> A
Thread A -> 2
Thread B -> B
Thread A -> 3
Thread B -> C
Thread A -> 4
Thread A -> 5
Thread B -> D
Thread B -> E
Thread A terminou!
Thread B terminou!
```

---

### 3. Evoluindo a criação de Threads

Crie um programa que simule três tarefas simples acontecendo ao mesmo tempo:
* **Thread 1:** conta de 1 a 5;
* **Thread 2:** mostra letras de A a E;
* **Thread 3:** exibe símbolos (`*`, `#`, `@`, `$`, `%`).

Cada thread deve:
* Herdar da classe `Thread`;
* Ter um nome diferente;
* No método `run()`, exibir suas mensagens uma a uma com `Thread.sleep(500)` entre elas;
* Ser criada e iniciada na classe principal.

**Exemplo de código para iterar símbolos:**
```java
char[] simbolos = {'*', '#', '@', '$', '%'};
```

**Exemplo esperado da sua saída:**
```text
=== Início do Programa Principal ===
As threads foram iniciadas!
Números -> 1
Letras -> A
Símbolos -> *
Números -> 2
Símbolos -> #
Letras -> B
Letras -> C
Símbolos -> @
Números -> 3
Números -> 4
Letras -> D
Símbolos -> $
Letras -> E
Números -> 5
Símbolos -> %
Números terminou!
Letras terminou!
Símbolos terminou!
```