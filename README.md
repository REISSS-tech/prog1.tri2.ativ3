# PROG2.TRI2.ATIV3

## 1. Classes e Objetos

### Link do Playground

https://www.typescriptlang.org/play/?ssl=6&ssc=1&pln=1&pc=1#code/PTAECkFcGcBcEsBm8DGBDBA3NAuAUCKAJIB2caJK8aA5wMcD2oAJgKagMBGAVq7A9ALBS5StQBOoaPADmJJKjSgU4iaEgBbDjz5MlABzTiEktuo1KUAGzTRorAHRCAgspt32iSGIYlLDDSZNAxsSWCUzYOVbNCdCV2tbexZWZBJ2FACgi1B9VjsGCNZMdntxJ0S7UAAFfOhC0ABvPFBW0BIA1hwpWFUSGQBuPBa2zLJeyBR+cQAKDo0unr6ZAEomkba22AALeGgHefYAXnbOoc2AXzwr4ZAAUThxSFhIcTRmBjwrPlOF0BOAEQAWSM1ABQ2+sCkaCsH3+oAAjAAGFFDPBeSgIXwpfQCeDhWbYKwMcTdEiaTiscRrZqbaAwuEAahORJJQxubFx0gJMwArCiVkMQNVxFxvhZusltgxICVJJgAIeqWzKXzhaAAGlAmAYKAAV7lxKwqPTVWFRTZJBpIPiVdhVAqSns4mAhEJQHggA

### Justificativa

Classes e objetos permitem representar entidades do mundo real de forma organizada. Ao invés de trabalhar com variáveis e funções separadas, podemos agrupar dados e comportamentos em uma única estrutura.

### Solução 1

```ts
class Aluno {
    nome: string;

    constructor(nome: string) {
        this.nome = nome;
    }
}

const aluno = new Aluno("João");
console.log(aluno.nome);
```

### Solução 2

```ts
// Procedural
let nome = "João";

function mostrarNome(nome: string) {
    console.log(nome);
}

mostrarNome(nome);

// Orientação a Objetos
class Aluno {
    constructor(public nome: string) {}
}

const aluno = new Aluno("João");
console.log(aluno.nome);
```

---

## 2. Atributos e Métodos

### Link do Playground

Cole aqui o link compartilhável do TypeScript Playground.

### Justificativa

Atributos armazenam informações sobre um objeto e métodos definem comportamentos relacionados a ele.

### Solução 1

```ts
class Conta {
    saldo = 100;

    sacar(valor: number) {
        this.saldo -= valor;
    }
}
```

### Solução 2

```ts
class Carro {
    modelo = "Civic";

    ligar() {
        console.log("Carro ligado");
    }
}
```

---

## 3. Construtores (constructor)

### Link do Playground

Cole aqui o link compartilhável do TypeScript Playground.

### Justificativa

Construtores garantem que um objeto seja criado já com os dados necessários para funcionar corretamente.

### Solução 1

```ts
class Pessoa {
    constructor(public nome: string) {}
}

const pessoa = new Pessoa("Maria");
```

### Solução 2

```ts
class Produto {
    constructor(
        public nome: string,
        public preco: number
    ) {}
}
```

---

## 4. Instanciação de Objetos

### Link do Playground

Cole aqui o link compartilhável do TypeScript Playground.

### Justificativa

A instanciação cria objetos concretos a partir de uma classe, permitindo que cada objeto tenha seus próprios dados.

### Solução 1

```ts
class Cachorro {}

const dog = new Cachorro();
```

### Solução 2

```ts
class Livro {
    constructor(public titulo: string) {}
}

const livro = new Livro("Dom Casmurro");
```

---

## 5. Modificadores de Acesso (public, private, protected)

### Link do Playground

Cole aqui o link compartilhável do TypeScript Playground.

### Justificativa

Permitem controlar quem pode acessar determinadas propriedades e métodos, aumentando a segurança do código.

### Solução 1

```ts
class Conta {
    private saldo = 1000;

    consultarSaldo() {
        return this.saldo;
    }
}
```

### Solução 2

```ts
class Funcionario {
    protected salario = 3000;
}

class Gerente extends Funcionario {
    mostrarSalario() {
        console.log(this.salario);
    }
}
```

---

## 6. Propriedades Somente Leitura (readonly)

### Link do Playground

Cole aqui o link compartilhável do TypeScript Playground.

### Justificativa

Garantem que determinados valores não sejam alterados após a criação do objeto.

### Solução 1

```ts
class Usuario {
    readonly cpf: string;

    constructor(cpf: string) {
        this.cpf = cpf;
    }
}
```

### Solução 2

```ts
class Produto {
    constructor(
        readonly codigo: number
    ) {}
}
```

---

## 7. Métodos Estáticos (static)

### Link do Playground

Cole aqui o link compartilhável do TypeScript Playground.

### Justificativa

Métodos estáticos pertencem à classe e não a objetos específicos.

### Solução 1

```ts
class Matematica {
    static somar(a: number, b: number) {
        return a + b;
    }
}

console.log(Matematica.somar(2, 3));
```

### Solução 2

```ts
class Conversor {
    static kmParaM(km: number) {
        return km * 1000;
    }
}
```

---

## 8. Propriedades Estáticas (static)

### Link do Playground

Cole aqui o link compartilhável do TypeScript Playground.

### Justificativa

Permitem compartilhar informações entre todos os objetos da mesma classe.

### Solução 1

```ts
class Sistema {
    static versao = "1.0";
}

console.log(Sistema.versao);
```

### Solução 2

```ts
class Contador {
    static total = 0;

    constructor() {
        Contador.total++;
    }
}
```
